# Installation

## Install essential packages
```bash
$ pacstrap /mnt base linux linux-firmware base-devel less which vim python3 htop ntfs-3g openssh lvm2 dhcpcd netctl iputils iwd iw wpa_supplicant wireless_tools wifi-menu dialog man-db man-pages texinfo
```

## Configure the system
### Fstab
Generate an [fstab](https://wiki.archlinux.org/index.php/Fstab) file (use `-U` or `-L` to define by [UUID](https://wiki.archlinux.org/index.php/Persistent_block_device_naming#by-uuid) or labels, respectively):
```bash
$ genfstab -U /mnt >> /mnt/etc/fstab
```

### Chroot
[Change root](https://wiki.archlinux.org/index.php/Chroot) into the new system:
```bash
$ arch-chroot /mnt
```

### Time zone
Set the appropriate [time zone](https://wiki.archlinux.org/index.php/System_time#Time_zone):
```bash
$ ln -sf /usr/share/zoneinfo/Europe/Bratislava /etc/localtime
```
Run hwclock to generate `/etc/adjtime`:
```bash
$ hwclock --systohc
```

### Localization
Edit `/etc/locale.gen` and uncomment en_US.UTF-8 UTF-8` and `sk_SK.UTF-8 UTF-8` (and other needed) locales. Generate the locales by running:
```bash
$ locale-gen
```

Create the locale.conf file, and [set the LANG variable](https://wiki.archlinux.org/index.php/Locale#Setting_the_system_locale) accordingly:
```bash
$ echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

### Network configuration
Create the [hostname](https://wiki.archlinux.org/index.php/Network_configuration#Set_the_hostname) file:
```bash
$ echo 'MYHOSTNAME' > /etc/hostname
```

Add matching entries to hosts:
```bash
vim /etc/hosts

127.0.0.1	localhost
::1		localhost
127.0.1.1	myhostname.localdomain	myhostname
```

If the system has a permanent IP address, it should be used instead of 127.0.1.1.

### Initrams
Due to [LVM](https://wiki.archlinux.org/index.php/Install_Arch_Linux_on_LVM#Adding_mkinitcpio_hooks) modify mkinitcpio.conf and recreate the initramfs image.

In case your root filesystem is on LVM, you will need to enable the appropriate [mkinitcpio](https://wiki.archlinux.org/index.php/Mkinitcpio) hooks, otherwise your system might not boot. Enable `udev` and `lvm2` for the default busybox-based initramfs. `udev` is there by default. Edit the file and insert `lvm2` between `block` and `filesystems` like so:
```
/etc/mkinitcpio.conf
HOOKS=(base udev ... block lvm2 filesystems)
```

Recreate the initramfs image:
```bash
$ mkinitcpio -P
```

### Root password
Set the root [password](https://wiki.archlinux.org/index.php/Users_and_groups#User_database):
```bash
$ passwd
```

### Boot loader
TODO

### Reboot
Exit the chroot environment by typing `exit` or pressing `Ctrl+d`.

Optionally manually unmount all the partitions with `umount -R /mnt`: this allows noticing any "busy" partitions, and finding the cause with `fuser`.

Finally, restart the machine by typing `reboot`: any partitions still mounted will be automatically unmounted by systemd. Remember to remove the installation medium and then login into the new system with the root account.

Continue to [Post-Installation](../Arch-Linux-Setup%3A-Post-Installation)