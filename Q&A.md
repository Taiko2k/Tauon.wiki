
**Q: Are there downloads for Windows?**

See releases tab for latest installer. Note that quality assurance and support is primarily focused on the Linux version. Appearance differs slightly as the Windows version uses Arial as the font.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage to around 150MB.

Being on the slightly heavier side for CPU usage, this app may not be suitable for laptops where power saving is a concern. 

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority.

Standard use of the application should not produce any network activity unless required by user action. 

User data stored locally may be sent out as required such as in the following cases:

- Enabling the **'Artist Info'** UI panel sends the actively playing artist name to last.fm and fanart.tv
- Enabling the **'Artist list panel'** sends any/all artist names in current playlist to last.fm and fanart.tv
- Enabling Last.fm scrobbling and/or ListenBrainz sends metadata (track title, artist, album) of the currently playing track to respective websites.
- Selecting 'Search Lyrics' sends track metadata (Track title, artist) to any enabled source websites.
  > Note that in using Apiseeds, since the default key is from my (Taiko2k's) account, it may be possible for me to see your IP and what you searched, as the website displays information about last access.
- Activating 'Start Broadcast' listens and accepts network connections to stream audio.
- Activating metadata page starts a web server and listens and accepts network connections to serve metadata and image files in folder of the broadcasting track.

> Remember that 3rd party websites may log usage. (When using features that use 3rd party services)

**Q: Amazing. Are there any reasons I wouldn't want to use this player?**

Maybe? Here are some reasons I can think of.

 - You want minimal CPU and RAM usage. Tauon Music Box is a little on the high side and intended for desktop use.
 - You want a player that uses library based / automatic organization and filtering. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.
 - You demand 100% FOSS. Currently, Tauon Music Box includes BASS which is proprietary. There is a GStreamer back-end mode, however it lacks feature implementation in comparison.
 - You want sync functionality or automatic updating. Tauon Music Box currently has no built-in functionality for these.

**Q: What is the license?**

The source code and files written by me in this git repository are released under the GPLv3. However included BASS libraries in release packages are closed source / proprietary and cannot be freely distributed commercially. See http://www.un4seen.com/ for further details on BASS. The windows installer is released under CC BY-NC-ND 4.0.

**Q: What toolkit is this program using?**

It's using a custom hardware accelerated UI written in Python built upon SDL with dependency on pyGObject.