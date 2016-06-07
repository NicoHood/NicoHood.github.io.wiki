### Packages

```bash
sudo pacman -S wget firefox chromium htop bash-completion git base-devel sudo

### Desktop Environment

To make the DE look better I installed the following packages:
* [Xfce](http://www.xfce.org/)
* [Arc Theme](https://github.com/horst3180/arc-theme)
* [Arc Icon Theme](https://github.com/horst3180/arc-icon-theme)
* [xfce4-whiskermenu-plugin](http://goodies.xfce.org/projects/panel-plugins/xfce4-whiskermenu-plugin)
* plank

```bash
sudo pacman -S xfce gnome-themes-standard gtk-engine-murrine xfce4-whiskermenu-plugin plank

# Arc theme and icons have to be installed from AUR or from git
```

To customize those settings you need to enable the theme under `Settings->Appearance->Style`, `Settings->Appearance->Icons`, `Settings->Window Manager->Style` and remove/reorder some panels and add the whiskermenu in `Settings->Panel->Items`. Call `plank --preferences` to set the `Transparent` theme.

### Yaourt

```bash
# Install yaourt from a non root user!
sudo pacman -Syy
sudo pacman -S git base-devel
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