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

> **Hint:** If install was successful, you should see Tauon Music box in your launcher. (You might need to log out an in again). 

> **Hint:** You can optionally install BASS using the in-app install button. (Then restart app to complete install. Note there may be issues outputting to ALSA with BASS).

## Troubleshooting:

 - It says the playback thread crashed.
    - Try switch to the BASS backing in `MENU` > `Settings...` > `Audio`.
 - The program freezes when trying to switch to GStreamer.
    - ?? Possible bug?
 - The audio is crackly/slow with BASS backend.
    - ??. Try set output to an ALSA device instead of pulseaudio.
 - The default ALSA device is HDMI but I want headphones.
    - See "Selecting the Primary Audio Device" here https://wiki.manjaro.org/index.php?title=ALSA.