# 10-Inch Rack Homelab Documentation

Self-hosted homelab running on a **Lenovo ThinkCentre M910q** with **Proxmox VE**, housed in a white **Tecmojo 10-inch 6U mini rack** behind a **GL.iNet GL-SFT1200 (Opal)** router.

## Repository Structure

- [Hardware & Rack Build](hardware/rack-build.md)
- [Rock64 2U Ultrawide Display](hardware/rock64-2u-display.md)
- [Proxmox Install](proxmox/proxmox-install.md)
- [Proxmox Post-Install](proxmox/post-install.md)
- [GL.iNet Opal](networking/glinet-opal.md)
- [AdGuard Home](networking/adguard-home.md)
- [Tailscale](networking/tailscale.md)
- [Docker & Dockge](containers/docker-and-dockge.md)
- [Immich](containers/immich.md)
- [NetAlertX](containers/netalertx.md)
- [Homarr](monitoring/homarr.md)
- [Glances](monitoring/glances.md)
- [Uptime Kuma](monitoring/uptime-kuma.md)

## Services Inventory

| Service | Host / Location | Role |
| --- | --- | --- |
| **GL.iNet GL-SFT1200 (Opal)** | Rack Top / Router | Dedicated lab subnet (`192.168.8.0/24`), DHCP, Wi-Fi |
| **AdGuard Home** | Proxmox LXC (`101`) | DNS ad-blocking & filtering |
| **Tailscale** | Node / VM | Remote mesh VPN access |
| **Docker** | `debianvm` (VM `102`) | Container runtime |
| **Dockge** | `debianvm` (VM `102`) | Docker Compose stack management |
| **Immich** | Dockge (`debianvm`) | Self-hosted photo & video backup |
| **NetAlertX** | Dockge (`debianvm`) | Network device discovery & alerts |
| **Homarr** | Proxmox LXC (`106`) | Main dashboard & dedicated `rack-screen` board |
| **Glances** | Host / VM | Live CPU, RAM, disk, and temperature metrics |
| **Uptime Kuma** | Proxmox LXC (`103`) | Service uptime monitoring & `ntfy` alerts |
| **Rock64 Kiosk** | SBC (`192.168.8.x`) | Armbian + Xfce + Falkon driving the 2U display |

## Security Note

No API tokens, `.env` secrets, private keys, router serials/MACs, or CA certificates are committed to this repository.