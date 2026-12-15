# CoreDNS + etcd (velmios.io zone)

Melissa runs three coupled containers managed by the `svc_coredns` role:

| Container    | Image                       | Role                                                      |
| ------------ | --------------------------- | --------------------------------------------------------- |
| `svc_etcd`   | `quay.io/coreos/etcd:v3.5.36` | Single-node etcd v3 datastore, mTLS-only client listener |
| `svc_coredns`| `coredns/coredns:1.15.0`    | LAN resolver. `velmios.io` zone is backed by `svc_etcd`   |

```
                                +-------------------------+
                                |   external-dns (red)    |
                                |   external-dns (green)  |
                                +-----------+-------------+
                                            | mTLS write   /skydns/...
                                            v
+----------------+    mTLS read    +-------------------+
|  svc_coredns   | <-------------- |     svc_etcd      |
|  velmios.io {  |                 |  client-cert-auth |
|    etcd ...    |                 |  :2379 (TLS-only) |
|  }             |                 +-------------------+
+----------------+
```

`deerhide.run` is still served from the static `hosts {}` block in
[`ansible/roles/svc_coredns/templates/Corefile.j2`](../ansible/roles/svc_coredns/templates/Corefile.j2). Only `velmios.io` moved to etcd.

## PKI

The etcd <-> CoreDNS <-> external-dns triangle is mTLS-only. There is no
RBAC username/password fallback. Cert layout:

| Cert                | CN                  | EKU                  | Used by                                |
| ------------------- | ------------------- | -------------------- | -------------------------------------- |
| `ca.pem`            | `deerhide-velmios-dns-ca` | (CA)            | All sides as the trust anchor          |
| `etcd-server.pem`   | `etcd-server`       | serverAuth, clientAuth | `svc_etcd` listener cert (SAN: 192.168.60.188, melissa.host) |
| `coredns-client.pem`| `coredns`           | clientAuth           | CoreDNS etcd plugin on melissa         |
| `extdns-red-client.pem` | `external-dns-red` | clientAuth      | external-dns Deployment in `red` cluster |
| `extdns-green-client.pem` | `external-dns-green` | clientAuth  | external-dns Deployment in `green` cluster |

### One-shot generation

```bash
./scripts/gen_etcd_pki.sh
ls tmp/etcd-pki/
```

Outputs land in `tmp/etcd-pki/` (gitignored, `chmod 700`). Re-running the
script without `ROTATE` keeps everything that already exists; use
`ROTATE=leaves` or `ROTATE=ca` (see the rotation runbook).

### Vaulting the deerhide-side material

`ansible/roles/svc_coredns/tasks/setup_etcd_pki.yml` consumes five
top-level variables. Paste each plaintext into `ansible-vars.yml`, then
encrypt in place with the helper:

```bash
./scripts/encrypt_ansible-vault_file.sh etcd_ca_pem
./scripts/encrypt_ansible-vault_file.sh etcd_server_pem
./scripts/encrypt_ansible-vault_file.sh etcd_server_key
./scripts/encrypt_ansible-vault_file.sh coredns_etcd_client_pem
./scripts/encrypt_ansible-vault_file.sh coredns_etcd_client_key
```

| Variable                   | Source file in `tmp/etcd-pki/` |
| -------------------------- | ------------------------------ |
| `etcd_ca_pem`              | `ca.pem`                       |
| `etcd_server_pem`          | `etcd-server.pem`              |
| `etcd_server_key`          | `etcd-server-key.pem`          |
| `coredns_etcd_client_pem`  | `coredns-client.pem`           |
| `coredns_etcd_client_key`  | `coredns-client-key.pem`       |

When the playbook runs against `melissa`, `setup_etcd_pki.yml` lays the
files down at `{{ etcd_tls_dir }}` and `{{ coredns_tls_dir }}` (defined
in [`ansible/group_vars/all/coredns.yml`](../ansible/group_vars/all/coredns.yml)).

### Handing the external-dns slice to velmios

The four files needed by `velmios-infrastructure` are:

```
tmp/etcd-pki/ca.pem
tmp/etcd-pki/extdns-red-client.pem      tmp/etcd-pki/extdns-red-client-key.pem
tmp/etcd-pki/extdns-green-client.pem    tmp/etcd-pki/extdns-green-client-key.pem
```

In the velmios-infrastructure repo, put them into the SOPS sources
`secrets/external-dns/etcd-client.red.sops.yaml` and
`secrets/external-dns/etcd-client.green.sops.yaml` (`ca.crt`, `tls.crt`,
`tls.key`; the CA, or `ca-bundle.pem` during a CA rotation, is shared by
both clusters, the leaf differs per cluster):

```bash
secrets/scripts/edit.sh external-dns/etcd-client.red.sops.yaml     # paste red cert + key
secrets/scripts/edit.sh external-dns/etcd-client.green.sops.yaml   # paste green cert + key
secrets/scripts/seal.sh red   secrets/external-dns/etcd-client.red.sops.yaml
secrets/scripts/seal.sh green secrets/external-dns/etcd-client.green.sops.yaml
```

Commit the SOPS sources and the sealed files together in one
velmios-infrastructure PR. See that repo's
[`secrets/external-dns/README.md`](../../laelidona/velmios-infrastructure/secrets/external-dns/README.md)
(if present) or the platform README. The Argo CD `sealed-secrets`
ApplicationSet reconciles the result.

### Cleanup

```bash
rm -rf tmp/etcd-pki
```

## Rotation runbook

