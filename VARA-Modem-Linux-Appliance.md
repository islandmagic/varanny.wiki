***

👉 For scripts to automate this see [https://github.com/islandmagic/vara-on-a-stick](https://github.com/islandmagic/vara-on-a-stick)

***

A headless, field-deployable VARA FM / VARA HF appliance on Debian Linux with Wine, varanny, rigctld, and built-in Wi-Fi Access Point.

## Overview

This project builds a self-contained Linux appliance capable of running:

- VARA FM  
- VARA HF  
- IC-705 CAT/PTT control (via rigctld)  
- varanny modem lifecycle manager  

It runs headless and provides:

- SSH access  
- Wi-Fi Access Point (AP mode)  
- Ethernet connectivity  

## Architecture

Core components:

- Debian 13
- Wine
- Xvfb (virtual display)
- varanny (orchestrator)
- rigctld (CAT/PTT)
- hostapd (Wi-Fi AP)
- dnsmasq (DHCP server)

## Network Model

- Ethernet (enp1s0): DHCP client  
- Wi-Fi (wlp2s0): Access Point, 192.168.50.1  

Both run simultaneously.

## Installation Steps

### 0. Install Debian

* Download the Debian 13 ISO and flash to USB drive
* Boot from USB on target machine
* Install Debian

Recommended choices:

* Hostname: VARA-Modem
* Root password: leave disabled
* Create normal user: ham, password: ham
* Partitioning: Guided - use entire disk
* Package selection:
* * SSH Server
* * Standard system utilities
* * Uncheck *all* the desktop environments (GNOME, KDE, Xfce, LXDE, Cinnamon, MATE, etc.)
* Reboot

* Login and enable SSH access:

```
sudo systemctl enable ssh
sudo systemctl start ssh
```

* Find ip so you can ssh into it
```
ip a
```

### 1. Install Base Packages

* SSH into computer
```
ssh ham@<IP>
```

* Install packages
```
sudo apt update
sudo apt install -y sudo vim tmux curl wget git openssh-server avahi-daemon xauth x11-utils xvfb libwine dnsmasq hostapd iw iproute2 alsa-utils golang-go libhamlib-utils
```

* Install wine
```
sudo sed -i 's/ main/ main contrib/g' /etc/apt/sources.list
sudo apt update
sudo apt install wine exe-thumbnailer winetricks
```

### 2. Create Runtime User

```
sudo adduser --disabled-password --gecos "" vara
sudo usermod -aG audio,dialout vara
```

### 3. Setup Xvfb

Create /etc/systemd/system/xvfb.service:

```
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
```

Enable:

```
sudo systemctl daemon-reload
sudo systemctl enable xvfb
sudo systemctl start xvfb
```

### 4. Install VARA (Wine)

In order to install VARA, you need a display. Since the machine is headless, you won't be able to see the windows. What you need to do is install it remotely from another computer, via X11 Window. 

For macOS, download: https://www.xquartz.org

On another computer, download the VARA FM and VARA HF installer and copy to target computer. Then follow these steps:

```
ssh -Y ham@vara-modem.local
```

Then you need to copy the authorization cookie so that vara can use X11. You have to do it every session. There is probably a better way.

```
sudo cp /home/ham/.Xauthority /home/vara/.Xauthority
sudo chown vara:vara /home/vara/.Xauthority
sudo chmod 600 /home/vara/.Xauthority
```

Then you can run various installers:

```
sudo -u vara \
DISPLAY=localhost:10.0 \
XAUTHORITY=/home/vara/.Xauthority \
WINEPREFIX=/opt/vara/wineprefix-fm \
wineboot -i
```

```
sudo -u vara \ 
env -i HOME=/home/vara 
DISPLAY=localhost:10.0 \
XAUTHORITY=/home/vara/.Xauthority \
WINEPREFIX=/opt/vara/wineprefix-fm \
winetricks --unattended winxp sound=alsa dotnet35sp1 vb6run
```

```
sudo -u vara \
env -i HOME=/home/vara 
DISPLAY=localhost:10.0 \
XAUTHORITY=/home/vara/.Xauthority \
WINEPREFIX=/opt/vara/wineprefix-fm \
wine "/opt/vara/installers/VARA FM setup (Run as Administrator).exe"
```

```
sudo -u vara \
env -i HOME=/home/vara 
DISPLAY=localhost:10.0 \
XAUTHORITY=/home/vara/.Xauthority \
WINEPREFIX=/opt/vara/wineprefix-fm \
wine "/opt/vara/installers/VARAFM.exe"
```

Repeat for VARA HF.

### 5. VARA Launch Scripts

/opt/vara/bin/start-varafm.sh:

```
#!/bin/bash
export HOME=/home/vara
export DISPLAY=:1
export WINEPREFIX=/opt/vara/wineprefix-fm
exec wine "/opt/vara/wineprefix-fm/drive_c/VARA FM/VARAFM.exe"
```

### 6. IC-705 CAT (rigctld)

/opt/vara/bin/start-rigctld-ic705.sh:

```
#!/bin/bash
exec rigctld -m 3085 -r /dev/ic-705a -t 4532
```

### 7. Install varanny

```
git clone https://github.com/islandmagic/varanny.git /opt/varanny
cd /opt/varanny
go build -o /opt/vara/bin/varanny
```

### 8. varanny Service

/etc/systemd/system/varanny.service:

```
[Unit]
After=xvfb.service

[Service]
User=vara
Environment=DISPLAY=:1
ExecStart=/opt/vara/bin/varanny -config /opt/vara/config/varanny.json
Restart=always

[Install]
WantedBy=multi-user.target
```

### 9. Wi-Fi Access Point

/etc/hostapd/hostapd.conf:

```
interface=wlp2s0
driver=nl80211
ssid=VARA-Node
hw_mode=g
channel=6
wpa=2
wpa_passphrase=ChangeThisNow123
```

/etc/dnsmasq.conf:

```
interface=wlp2s0
bind-interfaces
dhcp-range=192.168.50.100,192.168.50.150,12h
```

Assign static IP:

```
auto wlp2s0
iface wlp2s0 inet static
  address 192.168.50.1
  netmask 255.255.255.0
```

Enable:

```
sudo systemctl enable hostapd
sudo systemctl enable dnsmasq
```

### 10. Usage

Connect:

- Wi-Fi: VARA-Node → 192.168.50.1
- Ethernet: DHCP

Control:

nc <ip> 8273

Commands:

list
start IC705FM
start IC705HF
stop

## Summary

- Headless VARA appliance
- IC-705 integration
- Wi-Fi AP + Ethernet
- Remote controlled via varanny

