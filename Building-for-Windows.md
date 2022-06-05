Tauon for Windows can be built using MSYS2

1. Follow instructions on setting up PyGObject and MSYS2 for Windows as shown in the [PyGObject docs](https://pygobject.readthedocs.io/en/latest/getting_started.html#windows-getting-started). Steps 1 to 5. Make sure to install it to the default location.
2. Using MINGW64 that is inside the installed msys64 folder, run the following to install main Tauon and build dependencies:
    > pacman -S mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-flac mingw-w64-x86_64-gcc mingw-w64-x86_64-gtk3 mingw-w64-x86_64-libao mingw-w64-x86_64-libopenmpt mingw-w64-x86_64-libsamplerate mingw-w64-x86_64-opusfile mingw-w64-x86_64-pkgconf mingw-w64-x86_64-python mingw-w64-x86_64-python-gobject mingw-w64-x86_64-python-pillow mingw-w64-x86_64-python-pip mingw-w64-x86_64-wavpack
3. Install python dependencies:
    > pip install comtypes keyboard pysdl2 isounidecode requests beautifulsoup4 send2trash musicbrainzngs mutagen pyinstaller infi.systray
4. Download Tauon source code to a location and cd to that directory (still in MINGW64).
5. Run:
    > bash compile-phazor.sh
6. (optional) In source directory, create a directory named `fonts`, and place Noto Sans font files in there.
6. You should now be able to run using `python tauon.py`. To package into an exe:
    > cp extra/win-build-exe.sh .  
    > bash win-build-exe.sh  
7. The resulting build will be in the `dist` directory.
