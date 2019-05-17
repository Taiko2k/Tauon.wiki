> Guide may be out of date. Updated May 2019.

Currently, the default Flathub and AUR releases include BASS which is proprietary.

However, it is possible to exclude BASS in packaging. With BASS excluded, Tauon Music Box will automatically fall back to using GStreamer. The resultant package should then be fully FOSS/GPL compatible (To my knowledge, IANAL).

There are a few features missing in the GStreamer backend mode such as visualisations and Streaming, but basic playback should more or less work as expected.

### PKGBUILD

You can modify the PKGBUILD script to exclude BASS from the final package. Simply insert the following line after line 30 (the line just before the final curly bracket at the bottom):

`rm -r "$pkgdir/opt/$pkgname/lib"`

### Flatpak (Not tested, there may be mistakes or steps missing)

You can build the Flatpak yourself. GStreamer only manifest here https://github.com/Taiko2k/tauonmb-flatpak-gstreamer

1. Clone the above manifest repo
2. Install runtimes: `flatpak install flathub org.gnome.Platform//3.30 org.gnome.Sdk//3.30`
3. Build into repo: `flatpak-builder --repo=repo --force-clean build-dir com.github.taiko2k.tauonmb.json`
4. Add remote: `flatpak --user remote-add --no-gpg-verify tauon-repo repo`
5. Install: `flatpak --user install tauon-repo com.github.taiko2k.tauonmb`

> Adapted from https://docs.flatpak.org/en/latest/first-build.html