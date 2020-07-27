## Notes about features

| Feature | Flatpak | Snap |
|--------|---|---------|
| **File access** | `~/Music` and `~/Downloads` by default. Others require [override](Flatpak-Permissions). | Home directories by default. Removable media access can be enabled from the **software center**.  |  |
| **Launch external app** (e.g. Tag editor) | Unavailable by default. Any non-Flatpak app with [override](Flatpak-Permissions). | Unavailable. | 
| **Open folder** |  | Asks for confirmation each time. |
| **Audio output** | PulseAudio only. | PulseAudio only. BASS only working with Ubuntu.  |
| **Discord RP** | Works with Flatpak Discord. With host Discord requires [command](Flatpak-Permissions). | Unavailable. | 
| **Spotify control** | | Cannot automatically launch Spotify desktop client. |
| **Other notes** | | **Warning:** Uninstalling the Snap will delete all related user data.

A blank cell in the above table implies the feature should work as expected.

The AUR version does not use sandboxing so has all features enabled (provided optional dependencies are installed).

## Snap Troubleshooting

**It gets stuck at the loading screen.**  
Try wait a little while.

**The cursor theme is weird.**  
This is a limitation of snap.

**The text is all boxes.**  
Try run: 
  > sudo rm /var/cache/fontconfig/*  
  > rm ~/.cache/fontconfig/*