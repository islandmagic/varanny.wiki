A headless, field-deployable VARA FM / VARA HF appliance on Debian Linux with Wine, varanny, rigctld, and built-in Wi-Fi Access Point.

⸻

# Overview

This project builds a self-contained Linux appliance capable of running:
	•	VARA FM
	•	VARA HF
	•	IC-705 CAT/PTT control (via rigctld)
	•	varanny modem lifecycle manager

It runs headless, requires no internet after setup, and provides:
	•	SSH access
	•	Wi-Fi Access Point (AP mode)
	•	Ethernet connectivity

Clients (Mac, iPhone, etc.) can connect via Wi-Fi or LAN and control the modem remotely.

⸻

# Architecture

Core Components
	•	Debian 13 (minimal)
	•	Wine (32-bit)
	•	Xvfb (virtual display)
	•	varanny (control plane)
	•	rigctld (CAT/PTT)
	•	hostapd (Wi-Fi AP)
	•	dnsmasq (DHCP server)

⸻

# Network Model
	•	Ethernet (enp1s0)
	•	DHCP client
	•	Wi-Fi (wlp2s0)
	•	Always-on Access Point
	•	Static IP: 192.168.50.1
	•	DHCP via dnsmasq

No interface switching. Both networks run simultaneously.

⸻

# Hardware Requirements
	•	x86_64 mini PC
	•	Wi-Fi adapter supporting AP mode
	•	USB connection to radio (e.g., IC-705)
	•	Optional: 12V power system

⸻

1. Create Debian Installer USB (macOS)

Download Debian 13 ISO.

diskutil list
diskutil unmountDisk /dev/diskX
sudo dd if=debian.iso of=/dev/rdiskX bs=4m status=progress
sync
diskutil eject /dev/diskX


⸻

2. Install Debian (Minimal)

Select:
	•	SSH server
	•	Standard system utilities
	•	No desktop environment
	•	Use package mirror (recommended)

Partitioning:
	•	Use entire disk
	•	Single partition

⸻

3. Base System Setup

Edit /etc/apt/sources.list:

sudo nano /etc/apt/sources.list

Add:

deb http://deb.debian.org/debian/ trixie main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware
deb http://deb.debian.org/debian/ trixie-updates main contrib non-free-firmware

Install packages:

sudo apt update
sudo apt install -y \
  sudo vim tmux curl wget git \
  openssh-server avahi-daemon \
  xauth x11-utils xvfb \
  wine wine32 winetricks \
  dnsmasq hostapd iw iproute2 \
  alsa-utils \
  golang-go \
  libhamlib-utils


⸻

4. Create Runtime User

sudo adduser --disabled-password --gecos "" vara
sudo usermod -aG audio,dialout vara


⸻

5. Setup Xvfb (Virtual Display)

sudo nano /etc/systemd/system/xvfb.service

[Unit]
Description=Virtual X framebuffer
After=network.target

[Service]
User=vara
Environment=DISPLAY=:1
ExecStart=/usr/bin/Xvfb :1 -screen 0 1280x800x24 -nolisten tcp
Restart=always

[Install]
WantedBy=multi-user.target

sudo systemctl daemon-reload
sudo systemctl enable xvfb
sudo systemctl start xvfb


⸻

6. Install VARA (Wine)

Create prefix:

sudo -u vara env DISPLAY=:1 WINEARCH=win32 \
WINEPREFIX=/opt/vara/wineprefix-fm wineboot -i

Install dependencies:

sudo -u vara env -i HOME=/home/vara DISPLAY=:1 \
WINEARCH=win32 WINEPREFIX=/opt/vara/wineprefix-fm \
winetricks --unattended winxp dotnet35sp1 vb6run

Run installer:

sudo -u vara DISPLAY=:1 WINEPREFIX=/opt/vara/wineprefix-fm \
wine "VARA FM setup.exe"

Repeat for VARA HF using a separate prefix.

⸻

7. VARA Launch Scripts

Create /opt/vara/bin/start-varafm.sh:

#!/bin/bash
export HOME=/home/vara
export DISPLAY=:1
export WINEPREFIX=/opt/vara/wineprefix-fm
exec wine "/opt/vara/wineprefix-fm/drive_c/VARA FM/VARAFM.exe"

Create /opt/vara/bin/start-varahf.sh:

#!/bin/bash
export HOME=/home/vara
export DISPLAY=:1
export WINEPREFIX=/opt/vara/wineprefix-hf
exec wine "/opt/vara/wineprefix-hf/drive_c/VARA/VARA.exe"


⸻

8. IC-705 CAT Control

Install:

sudo apt install libhamlib-utils

Create /opt/vara/bin/start-rigctld-ic705.sh:

#!/bin/bash
exec rigctld -m 3085 -r /dev/ic-705a -t 4532


⸻

9. Audio Configuration

aplay -l
arecord -l
cat /proc/asound/cards

Use the IC-705 USB audio device inside VARA.

⸻

10. Install varanny

git clone https://github.com/islandmagic/varanny.git /opt/varanny
cd /opt/varanny
go build -o /opt/vara/bin/varanny


⸻

11. varanny Service

sudo nano /etc/systemd/system/varanny.service

[Unit]
After=xvfb.service

[Service]
User=vara
Environment=DISPLAY=:1
ExecStart=/opt/vara/bin/varanny -config /opt/vara/config/varanny.json
Restart=always

[Install]
WantedBy=multi-user.target

sudo systemctl enable varanny
sudo systemctl start varanny


⸻

12. Wi-Fi Access Point

hostapd

sudo nano /etc/hostapd/hostapd.conf

interface=wlp2s0
driver=nl80211
ssid=VARA-Node
hw_mode=g
channel=6
wpa=2
wpa_passphrase=ChangeThisNow123


⸻

dnsmasq

sudo nano /etc/dnsmasq.conf

interface=wlp2s0
bind-interfaces
dhcp-range=192.168.50.100,192.168.50.150,12h


⸻

Static IP

sudo nano /etc/network/interfaces

auto wlp2s0
iface wlp2s0 inet static
  address 192.168.50.1
  netmask 255.255.255.0


⸻

Enable Services

sudo systemctl enable hostapd
sudo systemctl enable dnsmasq
sudo systemctl restart hostapd
sudo systemctl restart dnsmasq


⸻

13. SSH Hardening

sudo nano /etc/ssh/sshd_config

PasswordAuthentication no
PermitRootLogin no


⸻

14. Usage

Connect via:
	•	Wi-Fi → VARA-Node → 192.168.50.1
	•	Ethernet → DHCP

Control:

nc <ip> 8273

Commands:

list
start IC705FM
start IC705HF
stop


⸻

15. Validation

systemctl status varanny
systemctl status hostapd
systemctl status dnsmasq


⸻

16. Troubleshooting

journalctl -u varanny -f
journalctl -u dnsmasq -f
journalctl -u hostapd -f


⸻

Summary

This appliance provides:
	•	Headless VARA modem (FM + HF)
	•	IC-705 integration
	•	Remote control via varanny
	•	Built-in Wi-Fi access point
	•	Offline operation

