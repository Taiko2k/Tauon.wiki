
## Installing Tauon Music Box.
### **AUR** 
 - If you are using an **Arch Linux** based distro, I suggest installing the AUR version over the Flatpak version. (Unless you specifically want the permission control that Flatpak grants).
 - I suggest using an AUR helper as there are multiple AUR only dependencies which could get tedious installing manually.

### Flatpak

**To install the Flatpak version**, run `flatpak install flathub com.github.taiko2k.tauonmb` If you don't have Flatpak already installed, see instructions for your distro [here](https://flatpak.org/setup/)

Current differences of the Flatpak version are:
    - May need to configure permissions manually (may be positive if you're security conscious)
    - Possibly slightly slower startup time
    - Missing Discord RP support
    - Output device selector is bugged 

### FOSS Mode
 The current official AUR and Flatpak packages include the proprietary BASS libs, however it's possible to use Tauon Music Box **exclusively using the GStreamer backend** (Only some features like the visualiser will be disabled). I don't currently package these separately simply because it's time consuming to do (Maybe I should? Let me know what you think.) 

If you're interested in building such packages and are feeling adventurous, you can take a look at instructions [here](https://github.com/Taiko2k/TauonMusicBox/wiki/Packaging-for-FOSS-GPL-compatibility)

## System config

 - If you want to be able to use **MusicBrainz Picard** as an editor and don't have it installed already, you can find instructions on how to install on this page: https://picard.musicbrainz.org/downloads/ 
    > Note that the Flatpak version won't work with Tauon, it must be host installed.
    - For Arch Linux, to install: `sudo pacman -S picard`
 - **[Flatpak only]** If you wan't to be able to import music outside your home music folder ***and/or*** want to be able to launch Picard as above, see [Flatpak Permissions](https://github.com/Taiko2k/TauonMusicBox/wiki/Flatpak-Permissions)
 - Subpixel **font rendering** may not be active out the box, if you want subpixel rendering and are feeling adventurous, you can explore how to enable that here: [Font Rendering](https://github.com/Taiko2k/TauonMusicBox/wiki/Font-Rendering)
 - **[AUR only]** If you have CJK characters in your music collection, you may want to install the matching font for those: `sudo pacman -S noto-fonts-cjk`

## App config

 -  If you want to enable **Last.fm** scrobbling, you can authorize and enable in `MENU` > `Settings...` > `Accounts`      > `last.fm` and follow instructions from there.
 - If you want to see your last.fm friend love hearts, click `Get friend loves`. Note that this may take a long time and probably not recommended to do if you have many last.fm friends.
 -  If you want many artist thumbnails to be available, you may want to enter a Discogs access key in the accounts settings.
 - If you download music from the internet often, you may want to take a look at using the **download monitor** feature. See the `Extract archive on import` and `Monitor downloads` settings under the `Functions` tab of settings. 