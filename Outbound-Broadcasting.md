### Outbound Streaming / Broadcasting

To begin: 

 - From player top bar click **MENU** and select **'Start Broadcast'**. 

You should then see a blue highlight that shows the currently streaming track. You can right click a track and select **'Broadcast This'** to stream a track immediately.

The raw stream can be reached at http://localhost:8000. 

> **Hint:** You can connect by opening the link in a media player or web browser (tends to be a little bit unreliable with some browsers, try refreshing the page if playback stalls).

Title and Album art is avaliable at http://localhost:7590/radio/  provided you have enabled the web server option (Restart required when enabling)

> __Note__: The codec used is OGG. Bit-rate can be set in 'config.txt'. Higher bit-rates may help reduce latency. Lower bit-rates will conserve bandwidth at cost of audio quality.

> __Note__: Modifying the number of tracks in playlist that appear before the broadcast marker will impact the broadcast position.

> **Troubleshooting:** Make sure port 8000 isn't already in use by another application.

> **Hint:** In order for stream to be accessible from outside internet; Ports 8000 (for audio) and 7590 (For album art page) need to be open.
