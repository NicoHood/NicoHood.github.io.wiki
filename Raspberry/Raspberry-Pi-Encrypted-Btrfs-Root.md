# Install ArchLinux for ARM with encrypted btrfs root

## 1. Setup
Install a normal ArchLinux on another SD card. This makes it simpler to use
chroot for the new installation and does not require any qemu on x64.

The actual target system will be installed with the Raspi on another SD card via
an USB adapter. You can also transfer an existing (not running) installation.

Installation instructions for a clean normal installation can be found here:
https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-3

## 2. Preparation
Boot your existing ArchLinux installation on your Raspberry Pi.
Now install a fresh system with ArchLinux for ARM. You can also transfer an old
system if you do not want to do a fresh install. Make sure that kodi is not
running while you are installing the system as it causes mount problems.

```bash
# Update existing installation, make sure to run the newest kernel and reboot
sudo pacman -Syyu
sudo pacman -S btrfs-progs dosfstools
sudo reboot

# Find usb stick/sd card (assuming /dev/sda for this tutorial)
lsblk

# Start fdisk to partition the SD card:
# Type o. This will clear out any partitions on the drive.
# Type p to list partitions. There should be no partitions left.
# Type n, then p for primary, 1 for the first partition on the drive, press
# ENTER to accept the default first sector, then type +100M for the last sector.
# Type t, then c to set the first partition to type W95 FAT32 (LBA).
# Type n, then p for primary, 2 for the second partition on the drive, and then
# press ENTER twice to accept the default first and last sector.
# Write the partition table and exit by typing w.
sudo fdisk /dev/sda

# Create luks encrypted root partition. Use -i 3000 for higher security.
sudo cryptsetup luksFormat -c aes-xts-plain64 -s 512 -h sha512 --use-random -i 30000 /dev/sda2
sudo cryptsetup luksOpen /dev/sda2 cryptroot

# Mount btrfs and create subvolumes
sudo mkfs.btrfs /dev/mapper/cryptroot
sudo mount /dev/mapper/cryptroot /mnt
sudo btrfs subvolume create /mnt/@
sudo btrfs subvolume create /mnt/@home
sudo btrfs subvolume create /mnt/@snapshots
sudo umount /mnt

# Remount with proper subvolumes
sudo mount -o subvol=@ /dev/mapper/cryptroot /mnt
sudo mkdir /mnt/home
sudo mkdir /mnt/.snapshots
sudo mount -o subvol=@home /dev/mapper/cryptroot /mnt/home
sudo mount -o subvol=@snapshots /dev/mapper/cryptroot /mnt/.snapshots

# Create some other subvolumes which should get excluded from snapper backups
sudo mkdir -p /mnt/var/cache/pacman
sudo btrfs subvolume create /mnt/var/cache/pacman/pkg
sudo btrfs subvolume create /mnt/var/abs
sudo btrfs subvolume create /mnt/var/tmp
sudo btrfs subvolume create /mnt/var/log
sudo btrfs subvolume create /mnt/srv

# Create and mount the FAT filesystem
sudo mkfs.vfat /dev/sda1
sudo mkdir /mnt/boot
sudo mount /dev/sda1 /mnt/boot
sudo chmod 755 /mnt/boot/
```

## Installation
To install the new system you have 3 choices:
* Manually install the system via pacstrap
* Use the preconfigured Image
* Transfer an existing installation

```bash
# Install packages from source (same packages as in the preconfigured image)
sudo pacman -S arch-install-scripts
sudo pacstrap /mnt base crda dialog haveged linux-raspberrypi net-tools \
openssh raspberrypi-firmware wireless_tools wpa_supplicant
sync

# Download and extract the root filesystem image from archlinuxarm.org
cd /tmp
wget http://archlinuxarm.org/os/ArchLinuxARM-rpi-2-latest.tar.gz
sudo bsdtar -xpf ArchLinuxARM-rpi-2-latest.tar.gz -C /mnt
sync

# As an alternative transfer an existing system mounted at /source
sudo pacman -S rsync
sudo rsync -axAXH --info=progress2 --numeric-ids /source/ /mnt
sync
```

