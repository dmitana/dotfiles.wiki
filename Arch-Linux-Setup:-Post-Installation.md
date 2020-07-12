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

## Graphical user interface
### Display server
Install [X](https://wiki.archlinux.org/index.php/Xorg) display server.
```bash
$ yay -S xorg-server xorg-xinit xorg-xrandr xorg-xprop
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
# yay -S compton udiskie network-manager-applet deepin-screenshot xfce4-clipman-plugin autorandr kitty arc-icon-theme acpi
```
Other dependencies:  `compton`, `udiskie`, `nm-applet`, `xfce4-clipman`, `autorandr`, firefox, `google-chrome`, `tft-liberation-font`, `kitty`, `arc icon theme`, `acpi`, paccache

### Display manager
TODO

### User directories
Well-known user directories like Downloads or Music are created by the `xdg-user-dirs-update.service` user service, that is provided by [xdg-user-dirs](https://www.archlinux.org/packages/?name=xdg-user-dirs) and enabled by default upon install. 
```bash
$ yay -S xdg-user-dirs
$ xdg-user-dirs-update
```

Now, install [dotfiles](https://github.com/dmitana/dotfiles-test). After that, come back and finish this setup.

## Multimedia
### Sound
Install audio drivers.
```bash
$ yay -S alsa-utils pulseaudio-alsa pulseaudio-bluetooth pulseaudio pavucontrol
```