This feature allows you to import music from a PLEX server to a playlist in Tauon Music Box.

### How to enable:

> **AUR** users: Install python-plexapi to enable

1. Make sure you have a PLEX server running and accessible
2. Edit the config file with your account details by going `MENU` > `Function` > `Open Config File`. Fill the following three fields:

   ```
   [plex_account]
   plex-username = ""
   plex-password = ""
   plex-servername = ""
   ```

3. Save and close the config file, then back in Tauon, click `Reload config file`

4. Click `Function` > `Import PLEX music` to import your collection to a new playlist.

> **Note:** This playlist will ***not*** auto synchronize. To update, simply delete the playlist and import again.