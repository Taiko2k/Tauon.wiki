This guide may be out of date and not list exact steps. You can reference the PKGBUILD or Flatpak manifest as a working example.

## Dependencies

```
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
```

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

## Development setup in Windows

> **Note:** Windows may not be fully supported in any given version.

1. Go to http://www.msys2.org/ and download the one click installer, and install it with the defaults.
2. Go to and run C:\msys64\mingw64.exe
3. In the terminal window that pops up,  run (choose Y when prompted):
   >  pacman -Syu
4. Close the window, then repeat steps **2** and **3** again.
5. In that same window run:
   > pacman -S mingw-w64-x86_64-gtk3 mingw-w64-x86_64-python3 mingw-w64-x86_64-python3-gobject mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-python-pip mingw-w64-x86_64-python-pillow mingw-w64-x86_64-python-comtypes mingw-w64-x86_64-python-markupsafe
6. Download the zip file of this repo, and extract the `TauonMusicBox` folder to `c:\msys64` so that it now looks like `c:\msys64\TauonMusicBox`.
7. Run in that same window as before:
   > pip install -r c:/msys64/TauonMusicBox/extra/requirements-windows.txt
8. Download https://github.com/Taiko2k/TauonMusicBox/releases/download/v5.5.3/win-basslibs.zip and extract the `lib` folder to `c:\msys64\TauonMusicBox` so that it now looks like  `c:\msys64\TauonMusicBox\lib`
9. Run using `python tauon.py` or create a desktop shortcut by right click on your desktop and create a new shortcut. Enter the target as:
   >  C:\msys64\usr\bin\mintty.exe -w hide /bin/env MSYSTEM=MINGW64 /bin/bash -lc C:/msys64/TauonMusicBox/extra/win-run.sh

