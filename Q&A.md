
**Q: Are there downloads for Windows?**

Support for Windows has been dropped entirely. The last version to support Windows was [v2.8.3](https://github.com/Taiko2k/tauonmb/releases/tag/v2.8.3). You can download the setup exe from that page if you wish to try Tauon on Windows, but be reminded that it is an old version.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimisation of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 250MB with a medium sized music library, and VRAM usage up to around 150MB.

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a major design priority.

A design decision has been to not include any telemetry or automatic update checking. Standard use of the application should not produce any network activity unless implicitly required by user action. 

User data stored locally may be sent out as required such as in the following:

- Enabling the 'Artist Info' UI panel sends the currently playing artist name to Last.fm
- Enabling Last.fm scrobbling and/or ListenBrainz sends metadata (track title, artist, album) of the currently playing track to respective websites.
- Selecting 'Fetch Lyrics' sends track metadata (Track title, artist) to LyricWiki
- Activating 'Start Broadcast' listens and accepts network connections to stream audio
- Activating web server listens and accepts network connections to serve metadata and image files from imported folders. Allows limited playback control and serves playlist information.

**Q: Is gapless playback supported?**

Not exactly. Cross-fades are used by default, so generally transitions should be smooth, but tracks will overlap. Turning crossfade off will produce an audible gap between tracks in some cases.

However, if you rip and import a CD as a single file plus `.CUE` sheet; true gapless playback should work perfectly in this case. 

**Q: What is the license?**

The source code and files written by me in this git repository are released under the GPLv3. However included BASS libraries in packages are closed source / proprietary and cannot be freely used for commercial purposes. See http://www.un4seen.com/ for further details on BASS.

**Q: What toolkit is this program using?**

It's using a custom hardware accelerated UI written in Python built upon SDL with dependency on pyGObject.

**Q: Is there a light/white coloured theme?**

Not at this time.

**Q: Can I make my own colour theme?**

There is a folder in the program files called `theme/` which contains files containing colour values. Try duplicating one of these and play around with the values. 

Unfortunately this format is in need of cleaning up, some values have no effect or are mislabeled, and some UI elements are not customisable here yet. So theme files may not be forward compatible once this is fixed. 

If you think you have a good one, feel free to suggest it for official bundling.