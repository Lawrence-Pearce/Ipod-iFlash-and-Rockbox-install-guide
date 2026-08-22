[![License: CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)

# Getting Started with iFlash: SD Card Prep, Rockbox, and iPod Recovery

This guide covers the installation of an iFlash adapter and Rockbox (as well as restoring the default Apple software). Its primary focus is on methods for wiping SD cards beforehand, which significantly improves their chances of working correctly once installed. I cover methods on Linux, Mac and Windows.

This guide was written as many trouble shooting suggestions just say "the SD card is faulty" or "format the SD card", without giving any methods.

### Contents:
<!-- mtoc-start -->

  * [1. Clean SD card.](#1-clean-sd-card)
    * [Linux:](#linux)
    * [Windows:](#windows)
    * [Mac:](#mac)
  * [2. Install iFlash mod.](#2-install-iflash-mod)
  * [3. Check disk is working](#3-check-disk-is-working)
  * [4. Restore iPod with iTunes](#4-restore-ipod-with-itunes)
    * [Linux](#linux-1)
    * [Windows + Mac](#windows--mac)
  * [5. (Optional) Install Rockbox](#5-optional-install-rockbox)
    * [Windows + Mac](#windows--mac-1)
    * [Linux](#linux-2)
* [Troubleshooting](#troubleshooting)

<!-- mtoc-end -->

## 1. Clean SD card.

One of the biggest issues when trying to iFlash mod an iPod is the SD card. You need to use a high quality card. Avoid Sandisk completely. I find that most Samsung cards work. This is one area where you do not want to cheap out. Most modern UHS-I, U1 and U3 cards should be ok. When purchasing the iFlash adapter, have a scroll through the SD Cards tab on the product page to see what is reported as working.

After buying a high quality SD card, wiping it completely and then formatting it with FAT32 should help ensure it is compatible with the iPod:

### Linux:

Plug in the SD card (don't mount it).
These commands should completely wipe it. 

**BE CAREFUL, these commands will completely wipe the disk so ensure you select the right device.** 

You'll need to change NAME for whatever the disk name is, e.g. /dev/sdb (the first command will list disks)


```bash
sudo fdisk -l
sudo wipefs -a NAME
sudo sgdisk --zap-all NAME
sudo dd if=/dev/zero of=NAME bs=1M count=10
``` 


Now we need to rebuild the MBR:

```bash
sudo parted /dev/sdb mklabel msdos
sudo parted /dev/sdb mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdb1
```

Again, change out `/dev/sdb/` for whatever you got from `sudo fdisk -l `

### Windows:

There are a few different programs to wipe the card, I will use diskpart as that is what I am most familiar with.

Open up a command prompt as administrator. 

Run diskpart:

```powershell
diskpart
```

Once in the disk shell program, list all the devices and find yours. Here I use the example of disk 1, however yours may be different. The easiest way to tell is by looking at the size of the disk. If you have multiple disks of the same size, **PROCEED WITH EXTREME CAUTION** as you could mistakenly wipe the wrong disk. Plug and unplug disks until you are sure you know which one you are after.

```powershell
list disk
select disk 1
clean
create partition primary
select partition 1
format fs=fat32 quick
active
assign
exit
```

### Mac:

Note that I do not own a mac, these commands are untested. I pulled them from [here.](https://superuser.com/questions/527657/how-do-you-format-a-2-gb-sd-card-to-fat32-preferably-with-disk-utility) 

You'll need to change NAME for whatever the disk name is, e.g. /dev/disk2 (the first command will list disks)
```bash
diskutil list 
diskutil unmountDisk NAME
sudo dd if=/dev/zero of=NAME bs=1m count=10
sudo diskutil eraseDisk FAT32 MYDISK MBRFormat NAME
```

Your SD card should now be ready to use in the iPod.

## 2. Install iFlash mod.

Follow the iFlash instructions for make and model of iPod and flash adaptor. 

After installing it, I would recommend leaving the iPod open in case you need to try a different SD card. Close up the iPod once everything is working.

## 3. Check disk is working

We can run a quick test to see if the iPod is talking to the SD card. Ensure the SD card is inserted and not in locked mode (full size SD cards will have a small switch on the side.)

Reboot the iPod and enter diagnostic mode by following [these instructions by iFlash](https://www.iflash.xyz/troubleshooting-guide/#:~:text=5g,ok) 

You should see something like this:

<img src="assets/ipod_hdd_pass.png" width="400" height="250" alt="Image of iPod passing its HDD scan test." />

If not, try the above steps again.

## 4. Restore iPod with iTunes

**Note:** you need to do this step even if you plan to install Rockbox. The Rockbox installer will look for an iPod, so you need to restore yours.

### Linux

If you've been following along on Linux, unfortunately you now need to swap to a Mac or Windows device. You can try to get iTunes working on Linux, however I never had much luck, and this part can be finicky so its best to do it with iTunes. However, if you want to try, you may find the iPod Linux project helpful, specifically [this guide](http://www.ipodlinux.org/Restore_without_iTunes.html#Restore_the_Firmware). You could also try a windows virtual machine with usb pass through. 

### Windows + Mac

Connect your iPod to the computer, boot up iTunes and then follow the onscreen prompts. You may need to try a few times to get iTunes to detect the iPod. 


After iTunes says to disconnect, your iPod may show something like this:

<img src="assets/ipod_wall_plug.png" width="300" height="200" alt="Description of image" />

Just plug the iPod in to a power source and it and will finish the restoration process.

## 5. (Optional) Install Rockbox

[Rockbox](https://www.rockbox.org/)  is a free and open source music player firmware that runs on many devices. It has customisable themes, and doesn't run into the same memory restrictions as the Apple firmware, allowing you to store more songs on the device.


### Windows + Mac

Just download [the installer](https://www.rockbox.org/download/), run it and follow the prompts! 


### Linux

Unfortunately, the Rockbox auto installer can run into some issue on Linux, so we have to take the manual route.

Download [the firmware](https://www.rockbox.org/download/byhand.cgi) for you device and move it to your working directory.

Before unzipping the firmware, we need to run the iPod patcher. Mount your iPod, then run the following:

```bash
wget https://download.rockbox.org/bootloader/ipod/ipodpatcher/linux64amd64/ipodpatcher
chmod +x ipodpatcher
sudo ./ipodpatcher
```

The patcher should detect the iPod. If it doesn't, make sure you fully restored it, and that it is mounted. If it doesn't go into disk mode, put it in disk mode manually and then run the iPod patcher again.

Once detected follow the prompts.

If it runs successfully, we can now put the firmware onto the iPod.

Unzip and copy the .rockbox folder across to the iPod (again, you'll need to modify the commands with your actual filenames). Note that as this is a .folder, it will be hidden by default.

```bash
sudo mount NAME /mnt/ipod
unzip FIRMWARE-NAME.zip -d /mnt/ipod/
sudo umount /mnt/ipod
```

Unplug and reboot the iPod, and it should all install!

If it works after reboot, but then when you boot it again it runs Apple firmware, just plug it back in and run the iPod patcher again, something has gone wrong.

You're now all set!

To add themes, just download them and copy them into the .rockbox folder on the iPod.
# Troubleshooting

[This guide](https://www.iflash.xyz/troubleshooting-guide/) by iFlash has some great troubleshooting. I would start with the iPod diagnostics and run the HDD scan.

If you put Rockbox on the iPod, be aware that plugging it into charge while the iPod is in locked mode may result in it booting into Apple firmware. Just unlock and reboot the iPod.

If everything worked while the iPod was open, but doesn't once the iPod is shut, there is a connection issue, a short, or too much pressure being applied. Open the iPod and test if it works now. Cover connectors with electrical (preferred) or masking tape. Remove excess padding, add only enough so that the components do not rattle.


These are just some of the problems I ran into. If you have some more to add, feel free to open up a pull request. 
