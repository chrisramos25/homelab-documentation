# 10-Inch Rack Homelab Documentation

Self-hosted homelab running on a Lenovo ThinkCentre M910q with Proxmox VE, housed in a 10-inch 6U rack behind a GL.iNet Opal travel router.

## Services Inventory

| Service | Runs On | Role |
| :--- | :--- | :--- |
| **GL.iNet (Opal)** | Router | Local subnet, DHCP, Wi-Fi |
| **AdGuard Home** | Proxmox LXC | DNS ad-blocking & filtering |
| **Tailscale** | Node / VM | Remote mesh VPN access |
| **Docker** | Debian VM (`debianvm`) | Container runtime |
| **Portainer / Dockge** | Debian VM (`debianvm`) | Container & Compose stack management |
| **Immich** | Dockge stack (`debianvm`) | Self-hosted photo & video backup |
| **NetAlertX** | Dockge stack (`debianvm`) | Network device discovery & alerts |
| **Homarr** | Proxmox LXC | Dashboard & dedicated rack screen layout |
| **Glances** | Proxmox host | Live CPU, RAM, disk, and temp metrics |
| **Uptime Kuma** | Proxmox LXC | Service uptime monitoring & alerts |

## Security Note
No API tokens, `.env` secrets, private keys, or CA certificates are stored in this repository.