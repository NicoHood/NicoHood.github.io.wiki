This page describes my notes when using arch linux. Those settings even work with the Raspberry Pi 3. You can get a very fancy and even fast GUI for it too. But also for x64 PCs those settings give a very nice setup. **I am still an arch beginner. Consider this as my personal notes/settings/summary which might not be useful for you.** Most information can be found in the Arch wiki.

**This Page is very old. I will update it when I got time, possibly never. However the basic concept is still the same, I am just worried that some of my instructions were bad, cause at that time I was really new to arch. So use it with caution. Here is a sample screenshot:**

![xfce](pictures/Xfce4.png)

### Arch Installation
TODO for live cd. Raspi has pretty straight forward instructions.

### Packages

```bash
# Basic tools
sudo pacman -S wget htop bash-completion git base base-devel sudo avahi nss-mdns alsa-utils gnome-keyring nmap

# Development
sudo pacman -S avr-gcc avrdude libusb hidapi jdk8-openjdk jre8-openjdk vim

# Applications
sudo pacman -S firefox chromium qtox deja-dup rhythmbox gst-libav vlc thunderbird libreoffice-fresh gnome-disk-utility evince gnome-calculator pinta gpicview gnome-system-monitor irssi pidgin gparted gedit meld

# Optional
sudo pacman -S filezilla wine keepass bless puddletag

# Pentration testing
sudo pacman -S ettercap-gtk ettercap wireshark-gtk aircrack-ng reaver

# x64 only
sudo pacman -S kodi virtualbox virtualbox-guest-dkms linux-headers linux-lts-headers

# Raspberry only
sudo pacman -S kodi-rbp kodi-rbp-eventclients rng-tools wiringpi

# TODO
alsa tools pavucontrol ssh cryptsetup uget notes/todo vnc brasero/xfburn etc
```

Not available as official package:
* https://github.com/atom/atom
* https://github.com/arduino/Arduino
* https://github.com/hyperion-project/hyperion
* https://github.com/HandBrake
* https://github.com/dolphin-emu
* http://fritzing.org/download/
* https://www.saleae.com/downloads
* http://www.cadsoftusa.com/download-eagle/

### Configuration

```
# Use network manager
sudo systemctl start NetworkManager
sudo systemctl enable NetworkManager
```

### Display Manager
TODO xserver, lightdm/gdm

### Desktop Environment

