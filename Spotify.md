## Overview

This feature allows for the importing, searching and playback control of Spotify music.

> **Note:** Controlling playback of tracks will only work with a Spotify **premium account**.

## Setup tutorial

In order for Spotify features to function, you will need to setup access to the Spotify API and authorise the application with your account.

> **Note:** You'll be responsible for the applications interaction with the Spotify platform.

1. In Tauon Music Box, open the account settings under `MENU` > `Settings` > `Accounts` > `Spotify`.
2. In your web browser navigate to the [Spotify developer dashboard](https://developer.spotify.com/dashboard/applications) and log in.
3. Click `Create an App` and fill in the fields to proceed.
4. Go to `Edit Settings`, and under `Redirect URIs` add the following: `http://localhost:7811/spotredir`. Then click `Save`.
5. Back in the dashboard page, copy the **Client ID** and **Client Secret** keys into the corresponding fields in Tauon Music Box.
6. Once both keys have been entered, click the `Authorise` button. You will be redirected to Spotify to log in.
7. Finally, click the **`Enable`** toggle next to the Spotify tab to toggle on the Spotify specific features.

## What you can do

You can **paste** Spotify **album**, **artist** or **playlist** URL's by pressing <kbd>Ctrl</kbd> + <kbd>v</kbd>. This will import the album to the end of the current playlist in the case of album URL's, or create a new playlist in the case of artist and playlist URL's.

You can **Search** for albums and artists. To do so, type your search query (this will trigger the standard global search). Then, press <kbd>Tab</kbd> to switch from local search to Spotify search.

You can *monitor* active playback from a remote Spotify device by clicking `MENU` > `Start Spotify Remote`.

> **Tip**: If you want to **import** the remotely playing album, scroll to the end of a playlist, right click in the empty area at the bottom and click `Add Playing Spotify Album`.

Also see [here](https://tauonmusicbox.rocks/spotify.html) for a more detailed guide.

## Limitations

 - Playback of actual audio must be handled by an external application. For this, you can use the official Spotify client, the Spotify web player or a 3rd party client like [Spotifyd](https://github.com/Spotifyd/spotifyd).
 - Search is unreliable when searching using an album name. Try search for artist names only.

## Spotifyd notes

 - Make sure to setup a Spodifyd configuration so Tauon can connect directly without Spotifyd needing to be selecting as a "Spotify Connect device". See Spotifyd [readme](https://github.com/Spotifyd/spotifyd/blob/master/README.md) for details.

 > **Note:** In my testing, there was a bug with Spotifyd config loading in that strings must not be encased with quotes, contrary to TOML spec. This bug may be fixed by the time you read this. 

 > **Note:** In my testing, using Spotifyd was slightly less responsive than using the desktop/web client. E.g. With, starting tracks, seeking