## Configuration
The configuration assumes that you've mounted the sd card root subvolume /@ to
/mnt and its boot partition to /mnt/boot as described before.

```bash
# Safe new fstab entries, no need to edit crypttab
sudo pacman -S arch-install-scripts
genfstab -U /mnt | sudo tee /mnt/etc/fstab

# Chroot into the new system. Attention! You are now root!
sudo arch-chroot /mnt /bin/bash
pacman -Syyu
pacman -S mkinitcpio btrfs-progs sudo bash-completion

# Add mkinitcpio configs and generate initramfs
sed -i 's/^HOOKS=".*block/\0 keymap encrypt/g' /etc/mkinitcpio.conf
sed -i "s#^BINARIES=\"#\0/usr/bin/btrfs#g" /etc/mkinitcpio.conf
mkinitcpio -k $(uname -r) -g /boot/initrd -c /etc/mkinitcpio.conf

# Configure boot parameters to load the encrypted root
echo "initramfs initrd followkernel" >> /boot/config.txt
sed -i "s#root=[^ ]*#cryptdevice=UUID=$(blkid /dev/sda2 -o value -s UUID):cryptroot root=/dev/mapper/cryptroot rootflags=subvol=/@#g" /boot/cmdline.txt

# Enable sudo for group wheel and disable root login
sed -i '/%wheel.ALL=(ALL) ALL/s/^# //g' /etc/sudoers
passwd -l root

# Create alarm user if it does not exist and set its password
useradd -m -G wheel,users -s /bin/bash alarm
usermod -a -G users alarm
passwd alarm

# Enable dhcpcd by default
systemctl enable dhcpcd.service

# TODO hostname, keyboard layout, timezone, locale
```

## Applications
You might want to configure or install some basic software before you leave the
chroot environment. This contains ssh access, AUR packages, backups and
config.txt settings.

Be very careful as you are working as root user. All those changes can be made
on an existing installation too.

### SSH
```bash
# Enable basic ssh access for the wheel group
echo "AllowGroups wheel" >> /etc/ssh/sshd_config
systemctl enable sshd.socket
```

### AUR
Get your system ready for compiling packages from AUR. Install what you wish.
```bash
pacman -S base-devel git
```

### Snapper
Snapper is used to create snapshots of the local filesystem. You might also want
to use the boot timer/service from the arch wiki and `snap-pac` on AUR.
```bash
# Setup configurations
pacman -S snapper
umount /.snapshots
rm -r /.snapshots
snapper --no-dbus -c root create-config /
snapper --no-dbus -c home create-config /home
mount -a
chmod 750 /.snapshots
chown :wheel /.snapshots
chown :users /home/.snapshots

# Start snapper timers
systemctl enable snapper-timeline.timer
systemctl enable snapper-cleanup.timer
systemctl start snapper-timeline.timer
systemctl start snapper-cleanup.timer

# Add boot snapshots. See archlinux wiki for details
nano /etc/systemd/system/snapper-boot.timer
nano /etc/systemd/system/snapper-boot.service
systemctl enable snapper-boot.timer

# Install snap-pac (not as root!)
su - alarm
git clone https://aur.archlinux.org/snap-pac.git snap-pac
cd snap-pac
gpg --keyserver hkp://pgp.mit.edu --recv-keys 0xE4B5E45AA3B8C5C3
makepkg -sr
exit
pacman -U /home/alarm/snap-pac/snap-pac-*-any.pkg.tar.xz
```

### Config.txt
You might want to change some other Raspberry Pi related settings in config.txt:
https://www.raspberrypi.org/documentation/configuration/config-txt.md

## Finish
```bash
# Exit and unmount. Now try the new installation.
# On kernel updates the system will now automatically regenerate the initramfs!
exit
sudo umount -R /mnt
sudo shutdown -h now
```
