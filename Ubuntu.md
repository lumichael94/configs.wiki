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
* https://insider.razerzone.com/index.php?threads/linux-on-a-new-blade.4115/
    * After following the instructions, my left mouse click does not register.
    * synclient ClickPad=0 #This was 1 in "synclient -l". Turning it off fixed my problems.
* https://wiki.archlinux.org/index.php/razer