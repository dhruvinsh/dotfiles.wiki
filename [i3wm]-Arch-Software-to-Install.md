## Update the system

```
sudo pacman -Sy
```

## Windows Manger and Xorg
```
sudo pacman -S xorg xorg-server xorg-apps xorg-xinit i3-gaps 
```

## Graphic softwares
```
sudo pacman -S lxappearance arandr intel-ucode xf86-video-intel
```

## Fonts installation
```
sudo pacman -S ttf-anonymous-pro ttf-fira-code ttf-fira-mono ttf-hack ttf-inconsolata adobe-source-code-pro-fonts ttf-ubuntu-font-family noto-fonts ttf-dejavu xorg-fonts-misc ttf-roboto ttf-font-awesome
```

## some helpful softwares
```
sudo pacman -S xdg-user-dirs termite git curl wget neofetch compton rofi ranger feh htop redshift maim jq w3m openssh xclip ripgrep
```

## Text Editor
```
sudo pacman -s vim emacs 
```

## Browser
```
sudo pacman -S firefox chromium
```

## audio driver
```
sudo pacman -S alsa-utils
```

## video/audio software
```
sudo pacman -S mpv ffmpeg youtube-dl 
```

## Notification tools
```
sudo pacman -S dunst libnotify
```

## Input software
```
sudo pacman -S xf86-input-libinput
```

## Sensors and events
```
sudo pacman -S lm_sensors acpid upower
```

## Another useful font
```
git clone https://aur.archlinux.org/ttf-iosevka.git
cd ttf-iosevka
makepkg -si
```

## Polybar
```
git clone https://aur.archlinux.org/polybar.git
cd polybar
makepkg -si
```

## rxvt-unicode-pixbuf
```
git clone https://aur.archlinux.org/rxvt-unicode-pixbuf.git
cd rxvt-unicode-pixbuf
makepkg -si
```

## Git change default editor
```
git config --global core.editor "vim"
```

## Spacemacs Issue:
```
Solution for undo-tree failed to install.
This is not a bug in Spacemacs per se but I figured people would want the solution.

In ~/.emacs.d/init.el, at the top, I added

(setq gnutls-algorithm-priority "NORMAL:-VERS-TLS1.3")

and it solved my problems. Thanks to https://www.reddit.com/r/emacs/comments/cdei4p/failed_to_download_gnu_archive_bad_request/ for the pointer.
```