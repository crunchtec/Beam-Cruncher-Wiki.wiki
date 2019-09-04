# Obtain and Install Raspbian Operating System
## Download the latest Raspbian Lite image and flash SD card with image
Download the latest Raspbian Lite image from [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/). 

Extract the image file from it's .zip folder.
## Flash an SD card with Raspbian image
Use your favorite program to flash the Raspbian image to an SD card (at least 8 GB in size). On Windows, I use "Win32DiskImager".
# Configure the Raspberry Pi Zero
After the Raspbian image has been successfully flashed to the SD card, create an empty text file named "ssh.txt" and place it on the SD card. Then, eject the SD card and insert it into the Raspberry Pi Zero. 

Connect the Raspberry Pi Zero to your local network with a USB Ethernet adapter. Power on the Raspberry Pi Zero.

In your router's configuration page, determine the IP address of your Pi. With this address, ssh into the Pi by typing "ssh pi@[Pi Zero IP Address]" into a terminal (this command should work unmodified on most operating systems). The default password is 'raspberry'.
## Configure Raspberry Pi Zero with raspi-config
After ssh-ing into the Pi, type the command 'sudo raspi-config'.
### Change Password
Select menu item 1 (Change User Password) to change the password. Set it to 'Crunch!'.
### Set Hostname
Select menu item 2 (Network Options), then select the N1 (Hostname) submenu item. Set the hostname as 'crunchcam'.
### Select Boot Option
Select menu item 3 (Boot Options), then select B1 (Desktop/CLI), finally, select option B2 (Console Autologin).
### Interfacing Options
Select menu item 5 (Interfacing Options), then set the Interfacing options as follows:
* P1 (Camera) --> Enable
* P2 (SSH) --> Enable
* P3 (VNC) --> Disable - **Note**: this may be impossible to disable in the "Lite" version of Raspbian, because there is no GUI to begin with - it is a non-issue.
* P4 (SPI) --> Disable
* P5 (I2C) --> Disable
* P6 (Serial) --> Enable
* P7 (1-Wire) --> Disable
* P8 (Remote GPIO) --> Disable
### Run Update
Select menu item 8 (Update) and allow the Raspbian OS to update itself.

Select Finish. Enter the command 'sudo reboot' to reboot the Pi.