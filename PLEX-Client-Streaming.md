> **Note**: This feature is currently poorly maintained and may be buggy or not work at all

> **Note**: This function is experimental. Your feedback on its performance is welcome.

> **Note**: This feature is currently only supported with the BASS backend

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

   For the server name, you can find this in the PLEX dashboard. By default it usually is the servers hostname.

3. Save and close the config file, then back in Tauon, click `Reload config file`

4. Click `MENU` > `Function` > `Import PLEX music` to import your collection to a new playlist.

 - This playlist will ***not*** auto synchronize. To update, simply delete the playlist and import again.