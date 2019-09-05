# Obtain and Install Raspbian Operating System
## Download the latest Raspbian Lite image and flash SD card with image
Download the latest Raspbian Lite image from [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/). 

Extract the image file from it's .zip folder.
## Flash an SD card with Raspbian image
Use your favorite program to flash the Raspbian image to an SD card (at least 8 GB in size). On Windows, I use "Win32DiskImager".
# Configure the Raspbian Operating System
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
* P3 (VNC) --> Disable

**Note**: The VNC server may be impossible to disable in the "Lite" version of Raspbian, because there is no GUI to begin with - it is a non-issue.
* P4 (SPI) --> Disable
* P5 (I2C) --> Disable
* P6 (Serial) --> Enable
* P7 (1-Wire) --> Disable
* P8 (Remote GPIO) --> Disable
### Run Update
Select menu item 8 (Update) and allow the Raspbian OS to update itself.

Select Finish. Enter the command 'sudo reboot' to reboot the Pi.
## Disable Bluetooth and Wifi
To disable Bluetooth and Wifi, enter the command 'sudo nano /boot/config.txt' and add the following 2 lines:
> dtoverlay=pi3-disable-wifi

> dtoverlay=pi3-disable-bt

Save the modified config.txt file. After the next reboot, the Bluetooth and Wifi adapters will be disabled.
# Setup CrunchCam Module Software
## Install git
Install git by typing the command 'sudo apt-get install git'
## Clone the CrunchCam repository
Navigate to the home directory by typing the command 'cd /home/pi'. Clone the CrunchCam repository with the command 'git clone https://github.com/crunchtec/CrunchCam'.
## Install pip3
Install pip3 (to install Python packages) by typing the command 'sudo apt-get install python3-pip'.
## Install all CrunchCam dependencies
Use the command 'pip3 install [package name]' to install all of the following packages:
* PiCamera
* scipy
* matplotlib

(**Note:** these packages can be installed with the single command: 'pip3 install PiCamera scipy matplotlib')

Use the command 'sudo apt-get install [package name]' to install all of the following packages:
* python3-dev
* libatlas-base-dev

(**Note:** these packages can be installed with the single command: 'sudo apt-get install python-dev libatlas-base-dev')
### Installing OpenCV for Python3
Installing OpenCV on Raspbian is more involved because, as of this writing (September 4th, 2019), there are no pre-compiled wheels for python 3.7 on Linux OSes with ARM architecture. Enter the following commands to build OpenCV on the Raspberry Pi:
1. cd ~/
2. sudo apt-get install build-essential cmake pkg-config
3. sudo apt-get install libjpeg-dev libtiff-dev libjasper-dev libpng12-dev
4. sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
5. sudo apt-get install libxvidcore-dev libx264-dev
6. sudo apt-get install libgtk2.0-dev libgtk-3-dev
7. sudo apt-get install libatlas-base-dev gfortran
8. wget -O opencv.zip https://github.com/opencv/opencv/archive/[LATEST STABLE VERSION].zip
9. wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/[LATEST STABLE VERSION].zip
**Note:** Check [https://opencv.org/releases/](https://opencv.org/releases/) for the latest stable release of OpenCV.
10. unzip opencv.zip
11. unzip opencv_contrib.zip
12. cd ~/opencv-[LATEST STABLE VERSION]/
13. mkdir build
14. cd build
15. cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib-[LATEST STABLE VERSION]/modules \
    -D ENABLE_NEON=ON \
    -D ENABLE_VFPV3=ON \
    -D WITH_FFMPEG=ON \
    -D WITH_GSTREAMER=ON \
    -D BUILD_EXAMPLES=ON ..

**Note:** this step will take some time (~15 min).

16. make

**Note:** this step will take a very long time (> 2 hours).

17. sudo make install
18. sudo ldconfig
19. sudo apt-get update
20. sudo reboot (restart the system to complete the install of OpenCV)
## Replace default rc.local with CrunchCam rc.local
Navigate to the inner CrunchCam directory in the cloned repository by typing 'cd ~/CrunchCam/CrunchCam'.

Replace the default rc.local file (which tells the Pi to launch the CrunchCam.py script at startup) with the CrunchCam rc.local file by typing the command 'sudo cp rc.local /etc/rc.local'.