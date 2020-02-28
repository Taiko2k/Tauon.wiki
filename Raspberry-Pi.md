It is possible to install Tauon on a raspberry pi. It runs just about as badly as everything else :laughing:. But usable! (On a raspberry pi 4)

## Raspbian

 1. `git clone https://github.com/Taiko2k/TauonMusicBox.git`
 2. `cd TauonMusicBox`
 3. `sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 fonts-noto python3-gi python3-cairo gir1.2-notify python3-gi-cairo`
 4. `pip3 install --user -r requirements.txt`
 5. Run using `python3 tauon.py`

## Manjaro ARM

 - Install `base-devel`
 - Install *tauon-music-box* from AUR

### Enabling BASS backend:

 - Delete any existing contents of lib folder (`/opt/tauon-music-box/lib` with aur install), and copy in ARM versions of BASS *.so.
    - Download from zip files from http://www.un4seen.com/forum/?topic=13804.0 and extract `*.so` files to `lib` folder. Minimum required are `bass24-linux-arm.zip`, `bassenc24-linux-arm.zip` and `bass_fx24-linux-arm.zip`.
    - Use *.so files from `aarch` subfolder if on 64bit / Manjaro.
    - User *.so files from `hardfp` subfolder if on Raspbian.

 > **Tip:** Leave the visualizer off to converse CPU usage

## Troubleshooting:

 - It says the playback thread crashed.
    - Switch to GStreamer backend or try install BASS.
 - The program freezes when trying to switch to GStreamer.
    - ?? Possible bug?
 - The audio is crackly/slow with BASS backend.
    - ??. Try output to an alsa device instead of pulseaudio.
 - The default alsa device is HDMI but I want headphones.
    - See "Selecting the Primary Audio Device" here https://wiki.manjaro.org/index.php?title=ALSA.