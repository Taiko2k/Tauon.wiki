Discord Rich Presence allows you to show your currently playing track as your Discord game status.

> **AUR users:** Install AUR dependency `python-pypresence`. (Restart Tauon if running after installing)

To enable:

 - Go to `MENU` > `Settings...` > `Function` > Page `4` > and tick `Enable Discord Rich Presence`.

> **Note:** Status will only be displayed while a track is playing

# Flatpak

Ahh okay this can be a little bit of a pain to get working. There are three main scenarios depending on how we are mixing Flatpak and host apps.

## Flatpak-Tauon to Host-Discord

Grant needed permission using the following: 

 - `sudo flatpak override com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`
 - `flatpak override --user com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`

(You can just run the one for the install type you're using if you know what you're doing)

Then restart Tauon.

## Host-Tauon to Flatpak-Discord

You need to create a certain link. This link will be lost on reboot, but you can set up a service to make it permanent. See [Discord/Unsandboxed Applications](https://github.com/flathub/com.discordapp.Discord/wiki/Rich-Precense-(discord-rpc)#unsandboxed-applications) for details.

## Flatpak-Tauon to Flatpak-Discord

This *should* just work. If not see troubleshooting below

## Host-Tauon to Host-Discord

Flatpak isn't involved, should just work.

## Troubleshooting

Make sure Discord is running first, then open Tauon after.

If its still not working, try exit both apps, go to `/run/user` in your file browser. Do a search (include sub-folders) there for "discord" and delete anything with that in the name. Then start Discord, then start Tauon.

If its still not working, then who knows :shrug: 


# NixPkg

**Nixpkgs users:** [Override](https://nixos.org/guides/nix-pills/nixpkgs-overriding-packages.html) the tauon package like this
```nix
tauon.override { withDiscordRPC = true; }
```
