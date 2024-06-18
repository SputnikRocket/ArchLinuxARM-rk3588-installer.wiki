# General stuff

## Installing hardware accelerated chromium (X11)
* install 7Ji's repo to your system, as outlined [here](https://github.com/7Ji/archrepo).
* install required packages with:
```bash
# pacman -Sy
# pacman -S chromium-mpp libv4l-rkmpp-git
```
* enable libv4l wrapper with:
```bash
# systemctl enable --now libv4l-rkmpp-setup.service
```
* open up chromium and check `chrome://gpu` for hardware decode
* done

## Enabling UEFI Secure Boot (only supported from v0.5.0 and later of [ArchLinuxARM-rk3588-installer](https://github.com/SputnikRocket/ArchLinuxARM-rk3588-installer))
1. install needed packages:
```bash
# pacman -Sy
# pacman -S sbctl shim
```
The mkinitcpio post hook will probably gave an error related to `/usr/share/secureboot/keys/db/db.pem` not being found, you can safely ignore that.
&nbsp;

&nbsp;

2. move grub to correct location and install shim to esp
```bash
# mv /boot/EFI/BOOT/BOOTAA64.EFI /boot/EFI/BOOT/grubaa64.efi
# cp /usr/share/shim/shimaa64.efi /boot/EFI/BOOT/BOOTAA64.EFI
# cp /usr/share/shim/mmaa64.efi /boot/EFI/BOOT/
```
&nbsp;

3. check secure boot status with `sbctl`
```bash
# sbctl status
```
it should output something like:
```
Installed:      ✓ sbctl is installed
Setup Mode:     ✗ Enabled
Secure Boot:    ✗ Disabled
Vendor Keys:    none
```
&nbsp;

4. create secure boot keys with `sbctl`
```bash
# sbctl create-keys
```
it will output something like:
```
Created Owner UUID 00000000-0000-0000-0000-000000000000
Creating secure boot keys...✓
Secure boot keys created!
```
&nbsp;

5. sign all needed efi binaries and kernels with `sbctl`
```bash
# sbctl sign /boot/EFI/BOOT/BOOTAA64.EFI 
# sbctl sign /boot/EFI/BOOT/grubaa64.efi 
# sbctl sign /boot/EFI/BOOT/mmaa64.efi 
# sbctl sign /boot/grub/arm64-efi/core.efi
# sbctl sign /boot/vmlinuz*
```
&nbsp;

6. enroll secure boot keys with `sbctl`
- with Microsoft's keys
```bash
# sbctl enroll-keys --microsoft
```
- or without
```bash
# sbctl enroll-keys --yes-this-might-brick-my-machine
```
it will output something like:
```
Enrolling keys to EFI variables...✓
Enrolled keys to the EFI variables!
```
&nbsp;

7. cross your fingers and reboot!
&nbsp;

&nbsp;

8. if it reboots successfully, check secure boot status again with `sbctl`
```bash
# sbctl status
```
it will output something like:
```
Installed:      ✓ sbctl is installed
Owner GUID:     00000000-0000-0000-0000-000000000000
Setup Mode:     ✓ Disabled
Secure Boot:    ✓ Enabled
Vendor Keys:    none
```
&nbsp;

**And you are done with enabling secure boot!**

Note: you may need to sign the kernel with `sbctl` if you install more kernels or upgrade the current (not confirmed, but a safe measure)