Key material: ECDSA P-256 everywhere (CA and leaves), leaves with
`keyUsage = digitalSignature` only (no `keyEncipherment`). Lifetimes: CA
1095 days (3 years), leaves 825 days. etcd 3.5 and the Go clients accept
ECDSA P-256 for server and client auth. A later switch to a post-quantum
signature algorithm becomes a routine rotation of this kind: change
`KEY_ALG` / the key generation in the script, then run the CA rotation
below.

The existing CA (RSA-4096, 10 years) stays valid until you rotate it with
`ROTATE=ca`; the new lifetime only applies to a freshly generated CA. The
script refuses to issue a leaf that would outlive the CA.

Calendar: rotate leaves about 60 days before they expire (825 days) and
the CA about 6 months before it expires (1095 days). The script prints
every expiry date. Check live certs any time:

```bash
openssl s_client -connect 192.168.60.188:2379 </dev/null 2>/dev/null | openssl x509 -noout -enddate
```

### A. Routine leaf rotation (CA unchanged)

Needs the CA key (`tmp/etcd-pki/ca-key.pem`) to be available on the
operator machine. If it is not, restore it from the offline backup first.

1. Reissue every leaf under the existing CA:
   ```bash
   ROTATE=leaves ./scripts/gen_etcd_pki.sh
   ```
2. Re-vault the deerhide side (`etcd_server_pem`, `etcd_server_key`,
   `coredns_etcd_client_pem`, `coredns_etcd_client_key`; the table above
   shows the source files) with `./scripts/encrypt_ansible-vault_file.sh`.
3. Hand off to velmios-infrastructure (see next section): update
   `secrets/external-dns/etcd-client.{red,green}.sops.yaml`, re-seal, merge.
4. Apply on melissa: `cd ansible && ansible-playbook melissa-playbook.yml --limit melissa`
   (recreates `svc_etcd` and `svc_coredns` with the new certs).
5. Verify and clean up:
   ```bash
   openssl s_client -brief -connect 192.168.60.188:2379 -groups X25519MLKEM768 </dev/null
   ```
   then check external-dns logs on red and green, and `rm -rf tmp/etcd-pki`
   (keep the CA key only in the offline backup).

Client leaves can be rolled independently of the server leaf because the
CA is unchanged, so the order of steps 3 and 4 does not matter.

### B. CA rotation (zero-downtime, two phases)

The script keeps the old CA and writes a bundle so every side trusts both
CAs before any leaf changes.

1. `ROTATE=ca ./scripts/gen_etcd_pki.sh` produces a new `ca.pem`, new
   leaves, `ca-old.pem` and `ca-bundle.pem` (new CA + old CA).
2. Phase 1, trust: roll out `ca-bundle.pem` as the trust anchor only.
   Vault it as `etcd_ca_pem` and apply the melissa playbook (etcd and CoreDNS
   now trust old and new). In velmios-infrastructure put `ca-bundle.pem` into
   `ca.crt` of both SOPS sources, re-seal, merge, let Argo sync. Keep the old
   leaves in place for this phase. Confirm external-dns and CoreDNS still work.
3. Phase 2, leaves: vault the new `etcd-server*` / `coredns-client*` leaves,
   put the new `extdns-{red,green}-client*` into the SOPS sources, re-seal,
   merge, then apply the melissa playbook. Verify with the probe above.
4. Phase 3, tidy: after a few days, replace the bundle by the new `ca.pem`
   alone on both sides (same flow as phase 1) and delete `ca-old.pem` and
   the old CA key.

Rollback at any phase: re-vault / re-seal the previous files (the bundle
contains the old CA, so old leaves keep working through phases 1 and 2).

## Upgrading etcd / CoreDNS (post-quantum TLS)

Versions are pinned in `ansible/group_vars/all/coredns.yml`
(`etcd_docker_image_version`, `coredns_docker_image_version`). etcd must be
built with Go >= 1.24 for the listener to negotiate `X25519MLKEM768`.
Stay on the latest 3.5.x patch; 3.6 is a separate, deliberate upgrade
(3.5 -> latest 3.5.x -> 3.6, never skip minors).

### Pre-upgrade snapshot

```bash
ssh melissa
docker exec svc_etcd etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/tls/etcd-ca.pem \
  --cert=/etc/etcd/tls/etcd-server.pem --key=/etc/etcd/tls/etcd-server-key.pem \
  snapshot save /etcd-data/pre-upgrade.db
docker exec svc_etcd etcdutl snapshot status /etcd-data/pre-upgrade.db -w table
sudo cp -a <etcd_data_dir>/pre-upgrade.db ~/etcd-pre-upgrade-$(date +%F).db
docker inspect --format '{{.Config.Image}} {{.Image}}' svc_etcd svc_coredns   # record old images
```

### Upgrade

```bash
cd ansible && ansible-playbook melissa-playbook.yml --limit melissa --check --diff
ansible-playbook melissa-playbook.yml            # recreates svc_etcd, then svc_coredns
```

### Verify

```bash
# expect: Negotiated TLS1.3 group: X25519MLKEM768
openssl s_client -brief -connect 192.168.60.188:2379 -groups X25519MLKEM768 </dev/null
# classical clients must still work
openssl s_client -brief -connect 192.168.60.188:2379 -groups X25519 </dev/null
dig @192.168.60.188 www.velmios.io +short
```

Then confirm external-dns on red and green still syncs (no etcd errors in
`kubectl -n external-dns logs deploy/external-dns`).

### Rollback

Revert the two version pins, re-run the playbook. The data dir is
forward-compatible within 3.5.x, so no restore is normally needed; if
`/etcd-data` is damaged, stop `svc_etcd`, move the data dir aside and run
`etcdutl snapshot restore` from the snapshot above.
