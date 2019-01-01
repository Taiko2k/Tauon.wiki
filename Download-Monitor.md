<img src="https://user-images.githubusercontent.com/17271572/43353964-d9725eec-9296-11e8-9a77-3de33040c9de.jpg" hspace="0px" vspace="0px" width="250">

#### The download monitor allows you to quickly import your downloaded music.

Its mainly intended to work with Bandcamp downloads, but can work with other types of downloads too. It currently works with:

- [x] .zip archives
- [x] .rar archives (requires `unrar` to be installed) (todo: needs fixing on flatpak)
- [x] Folders

> **Warning**: This function automatically moves archives to system trash once extracted.

### To Enable

 - Go to `MENU` > `Settings` > `Function`.
 - Check the boxes for `Extract and trash archives on import` and `Monitor download folders`.

### To Use

 - Download an album to your home downloads folder `~/Downloads`.
 - In the top panel, next to the MENU button, the download indicator should appear. Click the indicator when a number appears next to it. (This number indicates the number of detected completed downloads ready to extract/import. It may take a few moments for it to detect the downloaded has completed)
 - The archive will be extracted, trashed, and the extracted files imported to the current playlist.
    > **Feature:** If you have a playlist named `Downloads`, it will always be switched to and used instead.

> **Tip**: If you want to dismiss the indicator, you can right click it and click `dismiss`

> **Note**: Only items in the base download directory are monitored. Sub-folders are not monitored.