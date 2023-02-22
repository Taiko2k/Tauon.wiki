**Q: Is this app free?**

Yes it is! (Its GPLv3 licensed). If you like this app, make sure to give it a star here on Github!

**Q: Are there downloads for Windows?**

Yes. See the [Releases](https://github.com/Taiko2k/TauonMusicBox/releases) page.

**Q: Can this application handle large music collections?**

Tauon Music Box is intended to work well with ***medium*** to large music libraries. However, if you have a *huge* number of tracks, you may notice longer load times and degraded UI performance in some elements such as search.

There's no hard limit to the number of tracks you can import, but to give a ballpark number, it should handle at least up to ~50k tracks comfortably.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage to around 150MB.

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority. There should be no background network access except for features that require it within scope.

**Q: Amazing. Are there any reasons I wouldn't want to use this player?**

Maybe? Here are some reasons I can think of.

 - You want a player that organises your music primarily on a library based paradigm. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.
 - You want a player that handles importing millions of tracks.
 - You want a player that's ultra stable. Tauon can crash, maybe.

**Q: What is the license?**

GPLv3+. 

**Q: What toolkit is this program using?**

It's using a custom GPU accelerated UI written in Python built upon SDL2 with dependency on Cairo/GTK.

**Q: What audio framework does this application use? Does it use GStreamer?**

No. It uses its own built-in audio processing solution, with miniaudio for output.

**Q: Are HiDPI displays supported?**

Yes. The entire UI is capable of fractional scaling. See [HiDPI](https://github.com/Taiko2k/TauonMusicBox/wiki/HiDPI). Though there are known bugs when using multiple monitors with mixed DPI.

**Q: Can I run under Wayland?**

Yes, Wayland support is enabled by default.

**Q: What audio output servers does it support?**

Linux: PipeWire via pipewire-pulse. 

Windows: WASAPI

**Q: How to I pronounce the name Tauon?**

Its intended to be pronounced *taw-on*. Not *2on* or *toron*. 

**Q: I'm thinking of setting up a music server, which one is best, Plex? Airsonic? Jellyfin?**

Tauon currently has most feature completeness with Jellyfin.

**Q: Are any other platforms supported?**

There are provisions for running on BSD and macOS, but no official packages are provided for these platforms.

**Q: Why do other music players lag and chug but Tauon is dreamy smooth despite being written in Python of all things?**

:wink: 
