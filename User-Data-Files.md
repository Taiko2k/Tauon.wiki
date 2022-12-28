## User data files

You can open the data folder by going "MENU" > "Settings..." > "Function" > "Open data folder"

 - `state.p` Contains playlists, track database information and settings. Delete both `state.p` and `state.p.backup` to reset player.

 - `star.p` Contains track play time and love information independent of the main database. See [Keeping track of playcounts](https://github.com/Taiko2k/tauonmb/wiki/Keeping-track-of-playcounts).

> **Tip:** If you want to backup or move installation, you can copy this user data folder. If you only care about keeping playcounts/loves/ratings, you only need to keep `star.p`.

## Resetting the application

First you need to locate the user data folder. You can use the "Open data folder" as described above. If that's not working, here are some common paths:


| Platform  | Path |
| ------------- | ------------- |
| Linux AUR | `/home/<user>/.local/share/TauonMusicBox` |
| Flatpak  | `/home/<user>/.var/app/com.github.taiko2k.tauonmb/data/TauonMusicBox`  |
| Linux Git | `./user-data` |
| Windows | `C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\TauonMusicBox` |

### Partial reset

Delete both the files `state.p` and `state.p.backup` and optionally `tauon.conf` (while app is closed). This will delete all playlists and reset most settings, but keep track loves, play-counts and ratings.

### Full reset

Delete all the files and folders in this folder (while app is closed). All related player data will be lost unless backed up.