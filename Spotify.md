## Overview

This feature allows for the importing, searching and playback control of Spotify music.

> **Note:** Controlling playback of tracks will only work with a Spotify **premium account**.

## Setup

1. Create an app in the [Spotify developer dashboard](https://developer.spotify.com/dashboard/applications).
2. Edit the app settings adding the following **Redirect URL**: `http://localhost:7811/spotredir`. Make sure to scroll to the bottom and click **save**.
3. Copy the **Client ID**, then in Tauon Music Box; paste it under `MENU` > `Settings` > `Accounts` > `Spotify`.
2. In that same settings section of Tauon Music Box, click the `Authorise` button. You will be redirected to Spotify to log in.
3. Back in Tauon Music Box, click the **`Enable`** toggle next to the Spotify tab to toggle on the Spotify specific features.

## What you can do

You can **paste** Spotify **album**, **artist** or **playlist** URL's by pressing <kbd>Ctrl</kbd> + <kbd>v</kbd>. This will import the album to the end of the current playlist in the case of album URL's, or create a new playlist in the case of artist and playlist URL's.

You can **Search** for albums and artists. To do so, type your search query (this will trigger the standard global search). Then, press <kbd>Tab</kbd> to switch from local search to Spotify search.

 > **Note:** The search this uses provided by Spotify is kind of crap. You're better off searching using the official client/website.

You can *monitor* active playback from a remote Spotify device by clicking `MENU` > `Start Spotify Remote`.

> **Tip**: If you want to **import** the remotely playing album, scroll to the end of a playlist, right click in the empty area at the bottom and click `Add Playing Spotify Album`.

Also see [here](https://tauonmusicbox.rocks/spotify.html) for a more detailed guide.

## Limitations

 - Playback of actual audio must be handled by an external application. For this, you can use the official Spotify client, the Spotify web player or a 3rd party client like [Spotifyd](https://github.com/Spotifyd/spotifyd) (Though the official client gives more reliable performance with this feature).
 - Search doesn't generate particularly useful results, especially when searching using an album name. Try search for artist names only.

