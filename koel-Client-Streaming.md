> **Note**: Added in v5.0.0. This function is experimental. Your feedback on its performance is welcome.

> **Note**: This feature is currently only supported with the BASS backend

This feature allows you to import music from a koel server to a playlist in Tauon Music Box.

### How to enable:

1. Make sure you have a koel server running that is accessible.
2. Edit the config file with your account details by going `MENU` > `Function` > `Open Config File`. Fill the following three fields:

   ```
   [koel_account]
   koel-username = ""
   koel-password = ""
   koel-server-url = ""
   ```

3. Save and close the config file, then back in Tauon, click `Reload config file`

4. Click `MENU` > `Function` > `Import KOEL music` to import your collection to a new playlist.

 - This playlist will ***not*** auto synchronize. To update, simply delete the playlist and import again.