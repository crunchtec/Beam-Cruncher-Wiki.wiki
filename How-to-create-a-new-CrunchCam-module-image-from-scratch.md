# Obtain and Install Raspbian Operating System
## Download the latest Raspbian Lite image and flash SD card with image
Download the latest Raspbian Lite image from [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/). 

Extract the image file from it's .zip folder.
## Flash an SD card with Raspbian image
Use your favorite program to flash the Raspbian image to an SD card (at least 8 GB in size). On Windows, I use "Win32DiskImager".
# Configure the Raspberry Pi Zero
After the Raspbian image has been successfully flashed to the SD card, create an empty text file named "ssh.txt" and place it on the SD card. Then, eject the SD card and insert it into the Raspberry Pi Zero. 

Connect the Raspberry Pi Zero to your local network with a USB Ethernet adapter. Power on the Raspberry Pi Zero.

In your router's configuration page, determine the IP address of your Pi. With this address, ssh into the Pi by typing "ssh pi@[Pi Zero IP Address]" into a terminal (this command should work unmodified on most operating systems).
## Configure Raspberry Pi Zero with raspi-config
