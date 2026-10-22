Tauon for Windows is built with [MSYS2](https://www.msys2.org/), using its **CLANG64** environment.

## Build and run

1. Install MSYS2, then open the **MSYS2 CLANG64** shell (`C:\msys64\clang64.exe`).
1. Update MSYS2 and install git: `pacman -Syu git`. You may need to reopen the shell after the update.
1. Clone the repo:
   ```bash
   git clone --recurse-submodules https://github.com/Taiko2k/Tauon.git
   cd Tauon
   ```
1. Install the build dependencies:
   ```bash
   pacman -S --needed $(cat extra/msyspac.txt)
   ```
1. Build Tauon into a virtual environment:
   ```bash
   python -m venv .venv
   export CMAKE_PREFIX_PATH="${MSYSTEM_PREFIX}" CFLAGS="-I${MSYSTEM_PREFIX}/include"
   .venv/bin/python -m pip install ".[all]"
   ```
1. Run it with `.venv/bin/tauon.exe`.

For development, `./run.sh` sets up an editable install, so Python changes apply on the next launch.

> [!TIP]
> If the build fails on `opus_multistream.h`, see [this opusfile issue](https://github.com/xiph/opusfile/pull/47). CI works around it with:
> `sed -i 's,<opus_multistream.h>,<opus/opus_multistream.h>,' "${MSYSTEM_PREFIX}/include/opus/opusfile.h"`

## Optional extras

Put these in the root of the repo before packaging, and the bundler picks them up. You can grab them from the [Extras release](https://github.com/Taiko2k/Tauon/releases/tag/Extras) or copy them from an existing Tauon install.

- `TauonSMTC.dll` is needed for media keys and the Windows media overlay. To build it yourself, open `src/smtc/TauonSMTC.sln` in Visual Studio (or use MSBuild) and build the Release configuration.
- `lrclib-solver.exe` is used for LRCLIB lyrics. It is built from `src/lrclib-solver` with cargo.
- `fonts/` holds the Noto Sans font files, for nicer text rendering.

## Packaging

```bash
./run.sh 3
```

This runs **Windows build**, which builds and stages a portable app in `dist/package/TauonMusicBox`. The installer is made from that folder with [Inno Setup](https://jrsoftware.org/isinfo.php) using `extra/setup.iss`, after removing the `portable` marker file.

---

If you think these instructions are wrong or out of date, compare them with the Windows job in the [CI workflow](https://github.com/Taiko2k/Tauon/blob/master/.github/workflows/build_and_release.yaml), and open an issue if they differ.
