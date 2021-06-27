Flatpak is super cool, but to get the most out of a Flatpak install of Tauon, you may need to run some commands. Thanks for bearing with me!

This page will assume you already have the Tauon Flatpak installed.

Topics covered:

 - Granting file access
 - Additional codec support
 - Launching Picard
 - Discord Rich Presence

## First step: Determine if installed as USER or SYSTEM

Okay before we run any commands we need to check if the app was installed as USER or SYSTEM since commands on this page are for a USER type installation. If yours is SYSTEM, then omit the `--user` flag and run as `sudo`.

To check, run `flatpak list`, then check the **Installation** column for Tauon Music Box.

## Granting file access

By default, file access is only granted for *xdg-music* and *xdg-downloads*, for any other location such as music from another drive mounted elsewhere, you'll need to grant explicit permission:

Run: `flatpak override --user com.github.taiko2k.tauonmb --filesystem=/mnt/mymusic/` where */mnt/mymusic/* is the path to your music collection. 

## Additional Codecs

Some *less free* codecs are excluded from a default install. For maximum codec support (such as `.wma` and `.ape`), you can manually install an extension:

`flatpak install --user flathub org.freedesktop.Platform.ffmpeg-full//20.08`

## Edit with Picard (Or tag editor of your choice):

In order to be able to use the *Edit with Tag Editor* feature, Tauon needs to be able to run commands on your host system, for this you'll need to grant ***full sandbox escape***. To do so, run:

`flatpak override --user com.github.taiko2k.tauonmb --talk-name=org.freedesktop.Flatpak`

Note that only ***host*** installed editors will work. An editor installed using Flatpak will not be detected.

## Discord Rich Presence

#### Flatpak Tauon to non-Flatpack Discord:  
`flatpak override --user com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`

> **Note**: You may need to have Tauon running *before* Discord for RP to work, or vice-versa.

#### Non-Flatpak Tauon to Flatpak Discord:

 `ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-0`

> **Note**: Effect may be lost on system reboot. Run before starting Tauon.

#### Flatpak Tauon to Flatpak Discord

No special configuration should be necessary.

## To revert permissions

If you later want to revert to the default permissions, run:  
`flatpak override -user com.github.taiko2k.tauonmb --reset`