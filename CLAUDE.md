# Homelab Ansible

Provisions a live Proxmox home network. Playbooks are thin wrappers over `roles/`.
What each playbook does is in `README.md`.

## Before changing anything

- Read the matching section of `docs/architecture.md` first. Many things that look wrong are deliberate LXC or Proxmox workarounds: `command: systemctl`, `sysctl -p`, touched firewall files, create-only provisioning.
- Update that doc when a design decision changes.

## Verify every change

1. `ansible-playbook <playbook>.yml --syntax-check`
2. `pre-commit run --all-files` (yamllint + ansible-lint, same as CI)
3. `ansible-playbook <playbook>.yml --check --diff`, for each playbook that uses the changed role

`--check` connects to the real hosts and skips most `command` tasks, so a clean dry run does not prove those work. Say so when reporting results.

After an approved deploy, run the playbook again with `--tags validate`.

## Ask before running

- Any playbook without `--check`, including `update-all.yml`. Show the dry-run result first.
- Any command over SSH that changes a host, or `pct`, `pvesh` or `zfs` commands that write.

Highest risk:

- `deploy-dns.yml`: DNS and DHCP for the whole network
- `deploy-proxmox-firewall.yml`: can cut off access to the host and containers
- `deploy-proxmox-host.yml`: affects every container

## Config and secrets

- This repo is public. `group_vars/*.yml` and `inventory.ini` are gitignored, and this working copy is their only home. Never commit, delete or overwrite them wholesale.
- When adding or renaming a variable, update the matching `.example` file with a placeholder value.
- Encrypt secrets with `ansible-vault encrypt_string`. Do not print decrypted values.
- Put `no_log: true` on tasks that handle secrets, so `--diff` does not show them.
