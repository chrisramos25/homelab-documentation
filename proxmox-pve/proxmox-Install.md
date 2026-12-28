# Proxmox VE Installation

Installation notes for deploying **Proxmox VE** on the **Lenovo ThinkCentre M910q Tiny** (i7, 16 GB RAM, 256 GB SSD) inside the 10-inch mini-rack homelab.

## Hardware & Network Context

- **Host:** Lenovo ThinkCentre M910q Tiny (`PVE-RACK-01`)
- **Storage:** 256 GB SSD (no DAS in current scope)
- **Subnet:** `192.168.8.0/24` behind the GL.iNet GL-SFT1200 (Opal) router
- **Scope:** Core virtualization host (no UPS, no ZimaOS, no VirtualBox AD lab)

## 1. Prepare Bootable USB Media

1. Download the official Proxmox VE ISO from `proxmox.com` and verify the checksum.
2. Flash the ISO to a USB drive using balenaEtcher, Rufus (DD mode), or `dd`.
3. Plug the USB drive into a rear USB port on the ThinkCentre M910q.

## 2. BIOS / UEFI Settings (ThinkCentre M910q)

- Enable virtualization extensions (Intel VT-x / VT-d) if disabled.
- Set boot mode to UEFI and temporarily prioritize the USB installer.
- Disable fast/unattended quirks that interfere with Linux installers.

## 3. Install Proxmox VE

1. Boot from the USB drive and select **Install Proxmox VE (Graphical)**.
2. Accept the EULA and select the 256 GB SSD as the target disk.
3. Set location, time zone, and a strong `root` password plus admin email.
4. Assign a static IPv4 address in `192.168.8.0/24` (outside the Opal DHCP pool if possible), gateway, and DNS server.
5. Complete installation, remove the USB drive, and reboot.

## 4. Initial Access & Verification

- Open `https://<PROXMOX_IP>:8006` from a client on the lab network and log in as `root`.
- Confirm storage pools (`local` and `local-lvm`) and network interface link status in the web UI.