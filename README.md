# 10-Inch Rack Homelab Documentation

Self-hosted homelab running on a Lenovo ThinkCentre M910q with Proxmox VE, housed in a white Tecmojo 10-inch 6U mini rack behind a GL.iNet Opal travel router.

## Repository Structure
- [Proxmox Install](./01-proxmox-install/)
- [Networking & Access](./02-networking-and-access/)
  - [GL.iNet Opal (`glinet-opal.md`)](./02-networking-and-access/glinet-opal.md)
  - [AdGuard Home (`adguard-home.md`)](./02-networking-and-access/adguard-home.md)
  - [Tailscale (`tailscale.md`)](./02-networking-and-access/tailscale.md)
- [Docker & Stacks](./03-docker-and-stacks/)
  - [Docker & Dockge / Portainer (`docker-and-dockge.md`)](./03-docker-and-stacks/docker-and-dockge.md)
  - [Immich (`immich.md`)](./03-docker-and-stacks/immich.md)
  - [NetAlertX (`netalertx.md`)](./03-docker-and-stacks/netalertx.md)
- [Monitoring & Dashboards](./04-monitoring-and-dashboards/)
  - [Homarr (`homarr.md`)](./04-monitoring-and-dashboards/homarr.md)
  - [Glances (`glances.md`)](./04-monitoring-and-dashboards/glances.md)
  - [Uptime Kuma (`uptime-kuma.md`)](./04-monitoring-and-dashboards/uptime-kuma.md)
- [Hardware & Rack](./05-hardware-and-rack/6u-rack-build.md)

## Services Inventory

| Service | Host / Location | Role |
| :--- | :--- | :--- |
| **GL.iNet GL-SFT1200 (Opal)** | Rack Top / Router | Dedicated lab subnet (`192.168.8.0/24`), DHCP, Wi-Fi |
| **AdGuard Home** | Proxmox LXC (`101`) | DNS ad-blocking & filtering |
| **Tailscale** | Node / VM | Remote mesh VPN access |
| **Docker** | `debianvm` (VM `102`) | Container runtime |
| **Dockge / Portainer** | `debianvm` (VM `102`) | Container & Compose stack management |
| **Immich** | Dockge (`debianvm`) | Self-hosted photo & video backup |
| **NetAlertX** | Dockge (`debianvm`) | Network device discovery & alerts |
| **Homarr** | Proxmox LXC (`106`) | Main dashboard & dedicated rack display board |
| **Glances** | Proxmox Host (`192.168.8.10`) | Live CPU, RAM, disk, and temp metrics |
| **Uptime Kuma** | Proxmox LXC (`103`) | Service uptime monitoring & alerts |

## Security Note
No API tokens, `.env` secrets, private keys, or CA certificates are committed to this repository.