
Steps to install Raspbian on an SD card

1) download the latest image from here: https://www.raspberrypi.org/downloads/raspbian/
1.5 GB can be long (like 30 minutes, depending on your network bandwidth and the time of the day)

2) on Mac, install or use Etcher if already installed, and follow these steps: 
https://www.raspberrypi.org/documentation/installation/installing-images/mac.md

3) At first run on the Raspberry Pi

- Expand image size to fit the SD size
sudo raspi-config, advanced settings

- Configuration: network access configuration, keyboard, Local time...

- Install Software Packages, Chromium, Atom editor...

4) Hardening for security (if production system)
sudo passwd (update password)

