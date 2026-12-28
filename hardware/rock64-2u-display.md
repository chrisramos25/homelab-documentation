# Rock64 2U Ultrawide Display (Always-On)

Notes for running **Armbian (Ubuntu Resolute)** with **Xfce** on a **Rock64** SBC to display the Homarr `rack-screen` board on the 2U rack monitor.

## 1. Browser Setup (`falkon`)

`falkon` (`arm64`) is used as a lightweight alternative to Chromium for the 2U display.

### Fix Qt5 `postinst` Symlink Issue (If Encountered)

```bash
sudo mkdir -p /usr/share/qt5
sudo dpkg --configure -a
sudo apt -f install -y

```

Verify:

```bash
which falkon
ls -la /usr/share/qt5
dpkg -l falkon

```

## 2. Launch Fullscreen via SSH

```bash
pkill -f falkon
DISPLAY=:0 setsid falkon --fullscreen [http://192.168.8.101:3000/boards/rack-screen](http://192.168.8.101:3000/boards/rack-screen) >/dev/null 2>&1 < /dev/null &

```

## 3. Remote Reload via SSH

Restarting Falkon is the most reliable way to force a fresh load of `rack-screen`:

```bash
pkill -f falkon
DISPLAY=:0 setsid falkon --fullscreen [http://192.168.8.101:3000/boards/rack-screen](http://192.168.8.101:3000/boards/rack-screen) >/dev/null 2>&1 < /dev/null &

```

If targeting the window directly with `xdotool`, match by window title rather than assuming a fullscreen class match.

## 4. Keep Display Always-On & Auto-Login

### Mask Sleep Targets

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target

```

### Disable `systemd-logind` Idle/Power/Lid Actions

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/99-no-sleep.conf >/dev/null <<'EOF'
[Login]
HandlePowerKey=ignore
HandleSuspendKey=ignore
HandleHibernateKey=ignore
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
EOF
sudo systemctl restart systemd-logind

```

### Enable LightDM Auto-Login

```bash
sudo mkdir -p /etc/lightdm/lightdm.conf.d
sudo tee /etc/lightdm/lightdm.conf.d/99-autologin.conf >/dev/null <<'EOF'
[Seat:*]
autologin-user=cramos7199
autologin-user-timeout=0
autologin-session=xfce
EOF

```

### Disable X11 Blanking, DPMS & Screen Lockers

```bash
DISPLAY=:0 xset s off -dpms s noblank
sudo apt-get purge -y light-locker xfce4-screensaver 2>/dev/null || true

```

Add an autostart entry at `~/.config/autostart/keep-display-on.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Keep Display On
Exec=sh -c 'sleep 2; xset s off -dpms s noblank'
X-GNOME-Autostart-enabled=true

```

### Console Blanking

```bash
echo 'TERM=linux setterm -blank 0 -powerdown 0 -powersave off >/dev/tty0 2>/dev/null || true' | sudo tee /etc/rc.local >/dev/null
sudo chmod +x /etc/rc.local

```

### Autostart Homarr Kiosk on Boot

```bash
mkdir -p ~/.config/autostart
cat <<'EOF' > ~/.config/autostart/homarr-kiosk.desktop
[Desktop Entry]
Type=Application
Name=Homarr Kiosk
Exec=sh -c 'sleep 5; falkon --fullscreen [http://192.168.8.101:3000/boards/rack-screen](http://192.168.8.101:3000/boards/rack-screen)'
X-GNOME-Autostart-enabled=true
EOF

```

## 5. Verification

```bash
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target
DISPLAY=:0 xset q | grep -A 3 -E "Screen Saver|DPMS"
cat /sys/module/kernel/parameters/consoleblank

```

```

```
