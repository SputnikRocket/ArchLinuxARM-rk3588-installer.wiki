# Install Instructions:
Foreword: this list of instructions assume you have at least *some* experience with Linux, SBCs, and running commands. If you do not have experience in those, I advise you to leave, learn, and come back later.

## Prerequisites:
### Reccomended Hardware 
* 1 SD card of any size, for storing the bootloader.
* 1 SD card of at least 8GB, for the Linux OS to run the installer.
* 1 EMMC, NVME SSD, or USB storage device, for the main Arch installation.
* 1 rk3588 SBC, Of Course!

after you have accuired those items, here is what you need to do first.

## Pre-install
1. Flash the edk2 UEFI firmware for your board from [here](https://github.com/edk2-porting/edk2-rk3588/actions) to a small SD card.
2. Flash an OS for your board to another SD card. I reccomend @Joshua-Riek's ubuntu port, found [here](https://github.com/Joshua-Riek/ubuntu-rockchip/releases/latest).

## Preparing for running the installer:
1. Boot your board with the SD card holding the Ubuntu OS, set it up, and install this software:
   - bsdtar
   - arch-chroot
   - gptfdisk
   - aria2

These can be installed on Ubuntu with:
```bash
$ sudo apt-get install libarchive-tools arch-install-scripts gdisk aria2
```

2. Now clone this repo with:
```bash
$ git clone https://github.com/SputnikRocket/ArchLinuxARM-rk3588-installer.git
$ cd ArchLinuxARM-rk3588-installer
```

3. Now, this script defaults to installing for the Orange Pi 5 Plus Board. to change that, modify the line in `configs/userconfigs.sh` that contains:
```bash
DEVICETREE="$DTB_OPI5PLUS"
```
to the value for your board. available options are contained in [Devicetree Table](https://github.com/SputnikRocket/ArchLinuxARM-rk3588-installer/wiki/Devicetree-Table)

## Running the installer:
1. Insert the NVME, EMMC, or USB drive you want to install Arch Linux to.
2. Run ` sudo fdisk -l` to find which device you are going to install to. eg. /dev/sd*x*
3. Run The Installer
```bash
$ sudo su  # switch to root user
# chmod +x ./run.sh  # make installer script executable
# ./run.sh <install device>  # <install device> being the disk you want to install to, found by fdisk
```

if all is successful, it will print `"success! you may now remove <install device>"`

## Post Installation
1. Power off your system
2. Remove the SD card that holds the Ubuntu insallation
3. Insert the SD card that holds the UEFI firmware.
4. Boot up your system, wait for the loading bar to finish on the bottom
5. A menu will come up, select the "Arch Linux ARM rk3588" entry if it isn't selected already and press enter.
6. Volia! you should have a login shell now.

## Login credentials:
* root user: `root`
* root password: `root`

* default user: `alarm`
* alarm password: `alarm`





