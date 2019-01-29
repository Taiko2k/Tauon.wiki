#### To begin: 

 - From player top bar click MENU and select `Start Broadcast` 

You should then see a blue highlight that shows the currently streaming track. 

You can then right click a track and select `Broadcast This` to stream a track immediately.

#### Details:

The raw stream can be reached on http://localhost:8000 (On some systems you may need to enter http://0.0.0.0:8000 for loop-back)

> **Hint:** You can connect by opening the link in a media player or web browser (Some web browsers don't handle restarting the stream well, try refresh the page a few times if it gets stuck).

Title and Album art is available at http://localhost:7590/radio/  provided you have enabled the web server option

> __Note__: The codec used is OGG.

> __Note__: Modifying the number of tracks in playlist that appear ***before*** the broadcast marker will impact the broadcast position. (So avoid doing this while a broadcast is active. You can still safely add tracks ***after*** the broadcasting track.)

> **Troubleshooting:** Make sure port 8000 isn't already in use by another application.

> **Hint:** In order for stream to be accessible from outside internet; Ports **8000** (for audio) and optionally **7590** (For album art page) need to be open.
