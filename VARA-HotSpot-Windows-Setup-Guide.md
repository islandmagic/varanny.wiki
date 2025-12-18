# Watch the video https://radiomail.app/s9/portable-vara-fm-hotspot/

## Hardware

[Beelink T4 Pro Mini PC](https://www.amazon.com/Beelink-Windows-Celeron-Computer-Supports/dp/B09373HTN7)

[digirig](https://digirig.net)

Optional: After some experimentation, seems that Windows 10 on the Beelink T4 Pro is fine auto-login without a screen attached. If you're running into problem, this may help [HDMI dummy plug](https://www.amazon.com/dp/B07YKGGQTJ) 

## Software

[VARA](https://rosmodem.wordpress.com)

[varanny](https://github.com/islandmagic/varanny/)

[RadioMail](https://apps.apple.com/app/id1613839993)

## Installation

1. Create a user account and setup for [autologin](https://www.intowindows.com/how-to-automatically-login-in-windows-10/)
1. Install VARA FM and/or VARA HF
1. For VARA HF, also install rigctld from [hamlib](https://hamlib.github.io) 
1. Install varanny and setup [configuration](https://github.com/islandmagic/varanny#configuration)
1. Setup varanny to auto launch at startup
1. Install [MyPublicWiFi](https://mypublicwifi.com/publicwifi/en/index.html). Set it up for No Internet sharing and make sure it autostart at launch. Unfortunately the built-in wifi hotspot from Windows does not restart after a reboot and also will not start without a WiFi or LAN connection.

## Troubleshooting

* The time required for MyPublicWiFi to establish a hotspot can vary. Consequently, you might need to modify the `delay=` parameter found within the `varanny.json` configuration file. This parameter determines the duration `varanny` will wait before attempting to connect to the network interface to disseminate dns-sd information. Initiating the process too early may result in `varanny` not recognizing the interface set up by MyPublicWiFi. In practical scenarios, setting a delay between 10 to 15 seconds should suffice.
