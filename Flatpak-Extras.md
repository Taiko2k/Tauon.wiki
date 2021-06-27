Flatpak is super cool, but to get the most out of a Flatpak install of Tauon, you may need to run some commands. Thanks for bearing with me!

This page will assume you already have the Tauon Flatpak installed.

## First step: Determine if installed as USER or SYSTEM

Okay before we run any commands we need to check if the app was installed as USER or SYSTEM since commands on this page are for a USER type installation. If yours is SYSTEM, then omit the `--user` flag and run as `sudo`.

To check, run `flatpak list`, then check the **Installation** column for Tauon Music Box.

## Grant file access to external drive

By default, file access is only granted for *xdg-music* and *xdg-downloads*, for any other location such as music from another drive mounted elsewhere, you'll need to grant explicit permission:

Run: `flatpak override --user com.github.taiko2k.tauonmb --filesystem=/mnt/mymusic/` where */mnt/mymusic/* is the path to your music collection. 