# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Traefik role now recreates the container when a published port is removed
  and restarts it when `traefik.yml` changes (TEST-521). Without this, the
  TEST-521 change left the unauthenticated API on :8080 published and running
  on every host.

### Security

- The CoreDNS etcd client key on melissa is no longer world-readable
  (TEST-1008). The svc_coredns role no longer runs a recursive `chmod 777` on
  its data dir. The TLS dir (0750), the etcd client key (0600), the cert and
  the CA (0644) are now owned by `coredns_container_uid` (65532), the nonroot
  uid the CoreDNS image runs as, and the container user is set explicitly.

### Changed

- melissa etcd upgraded from `v3.5.15` to `v3.5.36` (TEST-511), built with
  Go 1.26 so the :2379 mTLS listener negotiates the post-quantum hybrid
  group X25519MLKEM768. CoreDNS image pinned to `1.15.0` instead of
  `latest`. See `docs/CORE_DNS_AND_ETCD.md` for upgrade and rollback steps.
- Traefik ACME resolver `cloudflare` now requests EC256 certificates
  (TEST-520) instead of the default RSA-4096. Existing certificates in
  acme.json are replaced only at renewal or after acme.json is cleared.
- Pin every remaining `:latest` container image in `ansible/group_vars` to an
  exact version (TEST-523): MinIO, Dex, Portainer CE and agent, otel-lgtm,
  Alloy, HAProxy, httpd, netboot.xyz and TeamSpeak by tag, SVN by arm64 image
  digest (only floating tags are published). The Portainer agent tag is now a
  variable (`portainer_agent_docker_image_version`). Traefik and CoreDNS/etcd
  are owned by other tickets. See README, section Image bump process.

### Security

- Ansible now verifies SSH host keys (TEST-522). `host_key_checking` is on,
  `StrictHostKeyChecking=yes`, and `UserKnownHostsFile` points at the new
  committed `ansible/known_hosts` (ssh-keyscan of the nine managed hosts).
  A changed host key fails closed.

### Fixed

- Bunryl `svc_seaweedfs` memory limit raised from 2G to 4G (TEST-995). At
  2G the weed server swapped and stalled, and the S3 gateway then returned
  empty bodies and HTTP 500s. pgBackRest repo2 lost WAL on all five Velmios
  clusters on 2026-12-14. Applying recreates the container: take a repo2
  differential backup on each cluster afterwards.
- Pin Traefik to the exact tag 3.7.20 (TEST-512) instead of the floating 3.7
  minor, so hosts cannot drift. giustina was measured on 3.0.4, which does not
  negotiate hybrid ML-KEM; bunryl ran 3.7.17 and marlene 3.7.1.
- Close the unauthenticated Traefik API (TEST-521): `api.insecure` is now
  false, port 8080 is no longer published, and the dashboard router on
  websecure is removed because the repo has no auth middleware or credential
  source to protect it with.
- LAN CoreDNS on melissa now forwards the `velmios.io` apex upstream
  (TEST-500). The etcd plugin answered the apex with every internal LB IP
  published under the zone, so `https://velmios.io` failed on the LAN while
  `www.velmios.io` worked. Subdomains still resolve from etcd.

### Added

- Bunryl SeaweedFS T2 backup targets for Velmios (TEST-317): eight
  `velmios-t2-*` buckets, versioned and object-locked (GOVERNANCE, 30 d
  default retention) with non-current versions expiring after 30 d, plus
  four per-cluster, per-purpose writer identities scoped to Read/Write/List
  on their own buckets (no Admin). Buckets are created from the controller
  with the admin key, so it never lands on a cluster. New
  `ansible/bunryl-seaweedfs-playbook.yml` applies only `svc_seaweedfs`.
  Adds `boto3` for the `amazon.aws` / `community.aws` S3 modules.
- Bunryl SeaweedFS (`svc_seaweedfs`) beside MinIO: S3 at
  `seaweedfs.bunryl.deerhide.run` / `s3.bunryl.deerhide.run`, admin at
  `console-seaweedfs.bunryl.deerhide.run`, CoreDNS hosts, vaulted admin +
  `bunryl-pulumi-stg` / `bunryl-pulumi-prd` S3 identities. Comment out
  `cli_minio` on bunryl/claudia (community `mc` download returns HTTP 410).
- `svc_coredns` is now the source of truth for the melissa CoreDNS
  container. The Corefile (previously deployed by
  `infra_deerhide_private/ansible/roles/svc_coredns_files`) lives at
  [`ansible/roles/svc_coredns/templates/Corefile.j2`](ansible/roles/svc_coredns/templates/Corefile.j2).
  `deerhide.run`, `host`, and the catch-all `.` block are kept verbatim;
  the static `velmios.io { hosts {} }` block is replaced by an `etcd`
  zone that reads from a sibling `svc_etcd` container.
- `svc_etcd` (etcd v3.5, mTLS-only) backing the `velmios.io` CoreDNS
  zone. Driven by [`ansible/roles/svc_coredns/tasks/setup_etcd.yml`](ansible/roles/svc_coredns/tasks/setup_etcd.yml)
  with `--client-cert-auth` enforced and HTTPS-only client listener on
  `:2379`. Records are populated by `external-dns` running on the red
  and green Talos clusters (`argocd/apps/platform/external-dns.yml` in
  `laelidona/velmios-infrastructure`).
