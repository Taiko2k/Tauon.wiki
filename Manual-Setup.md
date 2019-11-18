This guide may be out of date and not list exact steps. You can reference the PKGBUILD or Flatpak manifest as a working example.

## Guide for manual setup on Linux (Generic)

1) For convenience download and extract release zip package for Linux from the releases section, (i.e `Tauon.Music.Box.v2.X.X.Linux.Bass.64bit.zip` which includes the following dependencies:

   - (Required BASS lib's) *Bass*, *BassEnc*, *BassMix*, *Bassenc_ogg*, *Bass_fx*
   - (Optional BASS lib's): *Bassopus*, *Bassflac*, *Bass_ape*, *Basstta*, *Basswv*, *Bass_tta*, *Bass_aac*, *Bassalac*
   - *Python pysdl2*
   - *Python pylyrics*
 
 2) (Optional) Overwrite extracted folder with contents of this git repo to get latest dev version (may be unstable)

 3) Install the following main required dependencies.

    - Python 3 >= 3.5
    - SDL >= **2.0.5**
    - SDL_Image
    - Python Pillow
    - Python Stagger https://github.com/lorentey/stagger
    - Python hsaudiotag https://github.com/hsoft/hsaudiotag
    - Python pylast >= **3.1.0**
    - Noto Fonts
    - Python flask
    - Python pygobject
    - Python pyCairo >= **1.10.1** https://github.com/pygobject/pycairo
    - Python send2trash
    - Python plexapi

4) Run using with python using `python3 tauon.py`
 

## Development setup on Arch Linux

1. Install from AUR or install dependencies manually such as listed in the PKGBUILD.
2. Copy program files or release package contents to a new folder.
2. Git clone the TauonMusicBox repo and copy in the above folder but don't overwrite existing files. (optional)
3. Run using `python tauon.py`

## Development setup on Ubuntu

Something like this (may be out of date):

1. Download and extract the Tauon Music Box release package for linux from releases section.
2. Install dependencies ```sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 fonts-noto python3-gi python3-cairo gir1.2-notify python3-gi-cairo libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav```
3. Download or clone hsaudiotag https://github.com/hsoft/hsaudiotag and copy inner "hsaudiotag" folder to extracted tauon-music-box folder
4. Download or clone stagger https://github.com/lorentey/stagger and copy inner "stagger" folder to extracted tauon-music-box folder

Finally, run from extracted tauon-music-box directory using ```python3 tauon.py```
