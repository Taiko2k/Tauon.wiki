
### Main Menu

| Entry | Details |
|--------------|---------|
| New&nbsp;Playlist       | Makes a new playlist. Will be given the title `New Playlist (n)` but you can change it. The name doesn't have to be unique. There are two names you can give that have special functions: <ul><li>`Downloads` will be the target of items imported by clicking the download indicator.</li><li>`Default` will be the target of items imported by using "Open With" from an external application.</li></ul> |
| Open&nbsp;Stream  | See [Inbound Streaming](https://github.com/Taiko2k/tauonmb/wiki/Inbound-Streaming). | 
| Export as CSV | Exports details from database to a CSV file in the data directory. Please note that this function may not be reliable and may not produce a valid CSV file.|
| Play&nbsp;History&nbsp;to&nbsp;New&nbsp;Playlist       | Creates a playlist of the playback history at the time of activation. Note that playback history is limited to approx 100 tracks.          |
| Reset Image Cache       | Useful if you add new artwork to a folder and want it to be displayed immediately without restarting the application.         |
| Remove Missing Tracks       | Every item in the database will be checked and removed if associated file cannot be found. |
| Mark Missing as Found | All greyed out tracks due to missing file will be un-greyed out. |
| Start Broadcast | See [Outbound Broadcasting](https://github.com/Taiko2k/tauonmb/wiki/Outbound-Broadcasting) |
| Scrobbling is Paused/Active | Use to temporarily stop scrobbling (This only shows if a scrobbler is enabled in settings) |
| Show Playing in Discord | (AUR release only) Use Discord Rich Presence to show your Discord friends what you're listening to. Will only be shown if Discord is running first when application is opened. |
| Exit | Closes the application. Same as pressing the X button. |

### Playlist Tab Menu

| Entry | Details |
|--------------|---------|
| Rename | Rename the title of the playlist. Type a name then click away to enter.
| Lock | This feature allows you to avoid accidentally deleting or sorting a playlist. Note that this does not prevent all forms of modification. You can still add tracks to a locked playlist. |
| Clear | Remove all tracks in playlist |
| Delete | Deletes the playlist. You can middle-mouse/wheel click a tab as a shortcut to delete. You can press <kbd>Ctrl</kbd> + <kbd>z</kbd> to undo this as long as the application remains open. |
| Sorted... | Creates a **new playlist** from the current with applied function. |
| Sort&nbsp;by&nbsp;Filepath | Sorts tracks **in-place** according to filepath alphabetically. Note that this *may* be different to the order they were imported. |
| Sort&nbsp;Year&nbsp;per&nbsp;Artist | Sorts each folder by release year by artist **in-place**. (So artists stay together and show their discography chronologically) |
| Rescan Folder | See [Basic Use Guide # Updating Tracks](https://github.com/Taiko2k/TauonMusicBox/wiki/Basic-Use-Guide#updating-tracks). |
| Paste | Copy tracks to end of this playlist. (From internal clipboard only) |
| Append Playing | Add the currently playing track to end of this playlist. |
| Export Playlist Stats | Creates a text file with various statistics such as play time per artist. |
| Transcode All | Applies the transcode function to all folders in playlist. [Transcoding](https://github.com/Taiko2k/tauonmb/wiki/Transcoding-for-PMP-DAP-Smartphone). |
| Rescan Tags | Reload metadata from files for all tracks in playlist. |
| Export XSFP | See [Export and Import Playlists](https://github.com/Taiko2k/tauonmb/wiki/Export-and-Import-Playlists)
| Toggle Breaks | Toggle whether to show folder titles for this playlist. |

### Track Menu

| Entry | Details |
|--------------|---------|
| Fix Mojibake | See [Fix Japanese Mojibake](https://github.com/Taiko2k/tauonmb/wiki/Japanese-Mojibake) |

### Picture Menu

| Entry | Details |
|--------------|---------|
| Purge Folder Embedded | Removes embedded image from all tracks in folder (Of tracks in current playlist) (Built in support for MP3 only. FLAC if `flac` package is installed). 
| Search Google for Image | Open a google image search of album. Note you can (*may be able to*) drag images from your browser directly to the album art display box to download them to the tracks associated folder automatically. (Tested using Firefox only) |   
