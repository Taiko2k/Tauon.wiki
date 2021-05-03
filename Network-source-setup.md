You can import tracks from your [**PLEX**](https://www.plex.tv/), [**koel**](https://koel.dev/), [**Jellyfin**](https://jellyfin.org/) or **Subsonic** compatible server such as [Airsonic](https://airsonic.github.io/) or [Navidrome](https://github.com/deluan/navidrome). (Funkwhale not supported).

## To connect Tauon to your server:

1. Make sure your server is setup, running and accessible.
2. In Tauon, to go `MENU` > `Settings` > `Accounts` and click the tab button for your server type.
3. Fill the relevant fields with your account information. Then click the `Import music to playlist` button.

> **Note:** This playlist will **not** auto synchronize. To update, right click the playlist tab and click `Regenerate`.

> **Note:** Server side playlists are currently not supported.

> **Airsonic + Last.fm Note:** If last.fm is enabled on both the Airsonic server and Tauon, you'll get double scrobbles. In this scenario, make sure to disable one or the other's last.fm scrobbling.

> **Audio note**: The different audio backends in Tauon may perform better or worse depending on the particular server and configuration. If you encounter issues with audio, such as not being able to seek, try switching the backend to see if the other behaves better. (You can switch by going `MENU` > `Setting...` > `Audio` and choosing `PHAzOR` or `GStreamer`) 

> **Warning:** Having multiple source servers of the same type is **not** supported. If you switch or reset your server, you **must** remove all existing playlists containing tracks from that server type. To be sure all network type tracks have been removed, you can go `MENU` > `Database...` > `Remove Network Tracks`.

> **AUR users:** For PLEX, install python-plexapi package from AUR.


> **Tip:** You can connect to your **Nextcloud** using the Subsonic API via [Nextcloud Music](https://github.com/owncloud/music).
