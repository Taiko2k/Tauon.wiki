## Guide for manual setup on Linux (Generic)

1) For convenience download and extract release zip package for Linux from the releases section, (i.e `Tauon.Music.Box.v2.X.X.Linux.Bass.64bit.zip` which includes the following dependencies not included in the git repo:

 - *Bass*
 - *BassEnc*
 - *BassMix*
 - *Bassenc_ogg*
 - *Bass_fx*
 - *Bassopus*
 - *Bassflac*
 - *Bass_ape*
 - *Basstta*
 - *Basswv*
 - *Bass_tta*
 - *Bass_aac*
 - *Bassalac*
 - *Python pysdl2*
 - *Python pylyrics*
 
 2) (Optional) Overwrite extracted folder with contents of this git repo to get latest dev version (may be unstable)

 3) Install the following main required dependencies. Take special note of the entries with bold version numbers meaning newer versions of those libraries are specifically required. You may have to compile them manually if your distro does not provide them.

  - Python 3 >= 3.5
  - SDL >= **2.0.5**
  - SDL_Image
  - Python Pillow
  - Python Stagger (Download or clone stagger https://github.com/lorentey/stagger and copy inner "stagger" folder to extracted tauon-music-box folder)
  - Python hsaudiotag (Download or clone https://github.com/hsoft/hsaudiotag  and copy inner "hsaudiotag" folder to extracted tauon-music-box folder)
  - Python pylast
  - Noto Fonts and Notos Fonts Emoji
  - Python flask
  - Python gi.repository/pygobject
  - Python pyCairo >= **1.10.1** https://github.com/pygobject/pycairo

4) Run using with python using `python3 tauon.py`
 


## Development setup on Arch Linux

1. Install from AUR or install dependencies manually such as listed in the PKGBUILD.
2. Copy program files or release package contents to a new folder.
3. Run using `python tauon.py`

## Development setup on Ubuntu

Something like this:

1. Download and extract the Tauon Music Box release package for linux from releases section.
2. Install dependencies ```sudo apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 python3-pylast fonts-noto python3-pil python3-gi python3-bs4 python3-cairo```
3. Download or clone hsaudiotag https://github.com/hsoft/hsaudiotag and copy inner "hsaudiotag" folder to extracted tauon-music-box folder
4. Download or clone stagger https://github.com/lorentey/stagger and copy inner "stagger" folder to extracted tauon-music-box folder

Finally, run from extracted tauon-music-box directory using ```python3 tauon.py```
