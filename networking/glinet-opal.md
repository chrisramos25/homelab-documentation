# GL.iNet GL-SFT1200 (Opal) Networking

Notes on topology, performance tuning, and troubleshooting for the **GL.iNet GL-SFT1200 (Opal)** router isolating the lab subnet in the 10-inch rack homelab.

## Hardware & Subnet Context

- **Router:** GL.iNet GL-SFT1200 (Opal) — Wi-Fi 5 (AC1200), 1 GHz dual-core CPU, 128 MB RAM, Gigabit WAN/LAN ports
- **Lab Subnet:** `192.168.x`
 (double-NAT behind the upstream home gateway)
- **Connected Gear:** Proxmox host (`PVE-RACK-01`), LXCs (`101` AdGuard Home, `103` Uptime Kuma, `106` Homarr), `debianvm` (VM `102`), TP-Link TL-SG108E switch, and Rock64 kiosk (`192.168.8.147`)

## Why It Can Feel Slower Than Main Wi-Fi

- **2.4 GHz Repeater Airtime Split:** Repeating an upstream Wi-Fi network over 2.4 GHz cuts effective throughput and adds congestion compared to a wired WAN feed.
- **Wi-Fi 5 & Hardware Ceiling:** Older 802.11ac radios and 128 MB RAM limit peak speeds under heavy transfers.
- **VPN / Encryption Overhead:** OpenVPN (~12 Mbps) and Tor bottleneck the CPU quickly; WireGuard is lighter (~65 Mbps), and off is fastest.
- **Extra Routing / DNS Hops:** Double NAT plus AdGuard Home filtering can add latency even when local switch traffic is fine.

## Troubleshooting & Tuning

1. **Prefer Wired Ethernet WAN:** Run a cable from the main gateway or wall jack into the Opal's **WAN** port and disable the wireless repeater uplink.
2. **Switch Repeater Band (If Wireless Only):** If Ethernet WAN isn't possible, move the repeater uplink to 5 GHz when signal strength allows.
3. **Check Switch Link Speeds:** Confirm wired links on the TP-Link TL-SG108E negotiate at `1000 Mbps` rather than falling back to `100 Mbps`.
4. **Pause Heavy VPN Policies:** Disable any VPN client/policy on bulk traffic while testing baseline throughput.
5. **Verify Firmware:** Check the GL.iNet admin panel for current firmware builds to avoid driver regressions.
