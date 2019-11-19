This guide may be out of date and not list exact steps. You can reference the PKGBUILD or Flatpak manifest as a working example.

## Dependencies

    - Python 3 >= 3.5
    - SDL >= **2.0.5**
    - SDL_Image
    - Python Pillow
    - Python Stagger https://github.com/lorentey/stagger
    - Python hsaudiotag https://github.com/hsoft/hsaudiotag
    - Python pylast >= **3.1.0**
    - Python flask
    - Python pygobject
    - Python pyCairo >= **1.10.1** https://github.com/pygobject/pycairo
    - Python send2trash
    - Python plexapi
    - Python pysdl2
    - Python pylyrics
    - Noto Fonts (Including Noto Sans ExtraCondensed. Emoji and CJK recommended.)

## Development setup on Arch Linux

1. Install from AUR. e.g. `trizen -S tauon-music-box`
2. `git clone https://github.com/Taiko2k/TauonMusicBox.git`
3. `cd TauonMusicBox`
2. `cp -rn /opt/tauon-music-box/* .` (Copies additional deps from AUR install)
3. Run using `python tauon.py`

## Setup on Ubuntu/Debian

Something like this:

 1. `git clone https://github.com/Taiko2k/TauonMusicBox.git`
 2. `cd TauonMusicBox`
 3. `sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 fonts-noto python3-gi python3-cairo gir1.2-notify python3-gi-cairo libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly`
 4. `pip3 install --user -r requirements.txt` (or install these in a virtual env)
 5. Run using `python3 tauon.py`

