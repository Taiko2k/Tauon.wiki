It is possible to install Tauon on 64bit ARM. (Tested on a Raspberry Pi 4)

## Installing using Flatpak

First, you will need Flatpak installed.

#### Installing Flatpak on Raspberry Pi OS  (Raspbian)
 1. `apt install flatpak`
 2. `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

> **Note**: Flathub has phased out support for 32bit ARM, so you will need 64bit version of Raspberry Pi OS to use this.

#### Installing Flatpak on Manjaro:
 1. `sudo pacman -S flatpak`

For up to date instructions on installing Flatpak / for other distros, see [here](https://flatpak.org/setup/).

#### Installing Tauon Music Box Flatpak

Install Tauon Music Box using `flatpak install com.github.taiko2k.tauonmb`. 

> **Hint:** If install was successful, you should see Tauon Music box in your launcher. (You might need to log out and in again). 

## Manual setup

### Raspbian

> :information_source: Instructions here are out of date / incomplete.

1. `git clone https://github.com/Taiko2k/TauonMusicBox.git`
2. `cd TauonMusicBox`
3. `sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 fonts-noto python3-gi python3-cairo gir1.2-notify python3-gi-cairo`
4. `pip3 install --user -r requirements.txt`
5. Run using `python3 tauon.py`

### Manjaro ARM

1. Install `base-devel`
2. Install `tauon-music-box` from AUR

# Troubleshooting

If you get crackling audio on Raspberry Pi OS (Raspbian), try set the setting `always-ffmpeg` to `true` in Tauons config file. 