### Overview

This feature creates an HTTP audio stream that broadcasts music in the background. 

> **Note**: This feature is currently only supported with the BASS back-end. You can switch back-ends in the `Audio` tab in `MENU` > `Settings...`.

Starting a broadcast creates a separate 'playback head' that works asynchronously so music played locally will be unaffected.
  
> **Tip**: This allows you to operate like a DJ might, by allowing you to sample music before adding it to the stream.

### Getting started
1. ***(Optional)*** Enable `Serve broadcast landing page` setting under `Settings` > `Functions`. This provides a landing page for listeners at http://localhost:7590/radio/ which servers a web player and information about the current track including album art, progress of current track and lyrics.

2. Create/navigate to a playlist of tracks you wish to stream.

3. From player top panel click MENU and select `Start Broadcast` to begin the broadcast.
    > **Tip**: You should then see a blue highlight that shows the currently streaming track.

    > **Tip**: The raw stream can be reached on http://localhost:8000 (On some systems you may need to enter http://0.0.0.0:8000 for loop-back)

4. Right click a track and select `Broadcast This` to stream a track immediately. (Stream will then continue from that location in the playlist).

### Additional notes

> __Note__: The codec used is OGG.

> __Note__: Modifying the number of tracks in playlist that appear ***before*** the broadcast marker will impact the broadcast position. (So avoid doing this while a broadcast is active. You can still safely add tracks ***after*** the broadcasting track.)

> **Troubleshooting:** Make sure port 8000 isn't already in use by another application.

> **Hint:** In order for stream to be accessible from outside internet; Ports **8000** (for audio) and optionally **7590** (For landing page) need to be open.
