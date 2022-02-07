:information_source: Added in v7.1.0

This feature allows you to stream music to a Chromecast.

This feature currently has some limitations as it leverages the existing **Radio Broadcast** feature.

Prerequisite:

 - Have an active Chromecast on the same network.
 - **[Non Flatpak users]** Have installed the optional package AUR: `python-pychromecast` PIP: `pychromecast`.

How to use:
   1. Go to MENU > Settings > Function (page 1) and enable the setting "Ready Broadcaster"
   1. Go to MENU > Settings > Function (page 2) and enable the setting "Chromecast this"
   2. Right click a track and click "Chromecast This"
   3. Wait a moment, then select your chromecast name from the presented menu.
   4. Wait up to ~40 seconds for audio to start playing on TV.
   5. To stop: Select MENU > Stop Broadcast.

A future re-implementation of this feature may provide a better experience. Feel free to let me know if you're interested in that.