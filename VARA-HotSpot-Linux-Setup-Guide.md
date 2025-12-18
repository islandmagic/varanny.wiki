# Watch the video https://radiomail.app/s9/portable-vara-hf-hotspot/

## Hardware

[Beelink T4 Pro Mini PC](https://www.amazon.com/Beelink-Windows-Celeron-Computer-Supports/dp/B09373HTN7)

[digirig](https://digirig.net)

[HDMI dummy plug](https://www.amazon.com/dp/B07YKGGQTJ)

## Software

[VARA](https://rosmodem.wordpress.com)

[varanny](https://github.com/islandmagic/varanny/)

[RadioMail](https://apps.apple.com/app/id1613839993)

## Installation

1. Install wine and VARA. Follow this step-by-step [recipe](https://oe7drt.com/posts/2021/18-winlink-and-vara-on-linux/) or run this [script](https://github.com/WheezyE/Winelink) or follow this [guide](https://groups.io/g/VARA-MODEM/files/Wine/Setup%20VARA%20and%20RMS%20Express%20for%20Wine%20on%20Linux.pdf) 
1. Install rigctld from [hamlib](https://hamlib.github.io)
1. Install [varanny](https://github.com/islandmagic/varanny/releases)
1. Setup `udev` [rules](https://inegm.medium.com/persistent-names-for-usb-serial-devices-in-linux-dev-ttyusbx-dev-custom-name-fd49b5db9af1) so that USB devices can be mapped by name
1. Use and edit [configuration for linux](https://github.com/islandmagic/varanny/blob/master/sample-configs/varanny.linux.json)
1. Setup varanny to auto start
1. Setup a WiFi hotspot

## Troubleshooting
If rigctld can't access usb port, add the current user to the `dialout` group:
```
$ sudo usermod -a -G dialout $USER
```
To verify if current user is in the group:
```
$ getent group dialout
```

## udev Rules for IC-705
```
$ sudo cat /etc/udev/rules.d/99-ic-705.rules 
KERNEL=="ttyACM[0-9]*", SUBSYSTEM=="tty", ATTRS{product}=="IC-705", ENV{PROD}="IC-705"
ENV{PROD}=="IC-705", SUBSYSTEMS=="usb", ATTRS{bInterfaceNumber}=="00", SYMLINK+="ic-705a"
ENV{PROD}=="IC-705", SUBSYSTEMS=="usb", ATTRS{bInterfaceNumber}=="02", SYMLINK+="ic-705b"
```