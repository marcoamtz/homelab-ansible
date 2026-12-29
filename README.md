# Homelab Ansible

Ansible playbooks for provisioning Proxmox LXC containers with network services.

Playbooks are thin wrappers over roles in `roles/` — shared plumbing
(packages, locale, sysctl, the LXC systemctl workaround) lives in the
`common` role, and each service has its own role. See
[docs/architecture.md](docs/architecture.md) for the LXC-specific design
decisions.

## Playbooks

### `deploy-dns.yml` — NextDNS + Dnsmasq

Deploys [NextDNS CLI](https://github.com/nextdns/nextdns) and [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) for network-wide DNS filtering with split DHCP configuration.

- NextDNS CLI (signed apt repository) as the upstream encrypted DNS resolver
- Dnsmasq for DHCP and local DNS caching
- Per-device DNS bypass (route specific devices to ISP DNS instead of NextDNS)
- Static DHCP reservations
- Dnsmasq config validation before it is written and before any restart
- Stale config cleanup (removed local configs are removed from the server)
- Post-deploy DNS smoke test, run after the services restarted

> Note: the NextDNS CLI config enables `report-client-info`, and DNS queries
> are visible in your NextDNS dashboard (`log-queries` is off, so they are
> not copied to the container's journal). Dnsmasq does not
> forward per-device info (that would disable its cache), so queries show
> as coming from the DNS server, and cache hits are not logged.
> Adjust `roles/dns_server/templates/nextdns.conf.j2` if you don't want that.

### `deploy-tailscale.yml` — Tailscale Subnet Router

Deploys [Tailscale](https://tailscale.com) as a subnet router and exit node, bridging your local network into your tailnet.

- Tailscale install from its signed apt repository, and authentication
- IPv4 and IPv6 forwarding with SLAAC support (`accept_ra=2`)
- Static ULA address assignment (coexists with SLAAC GUA), re-applied at boot by a oneshot unit
- Subnet route and exit node advertising
- UDP GRO forwarding on `eth0` for higher forwarded throughput, re-applied at boot
- Post-deploy connectivity check

### `deploy-docker.yml` — Docker + Dockge

Deploys [Docker CE](https://docs.docker.com/engine/) and [Dockge](https://github.com/louislam/dockge) with initial compose stacks for media and download services.

- Docker CE installed via official apt repository
- Dockge as compose stack management UI
- Jellyfin media server with Intel Quick Sync hardware transcoding (render node via Proxmox `dev0`) and CJK subtitle fallback font
- Speedtest Tracker for internet speed monitoring
- qBittorrent torrent client with split storage (incomplete on NVMe, complete on NFS)
- Dual-stack IPv4/IPv6 networking with SLAAC for incoming IPv6 peer connections
- NFS mount validation before starting stacks (fails if bind mounts are not active)
- Weekly cron to prune Docker images unused for 15 days
- All service ports configurable via group_vars
- Post-deploy health checks

Dockge runs its own bundled Compose, which hashes the same compose file
differently from the host's. A stack Dockge last recreated (for example to
pull a new image) is recreated once more by the next `deploy-docker.yml` run,
with identical settings.

> Note: one-time manual step after the first Jellyfin deploy — in Dashboard → Playback →
> Transcoding, set "Fallback font folder path" to `/config/fonts` and enable fallback fonts.

### `deploy-monitoring.yml` — Uptime Kuma

Deploys [Uptime Kuma](https://github.com/louislam/uptime-kuma) on its own
container, so it keeps alerting when the Docker or DNS container is down.

- Docker CE + Uptime Kuma via the same `docker_host` / `compose_stack` roles
- Resolves via the router, not the DNS container, so alerts still go out when DNS breaks
- IPv6 DNS reset detection: a cron job reports to a Kuma Push monitor whether
  the router's RAs still advertise only our DNS server as RDNSS (ISP TR-069
  resets), so Kuma alerts on reset, recovery and missed runs

> One-time setup in the Kuma UI: create the admin user, an SMTP notification
> (`mail_*` settings from `group_vars/all.yml`), your HTTP/ping monitors, and a
> Push monitor (heartbeat interval ~10 min). Put the Push token in
> `ipv6_dns_check_push_token` and re-run the playbook.

### `deploy-proxy.yml` — Traefik Reverse Proxy

Deploys [Traefik](https://doc.traefik.io/traefik/) on its own container as the
HTTPS front door for every web UI, so they survive the Docker container being down
and are served with a valid certificate on the LAN.

- One Let's Encrypt wildcard certificate (`*.<proxy_domain>`) via the DuckDNS DNS-01
  challenge — outbound-only, so it works behind CGNAT with nothing exposed
- Routes from `proxy_routes`: `https://<name>.<proxy_domain>` to each backend,
  including the Proxmox UI and Synology DSM (self-signed backends)
- dnsmasq answers `<proxy_domain>` locally with the proxy's IP
- Direct HTTP ports on the Docker and Kuma containers only accept the proxy and
  Kuma (`web_clients` ipset), so logins no longer cross the LAN in plain text
- Post-deploy check: each route must answer 200 with a valid certificate

> One-time setup: create the DuckDNS subdomain and set its IPv4 to the proxy's
> LAN IP (leave IPv6 empty, and run no DuckDNS updater — it would overwrite
> it with your public IP). Point Jellyfin apps at `https://jellyfin.<proxy_domain>`.
> For remote access, add `<proxy_domain>` as a Tailscale split-DNS domain
> pointing to the DNS container.

### `deploy-proxmox-lxcs.yml` — LXC Provisioning

Creates the containers declared in `proxmox_lxcs` (`group_vars/proxmox_hosts.yml`).

- `pct create` from a Debian template (downloaded with `pveam` if missing), with the Ansible SSH key injected
- Raw `lxc.*` lines (e.g. `/dev/net/tun`) appended before first start; new containers are started
- Create-only: existing containers are never modified
- Drift check: declared keys are compared with the live `pct config`; differences are reported as an ignored failure

### `deploy-proxmox-host.yml` — Proxmox Host

Deploys host-level configuration to the Proxmox server.

- Weekly TRIM for the OS drive (`fstrim.timer`)
- Weekly TRIM for the ZFS tank pool (`zfs-trim-weekly@tank.timer`)
- Pre-start hookscript that blocks listed containers from booting until their NFS sources are mounted
- Postfix relay through the shared `mail_*` SMTP account, so Proxmox notifications (backups, ZFS, SMART) reach you — direct port-25 delivery is ISP-blocked
- Notifications mailed only at warning/error severity, plus mail to root (ZFS, SMART) — no "backup successful" mail
- A second matcher mails newly available host package updates, since the host is upgraded by hand
- Weekly archive of `/etc` (including `/etc/pve`) to `proxmox_host_config_backup_dir` — host config is in no vzdump backup
- Optional ZFS ARC size cap (`zfs_arc_max`)
- SSH password authentication disabled (key-only)
- `unattended-upgrades` limited to the Debian security archive
- Downloaded package files are not retained, and existing ones are cleaned

### `deploy-proxmox-firewall.yml` — Proxmox Firewall

Deploys firewall configuration to the Proxmox host, managing cluster-wide rules and per-container policies.

- Cluster firewall with security groups (DNS/DHCP, management, Tailscale, Docker, monitoring, reverse proxy)
- IPSet-based network aliases (local network, Tailscale network)
- Container-level firewall configs with IPv6 ipfilter for SLAAC
- Compiled ruleset validated with `pve-firewall compile`, and the firewall checked active
- Rollback: if the new configs fail to render or compile, the previous files are restored

### `update-all.yml` — Package Updates

Runs `apt dist-upgrade` on all LXC containers and shows which packages were upgraded.
The DNS container is upgraded first, on its own; the others only follow once DNS
resolves again (the run aborts otherwise).
Unused dependency packages are removed after upgrades. Downloaded package files are
not retained (configured by the `common` role on each container's own deploy).
No reboot handling on purpose: LXC containers share the host kernel, so container
upgrades never require one.

Between runs, `unattended-upgrades` runs on every container and the Proxmox host,
limited to the Debian security archive (no Docker/NextDNS/Tailscale/Proxmox repos, no reboots).
Everything else on the host is updated by hand (see the
[host setup guide](docs/proxmox-host-setup.md#host-updates)).

## Prerequisites

- Proxmox VE 8.2+ host, prepared per the [host setup guide](docs/proxmox-host-setup.md)
- Debian containers with systemd (created by `deploy-proxmox-lxcs.yml`, or by hand)
- `ansible-core` 2.15+ on your control machine
- SSH access to the containers and Proxmox host (key-based)
- Vault password file at `~/.ansible/vault_password` (see [Vault](#vault-encrypted-secrets) section)
- A [NextDNS](https://nextdns.io) account and profile ID (for DNS playbook)
- A [Tailscale](https://login.tailscale.com/admin/settings/keys) auth key (for Tailscale playbook)

## Setup

1. Install the required collections:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Copy the example files and fill in your values:

   ```bash
   cp inventory.ini.example inventory.ini
   cp group_vars/dns_servers.yml.example group_vars/dns_servers.yml
   cp group_vars/tailscale_nodes.yml.example group_vars/tailscale_nodes.yml
   cp group_vars/proxmox_hosts.yml.example group_vars/proxmox_hosts.yml
   cp group_vars/docker_hosts.yml.example group_vars/docker_hosts.yml
   cp group_vars/monitoring_hosts.yml.example group_vars/monitoring_hosts.yml
   cp group_vars/proxy_hosts.yml.example group_vars/proxy_hosts.yml
   cp group_vars/all.yml.example group_vars/all.yml
   ```

3. Edit `inventory.ini` with your server IPs and SSH settings.

4. Edit each `group_vars/*.yml`; the comments in the files explain the
   variables. Vault-encrypt the secrets (see [Vault](#vault-encrypted-secrets)).
   Optional overrides and their defaults are in `roles/*/defaults/main.yml`.

## Vault (Encrypted Secrets)

Sensitive values (`mail_password`, `speedtest_app_key`, `tailscale_auth_key`, `traefik_duckdns_token`) are encrypted inline using `ansible-vault`. The vault password file at `~/.ansible/vault_password` is referenced in `ansible.cfg`, so playbooks decrypt automatically.

**View a decrypted value:**

```bash
ansible localhost -m debug -a "var=mail_password" -e @group_vars/all.yml
```

**Encrypt a new value:**

```bash
ansible-vault encrypt_string 'my-secret-value' --name 'variable_name'
```

Copy the output and replace the variable in the relevant `group_vars/*.yml` file.

## Deploy

```bash
ansible-playbook deploy-proxmox-lxcs.yml
ansible-playbook deploy-proxmox-host.yml
ansible-playbook deploy-proxmox-firewall.yml
ansible-playbook deploy-dns.yml
ansible-playbook deploy-tailscale.yml
ansible-playbook deploy-docker.yml
ansible-playbook deploy-monitoring.yml
ansible-playbook deploy-proxy.yml
```

The firewall only lets the proxy and Kuma reach the service web ports, so the
web UIs are only reachable through `https://<name>.<proxy_domain>` once
`deploy-proxy.yml` has run.

Update all LXC container packages:

```bash
ansible-playbook update-all.yml
```

Dry run (no changes):

```bash
ansible-playbook deploy-proxmox-lxcs.yml --check
ansible-playbook deploy-proxmox-host.yml --check
ansible-playbook deploy-dns.yml --check
ansible-playbook deploy-tailscale.yml --check
ansible-playbook deploy-docker.yml --check
ansible-playbook deploy-monitoring.yml --check
ansible-playbook deploy-proxy.yml --check
ansible-playbook deploy-proxmox-firewall.yml --check
```

Partial runs via tags — tasks are tagged `install`, `config`, `service` or
`validate`, plus `provision` (LXC creation), `firewall`, `unattended`
(unattended-upgrades) and `cleanup` (apt cache):

```bash
# Re-render configs and restart what changed, skip package installs
ansible-playbook deploy-docker.yml --tags config,service

# Health checks only
ansible-playbook deploy-dns.yml --tags validate

# One-shot recursive reset of stack config ownership (off by default)
ansible-playbook deploy-docker.yml --tags fix-permissions
```

## Linting

```bash
pre-commit install        # once; runs yamllint + ansible-lint on commit
pre-commit run --all-files
```

CI runs the same hooks on every push to `main` and on pull requests
(`.github/workflows/lint.yml`).

## LXC Notes

The container roles include workarounds for Proxmox LXC containers —
`systemctl` via command instead of the `systemd` module, pinned
`resolv.conf`, sysctl via `sysctl -p` + a boot oneshot unit, a pre-start NFS gate on
the host. The reasoning for each lives in
[docs/architecture.md](docs/architecture.md).

## Backup

`group_vars/*.yml` and `inventory.ini` are gitignored — the public repo only
carries `.example` templates, so **this working copy is the only place your
live config exists**. Secrets inside the real files are vault-encrypted, and
the vault password lives at `~/.ansible/vault_password` (outside the repo).
Make sure both are covered by a backup: either a private git remote for the
real files, or including this directory and the vault password file in your
machine backup (Time Machine, restic, etc.).

Container and host backups, including the offsite copy, are described in the
[host setup guide](docs/proxmox-host-setup.md#7-backups).
