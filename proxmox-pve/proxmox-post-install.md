# Proxmox VE Post-Install

Baseline hardening, repository cleanup, and day-two habits for `PVE-RACK-01` after initial Proxmox VE installation.

## 1. Switch to No-Subscription Repository

Without a paid enterprise subscription key, disable the enterprise APT source and enable the `pve-no-subscription` repository so updates work cleanly:

1. In the Proxmox web UI, select your node -> **Repositories**.
2. Disable `ceph.repo` / `pve-enterprise.list` if unused, and add the `pve-no-subscription` repository.
3. Refresh package lists and apply updates:


apt update && apt dist-upgrade -y

## LXC & VM Layout Conventions
Keep guest IDs and roles documented so dashboards and backups stay predictable:

LXC 101: AdGuard Home (DNS filtering)

VM 102 (debianvm): Docker + Dockge host (Immich, NetAlertX)

LXC 103: Uptime Kuma (monitoring + ntfy alerts)

LXC 106: Homarr (main dashboard + rack-screen board)

4. Backups, Snapshots & Secrets Hygiene
Schedule regular VM/LXC backups before major OS upgrades or Compose changes.

Take snapshots prior to risky edits, and remove stale snapshots once verified.

Keep API tokens, .env secrets, SSH private keys, and router credentials out of Git commits.