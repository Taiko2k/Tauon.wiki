It is possible to install Tauon on ARM. (Tested on a Raspberry Pi 4. It runs just about as badly as everything else :laughing:. But usable!)

## Installing using Flatpak

First, you will need Flatpak installed. 

#### Installing Flatpak on Raspbian: 
 1. `apt install flatpak`
 2. `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`

#### Installing Flatpak on Manjaro:
 1. `sudo pacman -S flatpak`

For up to date instructions on installing Flatpak / for other distros, see [here](https://flatpak.org/setup/).

#### Installing Tauon Music Box Flatpak

Install Tauon Music Box using `flatpak install com.github.taiko2k.tauonmb`. 

> **Hint:** If install was successful, you should see Tauon Music box in your launcher. (You might need to log out and in again). 

> **Hint:** You can optionally install BASS using the in-app install button. Then restart app to complete install. Turn off the visualiser to conserve CPU usage.

> **Issue**: There may be issues outputting to ALSA on Flatpak. If you're getting bad audio quality with Pulseaudio, you might need to setup manually as below:

## Manual setup

### Raspbian

1. `git clone https://github.com/Taiko2k/TauonMusicBox.git`
2. `cd TauonMusicBox`
3. `sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 fonts-noto python3-gi python3-cairo gir1.2-notify python3-gi-cairo python3-gst-1.0`
4. `pip3 install --user -r requirements.txt`
5. Run using `python3 tauon.py`

### Manjaro ARM

1. Install `base-devel`
2. Install `tauon-music-box` from AUR

> **Hint:** You can optionally install BASS using the in-app install button. Then restart app to complete install. Turn off the visualiser to conserve CPU usage.

## Troubleshooting:

 - It says the playback thread crashed.
    - Try switch to the BASS backing in `MENU` > `Settings...` > `Audio`.
 - The program freezes when trying to switch to GStreamer.
    - ?? Possible bug?
 - The audio is crackly/slow with BASS backend.
    - ??. Try set output to an ALSA device instead of pulseaudio.
 - The output device is HDMI but I want headphones.
    - Try change the output device in your system audio settings.