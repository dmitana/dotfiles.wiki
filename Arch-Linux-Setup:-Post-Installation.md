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
Use the previously installed [NetworkManager](https://wiki.archlinux.org/index.php/NetworkManager) to connect to the internet. You should and enable `NetworkManager.service`.
```bash
$ sudo systemctl enable --now NetworkManager
```

**Note**: You must ensure that no other service that wants to configure the network is running; in fact, multiple networking services will conflict. You can find a list of the currently running services with `systemctl --type=service` and then stop them.

After that, list nearby wifi networks and connect to a wifi network.
```bash
$ nmcli device wifi list
$ nmcli device wifi connect SSID password password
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
```bash
$ yay -S gnome-keyring
```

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
```bash
$ yay -S xf86-video-intel vulkan-intel vulkan-icd-loader mesa
```

#### NVIDIA drivers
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
# yay -S compton udiskie network-manager-applet deepin-screenshot xfce4-clipman-plugin autorandr arc-icon-theme acpi
```

### Display manager
A [display manager](https://wiki.archlinux.org/index.php/display_manager), or login manager, is typically a graphical user interface that is displayed at the end of the boot process in place of the default shell.

Install [`sddm`](https://wiki.archlinux.org/index.php/SDDM) DM and enable it.
```bash
$ yay -S sddm
$ sudo systemctl enable sddm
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

### Dotfiles
Now, install [Dotfiles](https://github.com/dmitana/dotfiles). After that, come back and finish this setup.

**Note**: if there is some problem with AwesomeWM widgets, check theirs [READMES](https://github.com/dmitana/dotfiles-test/tree/master/.config/awesome/widgets).

## Add keyboard layout
Create a new keyboard layout configuration using [localectl](https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration#Using_localectl). It will save the configuration in `/etc/X11/xorg.conf.d/00-keyboard.conf`, this file should not be manually edited, because localectl will overwrite the changes on next start.
```bash
$ localectl --no-convert set-x11-keymap us,sk pc104 ,qwerty grp:alt_shift_toggle
```
After reboot a new keyboard layout will work.

## Bluetooth
1. Install the [bluez](https://www.archlinux.org/packages/?name=bluez) package, providing the Bluetooth protocol stack.
2. Install the [bluez-utils](https://www.archlinux.org/packages/?name=bluez-utils) package, providing the `bluetoothctl` utility.
3. The generic Bluetooth driver is the `btusb` Kernel module. [Check](https://wiki.archlinux.org/index.php/Kernel_module#Obtaining_information) whether that module is loaded. If it's not, then [load](https://wiki.archlinux.org/index.php/Kernel_module#Manual_module_handling) the module.
4. Start/enable bluetooth.service.
```bash
$ yay -S bluez bluez-utils
$ yay -S enable --now bluetooth
$ lsmod | grep btusb
# Optionally load the module
$ sudo modprobe btusb
```

Install [Blueman](https://wiki.archlinux.org/index.php/Blueman), a full featured Bluetooth manager.
```bash
$ yay -S blueman
$ blueman-applet
```

## Install daily application
### Media
`spotify` as a digital music streaming service

### Media editors
`gimp` as image manipulation program

### Office tools
TODO

### Communication tools
`thunderbird` as a e-mail client

`pidgin` as a XMPP client

`slack-desktop` as team communicator

`whatsapp-nativefier-dark` as WhatsApp

### Terminal stuff
`neofetch` as a command-line system information tool

`cmatrix` as Matrix

### Other tools
`arandr` as visual front end for XRandR