- [`scripts/gen_etcd_pki.sh`](scripts/gen_etcd_pki.sh) generates the
  CA + server cert + per-client (CoreDNS, external-dns red, external-dns
  green) certificates in `tmp/etcd-pki/`. The deerhide-side material is
  vaulted into `ansible-vars.yml` and applied by
  [`ansible/roles/svc_coredns/tasks/setup_etcd_pki.yml`](ansible/roles/svc_coredns/tasks/setup_etcd_pki.yml);
  the external-dns slice is handed off to the velmios SOPS pipeline.
- [`docs/CORE_DNS_AND_ETCD.md`](docs/CORE_DNS_AND_ETCD.md) documents the
  full architecture, PKI workflow, and rotation procedure.

### Fixed

- `svc_coredns`: stop returning empty answers on the LAN for
  `velmios.io` queries of types that `external-dns` does not publish
  into etcd (MX, TXT/SPF/DMARC/DKIM, CAA, NAPTR, TLSA), which broke
  email verification for applications running locally. The
  [`Corefile.j2`](ansible/roles/svc_coredns/templates/Corefile.j2)
  template now (1) adds `fallthrough` on the `etcd` plugin so true
  NXDOMAIN names (e.g. `unknown.velmios.io`) are forwarded upstream
  instead of being answered authoritatively, and (2) adds a second
  `velmios.io` server block gated by the `view` plugin that routes the
  public-only qtypes above straight to `forward . 192.168.60.1`. The
  NODATA case (apex name has A records in etcd, MX is asked) is
  otherwise unreachable from CoreDNS' etcd plugin since `fallthrough`
  there only triggers on NXDOMAIN.
- `svc_coredns`: publish `53/tcp` in addition to `53/udp` on the
  Docker container
  ([`setup_coredns.yml`](ansible/roles/svc_coredns/tasks/setup_coredns.yml)).
  Responses larger than the EDNS buffer (typical for TXT/SPF/DMARC
  bundles and busy MX answer sets) set the TC flag and clients retry
  over TCP; without the TCP port mapped, those retries hit
  `Connection refused` and the lookup fails. Both ports are now bound
  to the host's LAN IP via a new `coredns_listen_ip` variable
  ([`group_vars/all/coredns.yml`](ansible/group_vars/all/coredns.yml))
  instead of `0.0.0.0`, because `systemd-resolved` already holds
  `127.0.0.53:53` on melissa and Linux refuses an overlapping
  `0.0.0.0:53/tcp` bind (the old UDP-only mapping worked only because
  the UDP stack tolerates the overlap).
- `svc_netboot_xyz`: manage the assets nginx vhost
  (`/config/nginx/site-confs/default`) from Ansible with a template bound
  to `netboot_xyz_assets_port`. The upstream image only renders this file
  on the very first container start, so a stale `listen 80;` persisted in
  the bind-mounted volume kept colliding with Traefik (which owns host
  `:80` under `network_mode: host`), crash-looping nginx with
  `bind() to 0.0.0.0:80 failed (98: Address in use)`.

## [0.1.1] - 2026-05-26

### Fixed

- `svc_netboot_xyz`: switch the container to `network_mode: host` so the
  TFTP data channel (which uses a fresh ephemeral source port per RFC
  1350) is reachable from PXE clients. Docker's bridge NAT cannot track
  TFTP without the `nf_conntrack_tftp` helper, which produced
  `PXE-E18: Server response timeout` on bare-metal boot.

### Changed

- Bunryl SeaweedFS: raise `seaweedfs_volume_max` from 128 to 768 (1 GiB volumes, 768 GiB disk budget) and the server memory limit from 1G to 2G so the green+red staging copy fits.
- `svc_netboot_xyz`: move the assets nginx off port `80` to `8081`
  (`netboot_xyz_assets_port`) to avoid colliding with Traefik now that
  the container shares the host network namespace.
- `svc_netboot_xyz`: the assets Traefik service label now uses
  `netboot_xyz_assets_port` instead of the hardcoded `80`, so changing
  the port no longer requires touching the role.
- `svc_traefik`: add `host.docker.internal -> host-gateway` to the
  Traefik container's `/etc/hosts`. Traefik v3's Docker provider relies
  on this lookup to route to containers that use `network_mode: host`.

## [0.1.0] - 2026-05-26

### Added

- `svc_netboot_xyz` role to deploy netboot.xyz in Docker, exposing the
  TFTP UDP endpoint and publishing the web UI and assets host behind
  Traefik with Cloudflare TLS and HTTP to HTTPS redirection.
- `marlene-playbook.yml` and matching `host_vars/marlene.yml`, wired into
  the entrypoint `playbook.yml`, to provision the marlene host with
  updates, users, GPG, Docker, Traefik, Alloy, Portainer agent and the
  new netboot.xyz service.
- `group_vars/all/netboot_xyz.yml` with default container, port and
  storage settings for the netboot.xyz service.
- Initial `CHANGELOG.md` following the Keep a Changelog format to track
  notable project changes from this release onward.

### Changed

- Bump Traefik Docker image from `3.0` to `3.7` to pick up upstream fixes
  on a supported v3 line.
- Switch the Ansible stdout callback to the built-in `default` callback
  with `callback_result_format=yaml`, replacing the `community.general.yaml`
  callback that was removed in `community.general` 12.

### Fixed

- `operator_gpg` role now uses the actual fact name `operator_gpg_key_exists`
  in its `when` condition (instead of the undefined `gpg_key_exists`) and
  uses the negated boolean form, removing the `literal-compare` lint
  suppression.

[Unreleased]: https://github.com/DeerHide/infra_deerhide/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/DeerHide/infra_deerhide/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/DeerHide/infra_deerhide/releases/tag/v0.1.0
