# 
# Create bootable USB with latest version of Ubuntu
**Note:** This procedure has been tested with Windows 10 64 bit. There is no obvious reason that it should not also work with Linux and MacOS as well.

Download the utility "UNetbootin". There are binaries available for Windows, Linux and MacOSX.
# Install Ubuntu
After the Ubuntu desktop loads, double-click the "Install Ubuntu [version #] LTS" icon. Follow the installer prompts until you reach the "Installation type" prompt. Select "Something else" at this prompt and click "Continue".
## Create New Partitions
First, remove all existing Windows partitions by selecting each and clicking the "-" button. You should be left with just your device ("/dev/mmcblk1") and its free space in the disk's full size. 

Next, add a partition to this free space by selecting "free space" and clicking "+". Set the size as 200 MB, the type as "Primary", the location as "Beginning of this space", the "Use as" as "FAT32 file system" and the mount point as "/boot/efi". Click "OK" to create the partition. 

Then, add the main (root) partition using the remaining free space on the device. Select "free space" and click "+" again. The size should default to the remaining space on the disk, which is what we want. Select the type as "Logical" the location as "Beginning of this space", the "Use as" as "Ext4 journaling file system" and type (or select) the mount point as "/" (i.e. the root partition). Click "OK" to create this final partition.

Lastly, under "Device for boot loader installation:", in the drop-down menu, select the disk device itself ("/dev/mmcblk1"). Then click "Install Now". When the installation has finished, remove your bootable USB from the ACEPC AK2 and allow Ubuntu to restart. 

After restarting you should be greeted by the Ubuntu login prompt. You are all done!