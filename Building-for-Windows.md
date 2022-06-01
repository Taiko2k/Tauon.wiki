Tauon for Windows is build using MSYS2

> Note: Only x64 will work with these instructions

1. Follow instructions on setting up PyGObject and MSYS2 as shown [here](https://pygobject.readthedocs.io/en/latest/getting_started.html#windows-getting-started). Make sure to install it to the default location.
2. Using MINGW64, run the following to install main Tauon and build dependencies:
    > pacman -S mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-flac mingw-w64-x86_64-gcc mingw-w64-x86_64-gtk3 mingw-w64-x86_64-libao mingw-w64-x86_64-libopenmpt mingw-w64-x86_64-libsamplerate mingw-w64-x86_64-opusfile mingw-w64-x86_64-pkgconf mingw-w64-x86_64-python mingw-w64-x86_64-python-gobject mingw-w64-x86_64-python-pillow mingw-w64-x86_64-python-pip mingw-w64-x86_64-wavpack
3. Install python dependencies:
    > pip install comtypes keyboard pysdl2 isounidecode requests beautifulsoup4 send2trash musicbrainzngs mutagen pyinstaller infi.systray
4. Clone Tauon repo to a location and cd to that directory (still in MINGW64).
5. Run:
    > bash compile-phazor.sh
6. To package:
    > cp extra/win-build.sh .  
    > bash win-build.sh  
7. The resulting build will be in the `dist` directory.