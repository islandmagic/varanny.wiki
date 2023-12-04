## Hardware

[Beelink T4 Pro Mini PC](https://www.amazon.com/Beelink-Windows-Celeron-Computer-Supports/dp/B09373HTN7)

[digirig](https://digirig.net)

[HDMI dummy plug](https://www.amazon.com/dp/B07YKGGQTJ)

## Software

[VARA](https://rosmodem.wordpress.com)

[varanny](https://github.com/islandmagic/varanny/)

[RadioMail](https://apps.apple.com/app/id1613839993)

## Installation

1. Create a user account and setup for [autologin](https://help.roonlabs.com/portal/en/kb/articles/configuring-windows-to-log-in-automatically-for-headless-servers)
1. Install [wine and VARA](https://oe7drt.com/posts/2021/18-winlink-and-vara-on-linux/)
1. Install rigctld from [hamlib](https://hamlib.github.io)
1. Install [varanny](https://github.com/islandmagic/varanny/releases)
1. Use and edit [configuration for linux](https://github.com/islandmagic/varanny/blob/master/sample-configs/varanny.linux.json)

## Troubleshooting
If rigctld can't access usb port, add the current user to the `dialout` group:
```
$ sudo usermod -a -G dialout $USER
```
To verify if current user is in the group:
```
$ getent group dialout
```