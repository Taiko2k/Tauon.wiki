:warning: Feature to be released in upcoming v6.0.0

## Overview

This feature allows for the importing, searching and playback control of Spotify music.

> **Note:** Controlling playback of tracks will only work with a Spotify **premium account**.

## Getting started tutorial

In order for Spotify features to function, you will need to setup access to the Spotify API and authorise the application with your account.

1. In Tauon Music Box, open the account settings under `MENU` > `Settings` > `Accounts` > `Spotify`.
2. In your web browser navigate here https://developer.spotify.com/dashboard/applications and log in.
3. Click `Create an App` and fill in the fields to proceed. (It doesn't matter too much what you put here)
4. Go to `Edit Settings`, and under `Redirect URIs` add the following: `http://localhost:7811/spotredir`. Then click `Save`.
5. Back in the dashboard page, copy the **Client ID** and **Client Secret** keys into the corresponding fields in Tauon Music Box.
6. Once both keys have been entered, click the `Authorise` button. You will be redirected to Spotify to log in.
7. If all went well, Spotify features should now be able to work. You can now click the **`Enable`** toggle next to the Spotify tab to toggle on Spotify specific features.

## What you can do

You can **paste** Spotify **album**, **artist** or **playlist** URL's by pressing <kbd>Ctrl</kbd> + <kbd>v</kbd>. This will import the album to the end of the current playlist in the case of album URL's, or create a new playlist in the case of artist and playlist URL's.

You can **Search** for albums and artists. To do so, type your search query (this will trigger the standard global search). Then, press <kbd>Tab</kbd> to switch from local search to Spotify search.

You can *monitor* active playback from a remote Spotify device by clicking `MENU` > `Start Spotify Remote`.

> **Tip**: If you want to **import** the remotely playing album, click the ***playback menu*** in the bottom panel and select `Copy Album URL`. Then right click in a playlist and click `Paste Spotify Album`.

See [here]() for more information.

## Limitations

Playback of actual audio must be handled by an external application. For this, you can use the official Spotify client or the Spotify web player. 

You could also use [Spotifyd](https://github.com/Spotifyd/spotifyd) for playback, though, you still need to select it as the target device in an official client per session.

Support for creating and editing Spotify playlists is not yet implemented.