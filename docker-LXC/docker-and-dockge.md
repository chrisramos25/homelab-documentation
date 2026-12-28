# Docker & Dockge (`debianvm`)

Container runtime and Compose stack management notes for **`debianvm` (VM `102`)** running on Proxmox VE (`PVE-RACK-01`).

## Architecture & Scope

- **Host VM:** `debianvm` (VM `102`) on `192.168.8.0/24`
- **Upstream Router:** GL.iNet GL-SFT1200 (Opal)
- **Managed Stacks:** Immich, NetAlertX (and future Compose services)
- **Scope:** Local Docker Engine + Dockge UI (no `.env` secrets, tokens, or private keys committed to Git)

## 1. Install Docker Engine & Compose Plugin

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL [https://download.docker.com/linux/debian/gpg](https://download.docker.com/linux/debian/gpg) | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] [https://download.docker.com/linux/debian](https://download.docker.com/linux/debian) \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"

```

Log out and back in (or run `newgrp docker`), then verify:

```bash
docker --version
docker compose version
systemctl status docker --no-pager

```

## 2. Deploy Dockge

Keep persistent stacks under `/opt/stacks` (or your chosen data directory) and store Dockge's own Compose file in `/opt/dockge`:

```bash
sudo mkdir -p /opt/dockge /opt/stacks
cat <<'EOF' | sudo tee /opt/dockge/compose.yaml >/dev/null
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
      - /opt/stacks:/opt/stacks
    environment:
      - DOCKGE_STACKS_DIR=/opt/stacks
EOF

docker compose -f /opt/dockge/compose.yaml up -d

```

Open `http://<DEBIANVM_IP>:5001`, create your admin account, and confirm Dockge detects `/opt/stacks`.

## 3. Stack Workflow & Repo Hygiene

* Put non-secret Compose templates under `compose/` in this repo using placeholders (e.g., `<DB_PASSWORD>`, `<SECRET_KEY>`).
* Keep real `.env` files, API tokens, and upload volumes outside Git (or ignored via `.gitignore`).
* Snapshot VM `102` in Proxmox before major Docker/OS upgrades.

## 4. Day-Two Commands & Troubleshooting

```bash
docker ps
docker compose -f /opt/dockge/compose.yaml logs -f --tail=100
docker system df

```

* **Stack stuck on pull/network:** Check VM `102`'s DNS/gateway (`192.168.8.x` -> Opal / AdGuard Home LXC `101`).
* **Disk filling up on 256 GB host SSD:** Prune unused images only after confirming active stacks (`docker image prune -f`), and monitor VM `102` storage in Proxmox.

