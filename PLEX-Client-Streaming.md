> **Note**: This function is experimental. Your feedback on its performance is welcome.

> **Note**: This feature is currently only supported with the BASS backend

This feature allows you to import music from a PLEX server to a playlist in Tauon Music Box.

### How to enable:

> **AUR** users: Install python-plexapi to enable

1. Make sure you have a PLEX server running and accessible
2. Open `config.txt`. You can find this by going `MENU` > `Function` > `Open Config File`. Fill the following three fields:

   >plex-username=

   >plex-password=

   >plex-servname=

    For the server name, you can find this in the PLEX dashboard. By default it usually is the servers hostname.

3. Restart Tauon Music Box if open

4. Click `MENU` > `Function` > `Import PLEX music` to import your collection to a new playlist.

 - This playlist will not auto synchronize. To update, simply delete the playlist and import again.