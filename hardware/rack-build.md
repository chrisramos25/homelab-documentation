# Hardware & Rack Build

Physical layout and cabling notes for the **10-inch 6U mini-rack homelab**.

## Rack Elevation (Top to Bottom)

| Position | Component | Notes |
| --- | --- | --- |
| **Top** | GL.iNet GL-SFT1200 (Opal) | Isolates the `192.168.8.0/24` lab subnet |
| **2U Display** | 2U Rack-Mount Ultrawide LCD | Driven via HDMI + dedicated 5V power |
| **Patch Panel** | Rapink CAT6A 1U Patch Panel | Front-facing keystones for clean runs |
| **Switch** | TP-Link TL-SG108E | 8-port Gigabit managed switch |
| **Compute** | Lenovo ThinkCentre M910q Tiny | Proxmox VE host (i7, 16 GB RAM, 256 GB SSD) |
| **PDU** | Nodeqore 10-Inch Rack PDU | Rear-facing outlets inside the rack |


## Cabling & Performance Notes

- Prefer a wired Ethernet WAN uplink into the Opal over wireless 2.4 GHz repeater mode when throughput matters.
- Verify Gigabit (`1000 Mbps`) link negotiation on the TP-Link switch through admin panel where supported.