## Update the system
sudo apt update &&
sudo apt upgrade

## Installing packages and desktop environment
sudo apt install git i3 feh fonts-powerline curl make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl emacs25 lxappearance redshift lm-sensors arandr net-tools scrot rxvt-unicode neofetch ranger tmux

## Git change default editor
git config --global core.editor "vim"

## Setup Playerctl
cd ~/.utils \
sudo dpkg -i playerctl-2.0.1_amd64.deb \
sudo dpkg -i ripgrep_0.10.0_amd64.deb \
cd ~  

## Setup spacemacs
git clone -b develop https://github.com/syl20bnr/spacemacs ~/.emacs.d

## Setting pyenv and installing python 3.7.2
curl https://pyenv.run | bash  
> This command not required anymore, part of the dotfiles now,
>printf '\n## Setting pyenv path\nexport PATH="$HOME/.pyenv/bin:$PATH"\neval "$(pyenv init -)"\neval "$(pyenv virtualenv-init -)"' >> ~/.bashrc

## Wallpaper setting up
feh --bg-scale ~/Pictures/wallpaper.jpg

## Setting up Icons
cd /tmp && rm -rf flat-remix &&  
git clone https://github.com/daniruiz/flat-remix &&  
mkdir -p ~/.icons && cp -r flat-remix/Flat-Remix* ~/.icons/ &&  
cd ~  
>below command only works for gnome ubuntu not for i3. in i3 lxappearance required  
>gsettings set org.gnome.desktop.interface icon-theme "Flat-Remix-Blue"

## Setting up Teamviewer
cd .utils/
curl -LO https://download.teamviewer.com/download/linux/teamviewer_amd64.deb
sudo dpkg -i teamviewer_amd64.deb
sudo apt -f install
cd ..

# Bare Ubuntu additional packages
```
fonts-liberation libappindicator3-1 libauthen-sasl-perl libdata-dump-perl \
libencode-locale-perl libfile-basedir-perl libfile-desktopentry-perl \
libfile-listing-perl libfile-mimeinfo-perl libfont-afm-perl \
libhtml-form-perl libhtml-format-perl libhtml-parser-perl \
libhtml-tagset-perl libhtml-tree-perl libhttp-cookies-perl \
libhttp-daemon-perl libhttp-date-perl libhttp-message-perl \
libhttp-negotiate-perl libindicator3-7 libio-html-perl \
libio-socket-ssl-perl libipc-system-simple-perl liblwp-mediatypes-perl \
liblwp-protocol-https-perl libmailtools-perl libnet-dbus-perl \
libnet-http-perl libnet-smtp-ssl-perl libnet-ssleay-perl libtie-ixhash-perl \
libtimedate-perl libtry-tiny-perl liburi-perl libwww-perl \
libwww-robotrules-perl libx11-protocol-perl libxml-parser-perl \
libxml-twig-perl libxml-xpathengine-perl perl-openssl-defaults xdg-utils
```