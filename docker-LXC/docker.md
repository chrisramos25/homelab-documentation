# Running Docker Stacks (`debianvm` / Dockge)

Documentation for the Docker Compose stacks currently **active** on [Dockge](http://192.168.x:5001/compose/dockge) (`192.168.x:5001`), running on `debianvm` (VM `102`) behind the GL.iNet GL-SFT1200 (Opal) router (`192.168.x/24`).

## Active Stacks Snapshot

| Stack | Status | Role | Notes |
| --- | --- | --- | --- |
| `actualbudget` | Active | Personal budgeting & finance tracking | Self-hosted ledger |
| `dockge` | Active | Docker Compose stack manager (`louislam/dockge:1`) | Stacks dir mapped to `/home/christian/stacks` -> `/opt/stacks` |
| `immich` | Active | Photo & video backup / library | Check storage growth on VM `102` |
| `jellyfin` | Active | Media server | Note: Proxmox CT `104 (jellyfin)` is stopped; running stack is here |
| `netalertx` | Active | Network device discovery & presence alerts | Monitors LAN/lab clients |

*(Exited stack `gluetun` is omitted from active scope.)*

## 1. `dockge`

- **Image:** `louislam/dockge:1` (`healthy`, port `5001`)
- **Compose Layout:**
  ```yaml
  services:
    dockge:
      image: louislam/dockge:1
      container_name: dockge
      restart: unless-stopped
      ports:
        - "5001:5001"
      volumes:
        - /var/run/docker.sock:/var/run/docker.sock
        - ./data:/app/data
        - /home/christian/stacks:/opt/stacks
      environment:
        - DOCKGE_STACKS_DIR=/opt/stacks

```

* **Maintenance:** Use **Edit / Update** in Dockge for image pulls; keep stack backups before editing `compose.yaml`.

## 2. `actualbudget`

* **Role:** Self-hosted budget and transaction tracking.
* **Maintenance:** Back up SQLite/data volumes regularly before major version bumps; keep encryption keys and session tokens out of Git.

## 3. `immich`

* **Role:** Photo and video backup/management.
* **Maintenance:** Watch upload/thumbnail volume usage closely—VM `102` is at **89.6%** memory usage on the Proxmox view, so monitor container RAM limits and disk headroom.

## 4. `jellyfin`

* **Role:** Media streaming.
* **Maintenance:** Keep transcoding/media paths consistent and avoid running duplicate media services at the same time as stopped Proxmox CT `104 (jellyfin)`.

## 5. `netalertx`

* **Role:** LAN/subnet device tracking and alerts.
* **Maintenance:** Review scan intervals and ignore/label known static lab hosts (`192.168.8.x`) to cut noise.

## Shared Stack Hygiene

* Never commit `.env` files, API tokens, database passwords, or VPN/proxy credentials.
* Snapshot VM `102` in Proxmox before major Docker or stack upgrades.

```

<FollowUp label="Want a quick check on why VM 102 is at 89.6% memory?" query="How do I check which container in my running Dockge stacks is driving VM 102's 89.6% memory usage?"/>

```