Discord Rich Presence allows you to show your currently playing track as your Discord game status.

> **AUR users:** Install AUR dependency `python-lynxpresence` (previously, and hopefully in the future, `python-pypresence`). (Restart Tauon if running after installing)

To enable:

 - Go to `MENU` > `Settings...` > `Function` > Page `4` > and tick `Enable Discord Rich Presence`.

> **Note:** Status will only be displayed while a track is playing

# Flatpak

### Flatpak-Tauon to Host-Discord

Make sure Discord is started before Tauon.

### Flatpak-Tauon to Flatpak-Discord

Make sure Discord is started before Tauon.

### Host-Tauon to Flatpak-Discord

You need to create a certain link. This link will be lost on reboot, but you can set up a service to make it permanent. See [Discord/Unsandboxed Applications](https://github.com/flathub/com.discordapp.Discord/wiki/Rich-Precense-(discord-rpc)#unsandboxed-applications) for details.


### Host-Tauon to Host-Discord

Flatpak isn't involved, should just work.


# NixPkg

**Nixpkgs users:** [Override](https://nixos.org/guides/nix-pills/nixpkgs-overriding-packages.html) the tauon package like this
```nix
tauon.override { withDiscordRPC = true; }
```
