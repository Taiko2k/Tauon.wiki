This feature allows you to import and stream music from a Subsonic API compatible server to a playlist in Tauon Music Box.


Potential compatible servers:

 - Subsonic (non-free)
 - Madsonic (non-free)
 - Airsonic
 - Ampache
 - Supysonic

### How to enable:

1. Make sure you have a server running and accessible
2. Edit the config file with your account details by going `MENU` > `Function` > `Open Config File`. Fill the following three fields:

   ```
   [subsonic_account]
   subsonic-username = ""
   subsonic-password = ""
   subsonic-server-url = ""
   ```

3. Save and close the config file, then back in Tauon, click `Reload config file`

4. Click `Function` > `Import SUBSONIC music` to import your collection to a new playlist.

> **Note:** This playlist will ***not*** auto synchronize. To update, simply delete the playlist and import again.

> **Note:** Server side playlists are currently not supported.

> **Note:** Multiple simultaneous source servers are not supported. If you switch or reset your server, you must remove all existing subsonic playlists in Tauon before importing again.