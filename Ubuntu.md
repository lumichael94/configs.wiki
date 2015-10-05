## Fresh install
* sudo apt-get update
* sudo apt-get upgrade


## Gnome
* sudo apt-get install gnome-shell

## Terminal
* sudo apt-get install zsh
* sudo apt-get install tmux
* sudo apt-get install vim

## Essentials
* sudo apt-get install git
* Atom Editor
    * https://atom.io/

## Appearance
* Numix Theme and Circle Icons
    * sudo add-apt-repository ppa:numix/ppa
    * sudo apt-get update
    * sudo apt-get install numix-gtk-theme numix-icon-theme-circle 
* Tweak Tool
    * sudo apt-get install unity-tweak-tool

## Haskell
* sudo apt-get install haskell-platform
* For a more updated, cleaner installation, do not use this method.
    * https://www.haskell.org/downloads/linux

## Java
* java -version
* sudo apt-get install default-jre
* sudo apt-get install default-jdk


## Removing unused packages
### LibreOffice
* sudo apt-get remove --purge libreoffice*
* sudo apt-get clean
* sudo apt-get autoremove

##For my Razer Blade 2013
* For more updated changes and to get my trackpad working, I opted to upgrade the linux kernel
    * http://ubuntuhandbook.org/index.php/2015/08/upgrade-kernel-4-2-ubuntu/