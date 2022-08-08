Releases of Tauon on the Flathub beta channel are released situationally for testing and may not be up to date with latest development commit or stable release.

To install:

```
flatpak remote-add flathub-beta https://flathub.org/beta-repo/flathub-beta.flatpakrepo
flatpak install flathub-beta com.github.taiko2k.tauonmb
flatpak make-current com.github.taiko2k.tauonmb beta
```

___

To switch back to stable:

```
flatpak make-current com.github.taiko2k.tauonmb stable
```
To remove beta remote:
```
flatpak remote-delete flathub-beta
```