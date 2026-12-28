# AdGuard Home

Network-wide DNS ad-blocking, tracker filtering, and query logging running in **Proxmox LXC `101`** on the `192.168.x` lab subnet.

## Architecture & Context

- **Host:** Proxmox VE (`PVE-RACK-01`, Lenovo ThinkCentre M910q Tiny)
- **Guest:** LXC `101`
- **Upstream Router:** GL.iNet GL-SFT1200 (Opal)
- **Scope:** Local DNS filtering for lab/LAN clients (no public exposure, no secrets or tokens stored in Git)

## 1. Initial Setup & Web UI

1. Provision LXC `101` with a static IPv4 address in `192.168.x` (outside the Opal DHCP pool).
2. Install AdGuard Home and complete the initial wizard on port `3000` (admin panel moves to port `80` or your configured reverse proxy/port after setup).
3. Set a strong admin password and verify DNS listener binding on port `53`.

## 2. Router & Client DNS Configuration

- **Option A (Subnet-wide via Opal):** Point the GL.iNet Opal DHCP DNS setting to LXC `101`'s IP so clients automatically receive filtered DNS.
- **Option B (Targeted clients):** Assign LXC `101` manually on specific VMs, LXCs, or test devices while troubleshooting.
- **Upstream DNS resolvers:** Configure encrypted upstreams (such as DoH/DoT resolvers) and enable fallback/bootstrap DNS so resolution survives transient outages.

## 3. Blocklists, Rewrites & Safe Habits

- Start with 1–2 reputable blocklists (e.g., Hagezi Light/Pro or OISD) before stacking aggressive lists that can break SSO, banking, or telemetry needed by updates.
- Use **DNS Rewrites** for clean local hostnames pointing to internal services (such as Homarr on LXC `106` or Uptime Kuma on LXC `103`).
- Keep query logs retention reasonable to protect LXC `101`'s disk space on the 256 GB host SSD.

## 4. Verification & Troubleshooting

Check service status and test resolution from a client or LXC shell:

```bash
systemctl status AdGuardHome --no-pager
dig @<ADGUARD_IP> example.com
nslookup homarr.lan <ADGUARD_IP>