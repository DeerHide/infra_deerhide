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
script keeps the existing CA but reissues every leaf if you delete them
first.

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

In the velmios repo, paste them into the SOPS source
`secrets/external-dns/etcd-client.sops.yaml` and re-seal per cluster
with `secrets/scripts/seal.sh red` and `... green`. See that repo's
[`secrets/external-dns/README.md`](../../laelidona/velmios-infrastructure/secrets/external-dns/README.md)
(if present) or the platform README. The Argo CD `sealed-secrets`
ApplicationSet reconciles the result.

### Cleanup

```bash
rm -rf tmp/etcd-pki
```

## Rotation

1. Delete the leaf cert(s) you want to rotate from `tmp/etcd-pki/` and
   re-run `./scripts/gen_etcd_pki.sh` (CA is preserved when `ca-key.pem`
   is still present).
2. Re-vault the changed deerhide variables and reseal the changed
   external-dns secrets in velmios.
3. Re-apply the playbook on `melissa` and re-sync the affected Argo CD
   apps.

To rotate the CA, delete the whole `tmp/etcd-pki/` directory, regenerate
everything, and re-vault / re-seal all five entries on each side.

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
