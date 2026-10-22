End users can install Tauon from Flathub:

```bash
flatpak install flathub com.github.taiko2k.tauonmb
```

The Flatpak manifest lives at https://github.com/flathub/com.github.taiko2k.tauonmb.

## Building from source

You need `flatpak-builder`, either from your distro or as `org.flatpak.Builder` from Flathub, and the Flathub remote set up.

```bash
git clone --recurse-submodules https://github.com/flathub/com.github.taiko2k.tauonmb.git
cd com.github.taiko2k.tauonmb
```

Build and install it for your user. `--install-deps-from=flathub` fetches the right GNOME SDK and Rust extension automatically:

```bash
flatpak-builder --force-clean --user --install-deps-from=flathub --install build-dir com.github.taiko2k.tauonmb.json
flatpak run com.github.taiko2k.tauonmb
```

Or build a single-file bundle you can share:

```bash
flatpak-builder --force-clean --install-deps-from=flathub --repo=repo build-dir com.github.taiko2k.tauonmb.json
flatpak build-bundle repo tauon.flatpak com.github.taiko2k.tauonmb
```

## Building a local checkout

The manifest builds a pinned Tauon commit. To test your own changes, edit the `tauonmb-git` module in `com.github.taiko2k.tauonmb.json` and replace its `git` source with your checkout:

```json
{
    "type": "dir",
    "path": "/path/to/your/Tauon"
}
```

Then build as above.

> [!NOTE]
> Since the move to the native launcher, Tauon is built as a wheel and installed into a prefix (see [BUILDING.md](https://github.com/Taiko2k/Tauon/blob/master/BUILDING.md#bundles)). For Flatpak, that means `python -m build --wheel`, then installing the wheel into `/app` and running `/app/bin/tauon`.
