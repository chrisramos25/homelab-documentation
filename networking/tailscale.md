# Tailscale Mesh VPN

Remote access and management notes for reaching the 10-inch rack homelab outside the local network without exposing Proxmox, LXC web UIs, or SSH ports to the public internet.

## Architecture & Scope

- **Lab Subnet:** `192.168.x/24` behind the GL.iNet GL-SFT1200 (Opal) router
- **Typical Nodes:** Proxmox host (`PVE-RACK-01`), `debianvm` (VM `102`), and remote client devices (phone/laptop)
- **Scope:** Private WireGuard mesh access (no port forwarding, no auth keys or tokens committed to Git)

## 1. Install & Authenticate

On a Linux VM, LXC (with TUN/TAP enabled if needed), or host:

```bash
curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh
sudo tailscale up

```

Approve the device in the Tailscale admin console and consider disabling key expiry on persistent infrastructure nodes.

## 2. Subnet Router (Optional)

If you want remote devices to reach `192.168.x/24` services that do not run Tailscale directly (such as LXC UIs or the Rock64 kiosk):

```bash
sudo tailscale up --advertise-routes=192.168.x/24

```

Then approve `192.168.x/24` in the Tailscale admin console and verify IP forwarding is enabled on the advertising node.

## 3. Daily Checks & Troubleshooting

```bash
tailscale status
tailscale ip -4
tailscale netcheck

```

* **Cannot reach `192.168.x` over Tailscale:** Confirm the subnet route is approved, **Accept routes** is enabled on the client, and no firewall rule on the Opal/LXC blocks `tailscale0`.
* **Double-NAT / slow relays:** Check `tailscale netcheck` to see if traffic is falling back to a DERP relay instead of a direct connection.

