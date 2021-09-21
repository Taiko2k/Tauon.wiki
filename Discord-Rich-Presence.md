> **AUR users:** Install AUR dependency `python-pypresence`. (Restart Tauon if running after installing)

> **Snap users:** Sorry, this feature is not available with Snap.

> **Flatpak users:** If you mix Flatpak and non-Flatpak versions of Tauon and Discord, see details [here](https://github.com/Taiko2k/TauonMusicBox/wiki/Flatpak-Permissions#discord-rp).

> **Nixpkgs users:** [Override](https://nixos.org/guides/nix-pills/nixpkgs-overriding-packages.html) the tauon package like this
```nix
tauon.override { withDiscordRPC = true; }
```
This feature allows you to show your playing track info as your discord game status. You will need a running discord desktop client.

To enable:

 - Go to `MENU` > `Settings...` > `Function` > Page `2` > and tick `Enable Discord Rich Presence`.

> **Note:** Status will only be displayed while a track is playing


