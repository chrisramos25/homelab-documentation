* **CT `101` (`adguard`)** — 84.6% disk, 30.4% RAM, 1d 10h 21m uptime
* **CT `103` (`uptimekuma`)** — 57.0% disk, 21.2% RAM, 1d 10h 21m uptime
* **CT `106` (`homarr`)** — 19.9% disk, 16.5% RAM, 1d 10h 21m uptime

*(Stopped containers `100 (pihole)` and `104 (jellyfin)`, plus VMs `102 (debianvm)` and `110 (ZimaOS)`, are excluded.)*

Here is a single copy-pasteable Markdown file covering all three running LXCs—ready for `proxmox/running-lxcs.md` (or split into individual docs later):

```markdown
# Running Proxmox LXCs (`PVE-RACK-01`)

Documentation for the LXC containers currently running on **Proxmox VE 9.3.1** (`proxmox` node, `192.168.8.0/24` lab subnet behind the GL.iNet GL-SFT1200 Opal router).

## Snapshot (From Proxmox UI)

| CT ID | Name | Status | Disk Usage | Memory Usage | Uptime | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| `101` | `adguard` | Running | `84.6%` | `30.4%` | `1d 10h 21m` | `adblock`, `community-script` |
| `103` | `uptimekuma` | Running | `57.0%` | `21.2%` | `1d 10h 21m` | `analytics`, `community-script`, `monitoring` |
| `106` | `homarr` | Running | `19.9%` | `16.5%` | `1d 10h 21m` | `arr`, `community-script`, `dashboard` |

---

## 1. CT `101` — AdGuard Home (`adguard`)

Network-wide DNS filtering, ad-blocking, and local DNS rewrites for the `192.168.8.0/24` subnet.

- **Deployment:** Proxmox VE community script LXC
- **Attention Item:** Disk usage is at **84.6%**—watch query log retention and database growth so it does not fill the rootfs.
- **Quick Checks (from LXC shell or host):**
  ```bash
  pct status 101
  pct exec 101 -- df -h /
  pct exec 101 -- systemctl status AdGuardHome --no-pager

```

* **Maintenance Notes:**
* Keep 1–2 curated blocklists rather than stacking overlapping lists.
* Use DNS rewrites for internal hostnames (Homarr, Uptime Kuma, Dockge) and verify upstream/bootstrap DNS if Opal speeds fluctuate.



---

## 2. CT `103` — Uptime Kuma (`uptimekuma`)

Service uptime monitoring and `ntfy` alerting for Proxmox guests, Docker stacks, and external/SBC nodes.

* **Deployment:** Proxmox VE community script LXC
* **Attention Item:** Disk usage is at **57.0%**—review screenshot/retention settings if history grows large.
* **Quick Checks:**
```bash
pct status 103
pct exec 103 -- df -h /

```


* **Maintenance Notes:**
* Monitor critical endpoints (HTTP/HTTPS, TCP ports like SSH `22`, and Ping checks for the Rock64 display node).
* Route alerts to `ntfy` and avoid storing webhook secrets or tokens in Git.



---

## 3. CT `106` — Homarr (`homarr`)

Primary homelab dashboard and source for the `rack-screen` kiosk board displayed on the 2U ultrawide rack monitor.

* **Deployment:** Proxmox VE community script LXC
* **Disk / Memory:** `19.9%` disk, `16.5%` RAM (healthy headroom)
* **Quick Checks:**
```bash
pct status 106
pct exec 106 -- df -h /

```


* **Maintenance Notes:**
* Keep board layouts tuned for both desktop management and the 2U ultrawide kiosk view.
* Back up LXC `106` (or export board configs) before major upgrades.



---

## Shared LXC Hygiene

* **Backups & Snapshots:** Snapshot a container before upgrades; remove stale snapshots once verified.
* **Secrets:** Keep API keys, tokens, and `.env` files out of this repository.

```

<FollowUp label="Want a quick cleanup checklist for CT 101's 84.6% disk usage?" query="Give me a safe cleanup checklist for Proxmox LXC 101 (AdGuard Home) at 84.6% disk usage without breaking DNS."/>

```