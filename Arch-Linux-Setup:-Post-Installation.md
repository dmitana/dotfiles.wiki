# Post-Installation

## System administration

### User and groups
Add new unprivileged user and set his password.
```bash
$ useradd -m -G wheel -s /bin/bash <USERNAME>
$ passwd <MYUSERNAME>
```

### Privilege elevation
Add the new user to sudoers.
```bash
$ EDITOR=vim visudo
```
Uncomment the line.
```
# %wheel      ALL=(ALL) ALL
```

Now you can logout and login as a newly created user.

## Connect to the internet
Use the previously installed [NetworkManager](https://wiki.archlinux.org/index.php/NetworkManager) to connect to the internet. You should start and enable `NetworkManager.service`.
```bash
$ sudo systemctl enable --now NetworkManager
```

**Note**: You must ensure that no other service that wants to configure the network is running; in fact, multiple networking services will conflict. You can find a list of the currently running services with `systemctl --type=service` and then stop them.

After that, list nearby wifi networks and connect to a wifi network.
```bash
$ nmcli device wifi list
$ nmcli device wifi connect <SSID> --ask
```

## Logs management
Clean systemd logs in `/var/log/journal` manually.
```bash
$ sudo journalctl --vacuum-size=50M
```

Set such limit permanenntly in `/etc/systemd/journald.conf`.
```bash
/etc/systemd/journald.conf

SystemMaxUse=50M
```

## Package management
### Install an AUR helper
I am using `yay` as an AUR helper.

First install its dependencies (some are already installed).
```bash
$ sudo pacman -S go
```

Then install `yay`.
```bash
$ git clone https://aur.archlinux.org/yay.git
$ cd yay
$ makepkg -sri
```

### Cleaning the package cache
Install `pacman-contrib` for the `paccache` script.
```bash
$ yay -S pacman-contrib
```

The `paccache` script deletes all cached versions of installed and uninstalled packages, except for the most recent 3, by default.
```bash
$ paccache -r

# To retain only one past version
$ paccache -rk1
```

Enable and start `paccache.timer` to discard unused packages weekly.
```bash
$ sudo systemctl enable --now paccache.timer
```

Add the `-u/--uninstalled` switch to limit the action of paccache to uninstalled packages. For example to remove all cached versions of uninstalled packages, use the following:
```bash
$ paccache -ruk0
```

To remove also AUR cache use:
```bash
$ yay -Sc
```

**Tip**: To remove unused packages use `yay -S --clean` or `sudo pacman -Rns $(pacman -Qtdq)`.

### Install preferred packages
#### Terminal
```bash
yay -S kitty
```

#### Python
`Python` itself should be installed in previous steps, but `pip` is missing, so install it.
```bash
$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
$ python get-pip.py
$ rm pip.py
```

#### Docker
```bash
$ yay -S docker docker-compose
$ sudo systemctl enable --now docker
```

Optionally add yourself to `docker` group to use `docker` as a non-root user. Logout and login to take effect.
```bash
$ sudo usermod -aG docker $USER
```

Optionally move docker's files to `/home` (or somewhere else), because docker images can grow in a size very quickly.
```bash
$ sudo systemctl stop docker
$ sudo mv /var/lib/docker ~/var-lib-docker
$ sudo ln -s ~/var-lib-docker /var/lib/docker
$ sudo systemctl start docker
```

Verify that Docker Engine is installed correctly by running the `hello-world` image. After that remove that worthless container and image.
```bash
$ docker run hello-world
$ docker rm ...
$ docker rmi hello-world:latest
```

#### Audio drivers
```bash
$ yay -S alsa-utils pulseaudio-alsa pulseaudio-bluetooth pulseaudio pavucontrol
```

#### Keyring
Use gnome-keyring as a [wrapper around
ssh-agent](https://wiki.archlinux.org/title/GNOME/Keyring#SSH_keys). 
```bash
$ yay -S gnome-keyring gcr-4
$ systemctl --user enable --now gcr-ssh-agent.socket  # Don't use sude with --user flag
```
After installation and systemd unit enabling and starting log out and log in
(or reboot) and `SSH_AUTH_SOCK` should be set to `$XDG_RUNTIME_DIR/gcr/ssh` via
`.zshenv`.

#### Browser
```bash
$ yay -S google-chrome ttf-liberation firefox
```

## Graphical user interface
### Display server
Install [X](https://wiki.archlinux.org/index.php/Xorg) display server.
```bash
$ yay -S xorg-server xorg-xinit xorg-xrandr xorg-xprop xorg-xbacklight
```

### Display drivers
#### Intel drivers
1. Install [intel drivers](https://wiki.archlinux.org/index.php/intel_graphics).
```bash
$ yay -S xf86-video-intel vulkan-intel vulkan-icd-loader mesa
```

2. Add intel kernel graphics driver `i915` to initramfs.
```bash
$ sudoedit /etc/mkinitcpio.conf

MODULES=(i915 ...)
```

3. Regenerate the initramfs for the change to take effect.
```bash
$ sudo mkinitcpio -P
```

4. Install the [VA-API](https://wiki.archlinux.org/title/Hardware_video_acceleration) driver for hardware video decode/encode on the iGPU (H.264, VP9, AV1) and check it.
```bash
$ yay -S intel-media-driver libva-utils
$ vainfo   # Driver version: Intel iHD driver ...
```

#### NVIDIA drivers
Install [NVIDIA drivers](https://wiki.archlinux.org/index.php/NVIDIA).
```bash
$ yay -S nvidia 
```

### Window manager
Install [AwesomeWM](https://wiki.archlinux.org/index.php/Awesome)/
```bash
$ yay -S awesome-git --removemake
```

Install my `AwesomeWM's` dependencies and other utilities.
```bash
$ yay -S picom-git udiskie network-manager-applet xfce4-clipman-plugin autorandr arc-icon-theme acpi xterm
```

**Note**: the authoritative list of the AwesomeWM config's runtime dependencies is in the
[dotfiles-awesome README](https://github.com/dmitana/dotfiles-awesome#dependencies) (private repo).

### Splash screen and silent boot
1. Install [plymouth](https://wiki.archlinux.org/index.php/plymouth#The_kernel_command_line) a flicker-free graphical boot process. It relies on [kernel mode setting](https://wiki.archlinux.org/index.php/Kernel_mode_setting) (KMS) to set the native resolution of the display as early as possible, then provides an eye-candy splash screen leading all the way up to the login manager.
```bash
$ yay -S plymouth-git
```

2. Add `plymouth` to the HOOKS array in mkinitcpio.conf. It must be added after base and udev for it to work:
```bash
$ sudoedit /etc/mkinitcpio.conf

HOOKS=(base systemd plymouth ...)
```

4. Regenerate the initramfs for the change to take effect.
```bash
$ sudo mkinitcpio -P
```

<!-- FIXME: Not in aur anymore  -->
5. Set theme, I use [Arch Linux Glow](https://store.kde.org/p/1000032/).
```bash
# Install theme
$ yay -S plymouth-theme-arch-glow

# List all installed plymouth themes
$ sudo plymouth-set-default-theme -l

# Select a theme and rebuild the initrd
$ sudo plymouth-set-default-theme -R arch-glow
```

6. `splash` [has to be appended in the kernel parameters](https://wiki.archlinux.org/index.php/plymouth#The_kernel_command_line) to make `plymouth` works. Other parameters are for [silent boot](https://wiki.archlinux.org/index.php/Silent_boot).
```bash
$ sudoedit /etc/default/grub

GRUB_CMDLINE_LINUX_DEFAULT="... quiet splash loglevel=3 rd.udev.log_priority=3 vt.global_cursor_default=0"
```

7. Recreate grub config.
```bash
$ sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### Display manager
A [display manager](https://wiki.archlinux.org/index.php/display_manager), or login manager, is typically a graphical user interface that is displayed at the end of the boot process in place of the default shell.

Install [`sddm`](https://wiki.archlinux.org/index.php/SDDM) DM and enable it.
```bash
$ yay -S sddm
$ sudo systemctl enable sddm.service
```

Install a theme.
```bash
$ yay -S sddm-theme-sugar-candy-git
```

**Note**: Sddm configuration is set up in the [Dotfiles Optional section](https://github.com/dmitana/dotfiles#optional).

### User directories
Well-known user directories like Downloads or Music are created by the `xdg-user-dirs-update.service` user service, that is provided by [xdg-user-dirs](https://www.archlinux.org/packages/?name=xdg-user-dirs) and enabled by default upon install. 
```bash
$ yay -S xdg-user-dirs
$ xdg-user-dirs-update
```

### Fonts
Install used fonts and some [nerd fonts](https://github.com/ryanoasis/nerd-fonts).
```bash
$ yay -S ttf-dejavu ttf-liberation ttf-droid noto-fonts noto-fonts-emoji ttf-mononoki nerd-fonts-mononoki ttf-meslo ttf-meslo-nerd ttf-fira-mono ttf-fira-sans ttf-inconsolata ttf-opensans ttf-roboto ttf-ubuntu-font-family
```

Enable font presets by creating symbolic links.
```bash
$ sudo ln -s /etc/fonts/conf.avail/70-no-bitmaps.conf /etc/fonts/conf.d
$ sudo ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf /etc/fonts/conf.d
$ sudo ln -s /etc/fonts/conf.avail/11-lcdfilter-default.conf /etc/fonts/conf.d
```
The above will disable embedded bitmap for all fonts, enable sub-pixel RGB rendering, and enable the LCD filter which is designed to reduce colour fringing when subpixel rendering is used.

For font consistency, all applications should be set to use the serif, sans-serif, and monospace aliases, which are mapped to particular fonts by fontconfig.

Create `/etc/fonts/local.conf`. You can get the actual names of fonts by `fc-list`.
```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
    <match>
        <edit mode="prepend" name="family">
            <string>MesloLGS</string>
        </edit>
    </match>
    <match target="pattern">
        <test qual="any" name="family">
                <string>serif</string>
        </test>
        <edit name="family" mode="assign" binding="same">
                <string>Noto Serif</string>
        </edit>
    </match>
    <match target="pattern">
        <test qual="any" name="family">
            <string>sans-serif</string></test>
        <edit name="family" mode="assign" binding="same">
                <string>Noto Sans</string>
        </edit>
    </match>
    <match target="pattern">
        <test qual="any" name="family">
            <string>monospace</string>
        </test>
        <edit name="family" mode="assign" binding="same">
                <string>Noto Mono</string>
        </edit>
    </match>
</fontconfig>
```

### Keyboard layout
Create a new keyboard layout configuration using [localectl](https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration#Using_localectl). It will save the configuration in `/etc/X11/xorg.conf.d/00-keyboard.conf`, this file should not be manually edited, because localectl will overwrite the changes on next start.
```bash
$ localectl --no-convert set-x11-keymap us,sk pc104 ,qwerty grp:alt_shift_toggle
```
After reboot a new keyboard layout will work.

### GTK3 Theme
1. Install app for chaging system fonts, icons, themes and cursor themes.
```bash
$ yay -S lxappearance-gtk3
```

2. Instal GTK3 theme, currently my favourite is [Materia Dark Compact](https://github.com/nana-4/materia-theme).
```bash
$ yay -S materia-gtk-theme
```

3. Install icon theme, currently my favourite is [Papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme).
```bash
$ yay -S papirus-icon-theme
```

4. Install cursor theme, currently my favourite is [Vimix](https://github.com/vinceliuice/Vimix-cursors).
```bash
$ yay -S vimix-cursors
```

5. GTK3 theme, icon theme, fonts and cursor themes can be set in `lxappearance`. If you already have cloned [dotfiles](https://github.com/dmitana/dotfiles), then everything should be set (maybe a reboot is needed).

## Dotfiles
Now, install [Dotfiles](https://github.com/dmitana/dotfiles). After that, come back and finish this setup.

**Note**: the AwesomeWM config is installed by `dots-awesome-install` (Dotfiles README, step 10). If there is a problem with its widgets, check the [dotfiles-awesome README](https://github.com/dmitana/dotfiles-awesome) (private repo).

## Power management
Measured on the Legion 7 16IRX9: ~50 W → ~20 W on battery at office load. Do **not** install Deepin (or `deepin-screen-recorder`, which pulls it in): its `deepin-power-control` rewrites TLP with a `performance` profile on every boot.

1. Install [TLP](https://wiki.archlinux.org/index.php/TLP) and its optional dependencies.
```bash
$ yay -S tlp ethtool smartmontools
```

2. Copy the battery profile from the dotfiles (governor `powersave`, EPP `balance_power`, ASPM `powersupersave`, runtime PM `auto`, Wi-Fi power save, NMI watchdog off, platform profile `low-power` on battery / `balanced` on AC). Fn+Q overrides the platform profile (blue = `low-power`, white = `balanced`, red = `performance`) until the next charger plug/unplug, when TLP applies its value again. Do not symlink it: `tlp.service` runs with `ProtectHome=yes` and silently ignores a link into `/home` at boot. Copy it again after every change.
```bash
$ sudo install -m644 ~/etc/tlp/50-battery.conf /etc/tlp.d/50-battery.conf
$ sudo tlp start
```

3. Enable `TLP` and mask `systemd-rfkill` to avoid conflicts with TLP's radio switching.
```bash
$ sudo systemctl enable --now tlp.service
$ sudo systemctl mask systemd-rfkill.service systemd-rfkill.socket
```

4. GPU: `nvidia-open` enables fine-grained runtime D3 by default, so the dGPU powers off when unused (~7 W). Keep `nvidia-persistenced` disabled, and check with sysfs, not `nvidia-smi` (which wakes the GPU).
```bash
$ sudo systemctl disable --now nvidia-persistenced.service
$ cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status   # suspended
```

5. The panel switches to 60 Hz on battery via `~/.local/bin/panel-refresh` (started from AwesomeWM autostart).

6. Measure with `power-measure [seconds]` on battery. Lenovo conservation mode keeps the battery at ~80 %; before a trip run `sudo tlp fullcharge`.

7. Chrome decodes video on the iGPU via VA-API (needs the driver from [Intel drivers](#intel-drivers)). The flags live in `~/.config/chrome-flags.conf` (tracked in the dotfiles); on this hybrid Intel+NVIDIA laptop it must also point VA-API at the iGPU render node, otherwise Chrome skips the NVIDIA node and silently falls back to software decode. Fully restart Chrome after a change and verify: `chrome://gpu` → "Video Acceleration Information" lists decode profiles, and `chrome://media-internals` shows `VaapiVideoDecoder` for a playing video. Chrome on Linux has no Energy Saver.

## Bluetooth
1. Install the [bluez](https://www.archlinux.org/packages/?name=bluez) package, providing the Bluetooth protocol stack.
2. Install the [bluez-utils](https://www.archlinux.org/packages/?name=bluez-utils) package, providing the `bluetoothctl` utility.
3. The generic Bluetooth driver is the `btusb` Kernel module. [Check](https://wiki.archlinux.org/index.php/Kernel_module#Obtaining_information) whether that module is loaded. If it's not, then [load](https://wiki.archlinux.org/index.php/Kernel_module#Manual_module_handling) the module.
4. Start/enable bluetooth.service.
```bash
$ yay -S bluez bluez-utils
$ sudo systemctl enable --now bluetooth
$ lsmod | grep btusb
# Optionally load the module
$ sudo modprobe btusb
```

5. Install [Blueman](https://wiki.archlinux.org/index.php/Blueman), a full featured Bluetooth manager.
```bash
$ yay -S blueman
$ blueman-applet
```

## Root filesystem snapshots
Such [snapshots](https://wiki.archlinux.org/index.php/Create_root_filesystem_snapshots_with_LVM) can be used for full system backups with minimal downtime or **testing system updates with the option to revert them**.

Create `/etc/systemd/system/mk-lvm-snapshots.service` containing:
```bash
[Unit]
Description=make LVM snapshots
Requires=local-fs-pre.target
Wants=local-fs.target
DefaultDependencies=no
Conflicts=shutdown.target
After=local-fs-pre.target
Before=local-fs.target

[Install]
WantedBy=make-snapshots.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/lvcreate -l 100%%FREE -n root-snapshot -s /dev/vg0/root
```
**Note**: Character `%` have to be escaped in systemd files using another `%`.

Create a new systemd target `/etc/systemd/system/make-snapshots.target`:
```bash
[Unit]
Description=Make Snapshots
Requires=graphical.target
```

Enable `mk-lvm-snapshots.service`:
```bash
$ sudo systemctl enable mk-lvm-snapshots.service 
```

Create GRUB menu netry in `/boot/grub/custom.cfg` based on the `/boot/grub/grub.cfg` entry for your normal startup. The kernel command line is extended to start the new `make-snapshots.target`:
```bash
### make snapshots ###
menuentry 'Arch Linux - make snapshots' --class arch --class gnu-linux --class gnu --class os {
... # copy from /boot/grub/grub.cfg
        echo    'Loading Linux core repo kernel ...'
        linux   /boot/vmlinuz-linux root=/dev/vg0/root rw loglevel=3 quiet systemd.unit=make-snapshots.target
        echo    'Loading initial ramdisk ...'
        initrd  /boot/intel-ucode.img /boot/initramfs-linux.img
}
```

If you want to create root filesystem snapshot e.g. when performing full system update boot `Arch Linux - make snapshots`. If you want to permantly stick to the updates just drop the snapshot with `sudo lvremove /dev/vg0/root-snapshot`. If you want to revert to the snapshotted state issue a `sudo lvconvert --merge /dev/vg0/root-snapshot` for the snapshot. During the next restart of the system (use the default target) the snapshot is merged back into your regular volume. All changes to the volume happened after the snapshot are undone. 

## Screen locking
1. Install [slock](https://wiki.archlinux.org/index.php/Slock).
```bash
$ yay -S slock
```

2. Create the following service `/etc/systemd/system/slock@.service` which turns off the monitor and locks the screen before suspend.
```
[Unit]
Description=Lock X session using slock for user %i
Before=sleep.target

[Service]
User=%i
Environment=DISPLAY=:0
ExecStartPre=/usr/bin/xset dpms force suspend
ExecStart=/usr/bin/slock

[Install]
WantedBy=sleep.target
```

3. Enable for username `user` (change to your username).
```bash
$ sudo systemctl enable slock@user.service
```

**Note**: If you want patches, [download](https://tools.suckless.org/slock/) and install `slock` by hand using `sudo make install`. Before installation, change `user` and `group` in `config.def.h` to `nobody`. Patches can be applied using `patch -p1 < patch -p1 < path/to/patch.diff`. Do not forget to remove `config.h` when patching.

## NVIDIA Docker
For gpu support install [nvidia-docker](https://github.com/NVIDIA/nvidia-docker). Currently working method is to install `nvidia-container-toolkit`.
```bash
$ yay -S nvidia-container-toolkit
$ sudo systemctl restart docker
```

Verify correct installation of `nvidia-container-toolkit` by running a base CUDA container.
```bash
$ docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```

This should result in a similar console output.
```bash
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 450.51.06    Driver Version: 450.51.06    CUDA Version: 11.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  Tesla T4            On   | 00000000:00:1E.0 Off |                    0 |
| N/A   34C    P8     9W /  70W |      0MiB / 15109MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

After successful verification you can remove the CUDA image.
```bash
$ docker rmi nvidia/cuda:11.0-base
```

### `nvidia-container-toolkit` cgroups v2 support
[Cgroups v2 is the default as of `systemd` v248](https://wiki.archlinux.org/index.php/cgroups#Switching_to_cgroups_v2), but `nvidia-container` doesn't support it yet [[1](https://github.com/NVIDIA/nvidia-docker/issues/1447), [2](https://github.com/NVIDIA/libnvidia-container/issues/111)]. To make GPU support work, you have to force using of cgroups v1 instead of v2.

To do this, add `systemd.unified_cgroup_hierarchy=0` kernel command line parameter to `/etc/default/grub`.
```bash
/etc/default/grub

GRUB_CMDLINE_LINUX_DEFAULT="... systemd.unified_cgroup_hierarchy=0"
```

Don't forget to regenerate grub config `/boot/grub/grub.cfg` using `grub-mkconfig`.
```bash
$ grub-mkconfig -o /boot/grub/grub.cfg
```

## Printing
1. Install [cups](https://wiki.archlinux.org/index.php/CUPS) package.
```bash
$ yay -S cups
```

2. Enable `org.cups.cupsd.socket`.
```bash
$ sudo systemctl enable --now org.cups.cupsd.socker
```

3. Install [printer drivers](https://wiki.archlinux.org/index.php/CUPS/Printer-specific_problems).
```bash
# For HP install hplip and setup a printer
$ yay -S hplip
$ hp-setup -i
```

## Scanning
1. Install [sane](https://wiki.archlinux.org/title/SANE) package with drivers.
```bash
$ yay -S sane sane airscan ipp-usb
```

2. Enable and start `ipp-usb.service` to allow using IPP protocol over USB connection.
```bash
$ sudo systemctl enable --now ipp-usb.service
```

3. Install `hplip-plugin` for HP scanner support.
```bash
$ yay -S hplip-plugin
```

4. Check whether `sane` recognizes scanner.
```bash
$ scanimage -L
```

Scanner should be in the output.
```
device `v4l:/dev/video0' is a Noname Integrated_Webcam_HD: Integrate virtual device
device `hpaio:/usb/HP_LaserJet_MFP_M129-M134?serial=VNFYY50649' is a Hewlett-Packard HP_LaserJet_MFP_M129-M134 all-in-one
```

5. Install [Simple Scan](https://en.wikipedia.org/wiki/Scanner_Access_Now_Easy#Simple_Scan) frontend.
```bash
$ yay -S simple-scan
```

## Electronic ID in Slovakia
1. Install required packages (eID client, web signer, IcedTea, and Java).
   ```bash
   $ yay -S eidklient disig-web-signer icedtea-web jre8-openjdk jre8-openjdk-headless java8-openjfx java11-openjfs
   ```

1. Download and install [D.Launcher](https://www.slovensko.sk/sk/na-stiahnutie).
   ```bash
   $ wget https://www.slovensko.sk/static/zep/apps/DLauncher.linux.x86_64.zip
   $ unzip DLauncher.linux.x86_64.zip
   $ chmod +x DLauncher.linux.x86_64.run
   $ ./DLauncher.linux.x86_64.run
   ```

1. Enable and start `pcscd` service to access the built in card reader.
   ```bash
   $ sudo systemctl enable --now pcscd.service
   ```

1. Create a file `~/.config/icedtea-web/deployment.properties` with the following content.
   ```bash
   deployment.jre.dir=/usr/lib/jvm/java-8-openjdk
   ```

1. Start `eID` client via `EAC_MW_klient`.

### References
* [Using electronic ID on Arch in Slovakia pt.2](https://peterbabic.dev/blog/using-electronic-id-on-arch-in-slovakia-pt2/)

## Logical volume (LV) extending by adding a new physical volume (PV)
The extendind consists of these steps:

1. Create a new LVM partition using `fdisk`.

1. Add a new PV for the created LVM partition.

1. Extend VG  and LV.

### Create a new partition for LVM
1. Use `fdisk` for the appropriate device.
   ```bash
   # fdisk /dev/sdX
   ```

1. Press `n` to add a new partition.

1. **If** prompted, specify the partition type, type `p` to create a primary partition or `e` to create an extended one. There may be up to four primary partitions.

1. Press `Enter` to select default partition number (e.g. `1` so the full path is `/dev/sdX1`).

1. Press `Enter` to select default starting sector.

1. Press `Enter` to select default ending sector or use the `+` symbol to specify a position relative to the start sector measured in sectors, kibibytes (`K`), mebibytes (`M`), gibibytes (`G`), tebibytes (`T`), or pebibytes (`P`); for instance, setting `+2G` as the last sector will specify a point 2GiB after the start sector.

1. Type `43` (Linux LVM) as the partition's type id. If not promted, press `t` to change a partition type, then press `Enter` to select default (latest) partition number and then type `30` as the partition type.

1. Press `w` to write table to disk and exit.

1. Check out whether the partition was created successfuly.
   ```bash
   $ lsblk
   ```

### Add a new PV for the created LVM partition
1. Check out existing physical volumes.
   ```bash
   # pvs
   ```

1. Create a new PV for the created LVM partition (adjust the partition path). 
   ```bash
   # pvcreate /dev/sdX1
   ```

1. Check out whether the physical volume was created successfuly.
   ```bash
   # pvs
   ```

### Extend VG and LV
1. Find out the name of the VG that will be extented (LV is in VG that will be extended).
   ```bash
   # lvs
   ```

1. Extend the appropriate VG with the created PV.
   ```bash
   # vgextend <VG-name> /dev/sdX1
   ```

1. Check out whether the VG was extended successfuly.
   ```bash
   # vgs
   ```

1. Extend the approriate LV by the appropriate size (e.g. 5G).
   ```bash
   # lvextend -L +5G /dev/<VG-name>/<LV-name>
   ```

1. Check out whether the LV was extented successfuly.
   ```bash
   $ lsblk
   # pvs
   # vgs
   # lvs
   ```

1. Resize the file system.
   ```bash
   # resize2fs /dev/<VG-name>/<LV-name>
   ```

1. Check out whether the file system was resized successfuly.
   ```bash
   $ df -h
   ```

## Install daily application
### File managers
`vifm` as vi file manager (also install `ueberzug` for image preview)

`thunar`, as GUI file manager

    * `thunar-archive-plugin`
    * `tumbler` as a photo thumbnails generator
    * `ffmpegthumbnailer` as a video thumbnails generaator

### Media
`spotify` as a digital music streaming service

`sxiv` as a simple X image viewer

`mpv` as a media player

`playerctl` as a media players controller

### Media editors
`gimp` as image manipulation program

### Office tools
`libreoffice-fresh` as a office suite

### Communication tools
`thunderbird` as a e-mail client

`pidgin` as a XMPP client

`slack-desktop` as team communicator

`whatsapp-for-linux` as WhatsApp

### Archive tools
`zip` as zip archive tool

`rar` as rar archive tool

`xarchiver` as GTK+ front end for managing archives

### Terminal stuff
`neofetch` as a command-line system information tool

`cmatrix` as Matrix

`bat`, `bat-extras`, `prettier` as a cat clone with wings (`prettier` is needed for `prettybat`)

`fzf` as a command-line fuzzy finder

`cht.sh-git` as the only cheat sheet you need

`ncdu` as a command-line disk usage manager

### VPNs
`openvpn`, `networkmanager-openvpn` as a OpenVPN client

### Other tools
`arandr` as visual front end for XRandR

`zathura`, `zathura-pdf-mupdf` as PDF viewer

`prismatik-psieg` as control to Lightpack devices (ambilight control)