#### Packages
To make the DE look better I installed the following packages:
* [Xfce](http://www.xfce.org/)
* [Arc Theme](https://github.com/horst3180/arc-theme)
* [Arc Icon Theme](https://github.com/horst3180/arc-icon-theme)
* [xfce4-whiskermenu-plugin](http://goodies.xfce.org/projects/panel-plugins/xfce4-whiskermenu-plugin)
* [plank](https://www.archlinux.org/packages/community/x86_64/plank/)
* [elementary-icon-theme](https://www.archlinux.org/packages/community/any/elementary-icon-theme/)
* [glacier wallpaper](https://pixabay.com/en/glacier-mountain-snow-hillside-869593/)

#### Installation
```bash
# Install DE, Arc dependencies and other extensions
sudo pacman -S xfce gnome-themes-standard gtk-engine-murrine base-devel xfce4-whiskermenu-plugin plank elementary-icon-theme

# Install other DE related tools
sudo pacman -S network-manager-applet networkmanager xfce4-notifyd nm-connection-editor file-roller thunar-archive-plugin xfce4-xkb-plugin xfce4-cpugraph-plugin xfce4-screenshooter

# Optional DE tools
sudo pacman -S alacarte xfce4-cpufreq-plugin

# Arc theme and icons have to be installed from AUR or from git
# See the official build instructions for the most up to date installation instructions.
git clone https://github.com/horst3180/arc-theme --depth 1 && cd arc-theme
./autogen.sh --prefix=/usr
sudo make install

cd ..

git clone https://github.com/horst3180/arc-icon-theme --depth 1 && cd arc-icon-theme

# Before you compile add elementary as fallback icon theme.
sed -ie "s/Inherits=.*/Inherits=elementary,Adwaita,gnome,hicolor/" Arc/index.theme

./autogen.sh --prefix=/usr
sudo make install
```

#### Configuration
* Enable the theme under `Settings->Appearance->Style`, `Settings->Appearance->Icons` and `Settings->Window Manager->Style`.
* Update the icon cache : `sudo gtk-update-icon-cache /usr/share/icons/Arc/`.
* Remove/reorder some panels and add the whiskermenu in `Settings->Panel->Items`.
* Configure whisker menu in `Appearance->PanelButton->Display` with `Icon and title` and `Behavior->Menu` with `Switch categories by hovering and `Position categories next to panel button`.
* Edit the `Action Buttons` entry in `Settings->Panel->Items`. Use `Action Buttons as `Appearance` and only check `Log Out...`
* Add `Keyboard Layouts` in `Settings->Panel->Items` and set it to `text`, `small`, `globally`.
* Add `Power Manager Plugin` in `Settings->Panel->Items`.
* Add `CPU Graph` in `Settings->Panel->Items` and pick the color of the task bar (`#2B2E37`) as `Background` and another color you like as `Color ` (I use the red color of the window closing button `#CC575D`). In `Advanced` set `Width` to `64`, `Associated command` to `gnome-system-monitor` and only check the `show border` box.
* Go to `Settings->Keyboard->Application Shortcuts` and add a new shortcut for `xfce4-screenshooter --fullscreen` for the `Print` key.
* Go to `Settings->Keyboard->Application Shortcuts` and add a new shortcut for `xfce4-popup-whiskermenu` for the `Super/Windows` key and remove the `Alt+F1`, `Alt+F2` and `Alt+F3` shortcuts.
* Call `plank --preferences` to set the `Transparent` theme.
* Add plank to `Settings->Session and Startup->Application Autostart`
* Disable `Automatically save session on logout` in `Settings->Session and Startup->General` under `Logout Settings`. Also hit `Clear saved session` in `Settings->Session and Startup->Session`.
* Enable the wallpaper under `Settings->Desktop->Background`. You have to copy the file to `/usr/share/background/xfce/`.
* Disable desktop icons in `Settings->Desktop->Icons` under `Icon type` as `None`.
* Also disable all desktop menus in `Settings->Desktop->Menus`.
* Set the window button layout to the left in `Settings->Window Manager->Style` under `Button layout`.
* Under `Settings->Window Manager Tweaks->Compositor` uncheck `Show shadows under dock windows` to get rid of the sticky horizontal line.
* Under `Settings->Window Manager Tweaks->Workspaces` uncheck `Use the mouse wheel on the desktop to switch workspaces`.
* Under `Settings->Window Manager Tweaks->Accessibility` uncheck `Use mouse wheel on tile bar to roll up the window`.
* Under `Settings->Window Manager Tweaks->Cycling` uncheck `Draw frame around selected windows while cycling` and check `Cycle through windows on all workspaces`.
* Disable workspaces under `Settings->Workspaces`.
* Under `Settings->File Manager->Behavior` select `Middle Click->Open folder in new tab`.
* Under `Settings->File Manager->Side Pane` set all `Icon Size` to `Very Small`.
* Under `Settings->Preferred Applications->Utilities->File Manager` use the `Caja File Manager` (might require manual installation).
* Open a Terminal and go to `Edit->Preferences->Appearance->Font` and select `Monospace 11`. Also set the `Background` to `Transparent background` with `Transparency 0.75`.

#### Optional Settings

##### Caja
Caja can also be used a file manager. Thunar manages the icon different, so in plank the "ugly" default icon is displayed instead of the file manager icon of the theme. However thunar has some advantages of look and plugin integrations of xfce.

##### Pantheon

I really like ElementaryOs. Some of the main programs are available for arch which can be searched like this:
```bash
pacman -Ss pantheon
```

The terminal gives me some errors currently, [here](https://bugs.launchpad.net/pantheon-terminal/+bug/1359962) is a workaround.

The file manager uses a single click by default and therefor needs also some customization.

##### Libre Office
Libre Office currently has [bad gtk3 support](https://github.com/horst3180/arc-theme/issues/569#issuecomment-224636298). To use `Arc-Darker` properly with libre office use this command to fix it:
```bash
sudo sed -i '/export SAL_USE_VCLPLUGIN=gtk/s/^#//g' /etc/profile.d/libreoffice-fresh.sh
```

### Yaourt

```bash
# Install yaourt from a non root user!
sudo pacman -Syyu
sudo pacman -S --needed git base-devel
mkdir yaourt && cd yaourt
git clone https://aur.archlinux.org/package-query.git
git clone https://aur.archlinux.org/yaourt.git
cd package-query
makepkg -sri
cd ..
cd yaourt
makepkg -sri
cd ../..
rm yaourt -rf
```