# Pre-Installation

## Download installation media and verify signature
The installation media and their [GnuPG](https://wiki.archlinux.org/index.php/GnuPG) signatures can be acquired from the [Download](https://www.archlinux.org/download/) page.

It is recommended to verify the image signature before use, especially when downloading from an HTTP mirror.
```bash
# On a system with GnuPG installed
$ gpg --keyserver-options auto-key-retrieve --verify archlinux-version-x86_64.iso.sig

# Alternatively, from an existing Arch Linux installation
$ pacman-key -v archlinux-version-x86_64.iso.sig
```

## Create USB flash installation medium
Find out the name of your USB drive with `lsblk`. Make sure that it is **not** mounted.

Run the following command, replacing <code>/dev/**sdx**</code> with your drive, e.g. `/dev/sdb`. (Do **not** append a partition number, so do **not** use something like <code>/dev/sdb**1**</code>):
```bash
$ sudo cp path/to/archlinux.iso /dev/sdx
```

**Warning**: This will irrevocably destroy all data on <code>/dev/**sdx**</code>. To restore the USB drive as an empty, usable storage device after using the Arch ISO image, the ISO 9660 filesystem signature needs to be removed by running <code>wipefs --all /dev/**sdx**</code> as root, before [repartitioning](https://wiki.archlinux.org/index.php/Partitioning) and [reformatting](https://wiki.archlinux.org/index.php/File_systems#Create_a_file_system) the USB drive.

## Boot the live environment
When the Arch menu appears, select Arch Linux install medium and press `Enter` to enter the installation environment.

To switch to a different console—for example, to view this guide with [ELinks](https://wiki.archlinux.org/index.php/ELinks) alongside the installation—use the `Alt+arrow` shortcut. To edit configuration files, nano and vim are available.

## Set the keyboard layout
The default [console keymap](https://wiki.archlinux.org/index.php/Linux_console/Keyboard_configuration) is US. Available layouts can be listed with:
```bash
$ ls /usr/share/kbd/keymaps/**/*.map.gz
```

To modify the layout, append a corresponding file name to loadkeys, omitting path and file extension. For example, to set a Slovak qwerty keyboard layout:
```bash
$ loadkeys sk-qwerty
```

## Verify the boot mode
[Archiso](https://wiki.archlinux.org/index.php/Archiso) uses [systemd-boot](https://wiki.archlinux.org/index.php/Systemd-boot) for booting in UEFI mode and [syslinux](https://wiki.archlinux.org/index.php/Systemd-boot) for booting in BIOS mode.

To verify the boot mode, list the [efivars](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface#UEFI_variables) directory:
```bash
$ ls /sys/firmware/efi/efivars
```

If the command shows the directory without error, then the system is booted in UEFI mode. If the directory does not exist, the system may be booted in BIOS (or CSM) mode. If the system did not boot in the mode you desired, refer to your motherboard's manual.

## Connect to the internet
TODO

## Update the system clock
Use `timedatectl` to ensure the system clock is accurate:
```bash
$ timedatectl set-ntp true
```
To check the service status, use `timedatectl status`.