Tauon is a small native (C++) launcher that owns SDL and the window, and runs the Python UI in an embedded Python interpreter. One CMake project builds the launcher, the Phazor audio backend and the translations, and `pip install` drives all of it. The result is a `tauon` executable inside your virtual environment.

> [!NOTE]
> `python src/tauon/__main__.py` and `python -m tauon` no longer work. Always start Tauon with the `tauon` launcher.

## 1. Get the source

```bash
git clone --recurse-submodules https://github.com/Taiko2k/Tauon.git
cd Tauon
```

If you already cloned it without submodules, run `git submodule update --init --recursive`.

## 2. Install system dependencies

Package names vary between distros. These lists are a best effort, so let us know if something is missing.

### Arch Linux

Installing the [AUR package](https://aur.archlinux.org/packages/tauon-music-box) pulls in everything Tauon needs at runtime. To build from source you also need:

```bash
sudo pacman -S --needed base-devel cmake ninja pkgconf gettext python \
  sdl3 flac libvorbis opusfile wavpack mpg123 libopenmpt libgme libsamplerate \
  libpipewire chromaprint libnotify librsvg python-gobject python-cairo \
  libappindicator ffmpeg noto-fonts noto-fonts-cjk
```

### Fedora

```bash
sudo dnf install gcc gcc-c++ cmake ninja-build pkgconf-pkg-config gettext python3-devel \
  SDL3-devel flac-devel libvorbis-devel opusfile-devel wavpack-devel libmpg123-devel \
  libopenmpt-devel game-music-emu-devel libsamplerate-devel pipewire-devel \
  libchromaprint-devel dbus-devel cairo-devel gobject-introspection-devel libjxl-devel \
  libnotify librsvg2 libayatana-appindicator-gtk3 ffmpeg-free \
  google-noto-sans-fonts google-noto-sans-cjk-fonts
```

### Debian / Ubuntu

```bash
sudo apt install build-essential cmake ninja-build pkg-config gettext python3-dev python3-venv \
  libflac-dev libvorbis-dev libopusfile-dev libwavpack-dev libmpg123-dev libopenmpt-dev \
  libgme-dev libsamplerate0-dev libpipewire-0.3-dev libchromaprint-dev libdbus-1-dev \
  libcairo2-dev libgirepository-2.0-dev gobject-introspection libjxl-dev \
  gir1.2-rsvg-2.0 gir1.2-notify-0.7 python3-gi-cairo libayatana-appindicator3-dev \
  ffmpeg fonts-noto fonts-noto-cjk
```

SDL3 is `libsdl3-dev` on newer releases (Debian 13, Ubuntu 25.04+). On older releases such as Ubuntu 24.04, build SDL3 into a local prefix:

```bash
curl -L -o sdl.tar.gz https://github.com/libsdl-org/SDL/releases/download/release-3.4.0/SDL3-3.4.0.tar.gz
mkdir sdl-src && tar --strip-components=1 -xf sdl.tar.gz -C sdl-src
cmake -S sdl-src -B sdl-build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$PWD/sdl-prefix"
cmake --build sdl-build && cmake --install sdl-build
export CMAKE_PREFIX_PATH="$PWD/sdl-prefix"
```

### Generic

**Build tools**
- Python 3.11 or newer, with development headers and a shared `libpython`
- CMake 3.20+, a C/C++17 compiler, Ninja (recommended) and pkg-config
- gettext (`msgfmt`, for the translations)
- Rust / cargo (optional, only for `lrclib-solver`)

**Libraries for the audio backend (Phazor)**
- SDL3
- libsamplerate
- wavpack
- opusfile
- libvorbis (vorbisfile)
- mpg123
- flac
- libopenmpt
- libgme (game-music-emu)
- PipeWire (optional; builds the PipeWire output backend)

kissfft and miniaudio are included as git submodules.

**Runtime**
- PyGObject and pycairo, plus GObject introspection data for Pango, Rsvg and Notify
- libnotify
- librsvg
- ffmpeg (transcoding and some formats)
- chromaprint
- libjxl (optional, JPEG XL artwork)
- libappindicator / ayatana-appindicator (tray icon; not needed with SDL 3.6.0+)
- projectM (optional, visualiser)
- noto-fonts, noto-fonts-cjk (optional, recommended)
- p7zip, unrar (optional, archive extraction)

Python dependencies are listed in `pyproject.toml`, and pip installs them for you.

## 3. Build and run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install ".[all]"
.venv/bin/tauon
```

If CMake can't find SDL3, point it at the prefix with `CMAKE_PREFIX_PATH=/path/to/sdl-prefix`.

### Development workflow

For development, use an editable install with a persistent build directory. Python changes take effect on the next launch, and re-running the install only rebuilds native code that changed.

```bash
python -m pip install scikit-build-core
python -m pip install --no-build-isolation -C build-dir=build/editable -e ".[all,dev]"
.venv/bin/tauon
```

`./run.sh` wraps this. **Clean venv run** sets up a fresh `.venv` from scratch, and **Dirty venv run** rebuilds and launches the existing one.

Useful notes:
- When run from a source checkout, Tauon keeps its user data in the checkout's `user-data` directory, not in `~/.local/share/TauonMusicBox`.
- Set `TAUON_USER_DATA_DIR=/some/dir` to use a throwaway profile.
- Run the tests with `python -m pytest src/tauon/tests`.

## Portable bundle

To make a self-contained, relocatable build like the release downloads:

```bash
python -m pip install ".[all]"
python tools/package_bundle.py --platform linux --portable
```

The output goes to `dist/package/TauonMusicBox`. A bundle only runs on systems with the same or a newer glibc than the machine that built it.

## Distro packages

Packages should build a wheel (`python -m build --wheel`), install it into the system prefix (for example with `python -m installer`), and ship `bin/tauon`. The [PKGBUILD in the AUR](https://aur.archlinux.org/packages/tauon-music-box) is a working example.

---

If you think these instructions are wrong or out of date, compare them with [BUILDING.md](https://github.com/Taiko2k/Tauon/blob/master/BUILDING.md) and the [CI workflow](https://github.com/Taiko2k/Tauon/blob/master/.github/workflows/build_and_release.yaml), and open an issue if they differ.
