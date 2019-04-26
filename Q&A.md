
**Q: Are there downloads for Windows?**

See releases tab for latest installer. Note that quality assurance and support is primarily focused on the Linux version.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage up to around 150MB.

Being on the heavier side for CPU usage, this may not be suitable for laptops where power saving is a concern. 

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority.

Standard use of the application should not produce any network activity unless required by user action. 

User data stored locally may be sent out as required such as in the following cases:

- Enabling the 'Artist Info' UI panel sends the currently playing artist name to Last.fm
- Enabling the 'Artist list panel' sends any/all artist names in current playlist to Last.fm
- Enabling Last.fm scrobbling and/or ListenBrainz sends metadata (track title, artist, album) of the currently playing track to respective websites.
- Selecting 'Fetch Lyrics' sends track metadata (Track title, artist) to LyricWiki
- Activating 'Start Broadcast' listens and accepts network connections to stream audio
- Activating metadata page starts a web server and listens and accepts network connections to serve metadata and image files in folder of the broadcasting track.

**Q: Amazing. Is there any reason I wouldn't want to use this player?**

Here are some reasons I can think of.

 - You want minimal CPU usage. Tauon Music Box is a little on the high side.
 - You want a player that uses library based / automatic organization. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.
 - You demand 100% open source. Tauon Music Box uses BASS which is proprietary. There is a GStreamer backend mode, however it currently needs some work and lacks feature implementation.
 - You need sync functionality. I have no interest in Apple iPod/iPhone support and I don't plan on implementing MTP support.


**Q: What is the license?**

The source code and files written by me in this git repository are released under the GPLv3. However included BASS libraries in packages are closed source / proprietary and cannot be freely distributed commercially. See http://www.un4seen.com/ for further details on BASS. The windows installer is released under CC BY-NC-ND 4.0.

**Q: What toolkit is this program using?**

It's using a custom hardware accelerated UI written in Python built upon SDL with dependency on pyGObject.