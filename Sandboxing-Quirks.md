| Feature | Flatpak | Snap |
|--------|---|---------|
| **Read File** | ~/Music and ~/Downloads by default. Others require [override](Flatpak-Permissions). | Home files. Removable media if granted during install, or manually with `snap connect tauon:removable-media` |  |
| **Launch Command** (e.g. Tag Editor) | None by default. Any host app with permission [override](Flatpak-Permissions). | Included old version of Picard only. | 
| **Open Folder** |  | Asks for confirmation each time. |
| **Audio Output** | PulseAudio only. | PulseAudio Only. BASS only working with Ubuntu.  |
| **Discord RP** | Works with Flatpak Discord. With host Discord requires [command](Flatpak-Permissions). | Unavailable. | 


## Snap Troubleshooting

**The cursor theme is weird.**  
This is a limitation of snap.

**The text is all boxes.**  
Try run: 
  > sudo rm /var/cache/fontconfig/*  
  > rm ~/.cache/fontconfig/*