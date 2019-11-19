
**Q: Are there downloads for Windows?**

Windows support is no longer maintained. The last release to support Windows was [v4.8.0](https://github.com/Taiko2k/TauonMusicBox/releases/tag/v4.8.0). Note that the appearance differs slightly as the Windows version uses Arial as the font.

**Q: Whats the point of enabling the BASS backend?**

Currently the following features require BASS:
  - Inbound Icecast/Shoutcast streams
  - Inbound network sources
  - Outbound broadcasting
  - Visualizers
  - Crossfades

Also BASS performs slightly better or worse in various situations/configurations.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage to around 150MB.

Being on the slightly heavier side for CPU usage, this app may not be suitable for laptops where power saving is a concern. 

**Q: Can this application handle large music collections?**

Tauon Music Box is intended to work well with ***medium*** to large music libraries. However, if you have a *huge* number of tracks, you may notice longer load times and degraded UI performance in some elements such as search.

There's no hard limit to the number of tracks you can import, but to give a ballpark number, it should handle at least up to ~50k tracks comfortably.

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority. See [Privacy and Network Access](https://github.com/Taiko2k/TauonMusicBox/wiki/Privacy-and-Network-Access)

**Q: Amazing. Are there any reasons I wouldn't want to use this player?**

Maybe? Here are some reasons I can think of.

 - You want minimal CPU and RAM usage. Tauon Music Box is a little on the high side and intended for desktop use.
 - You want a player that uses library based / automatic organization and filtering. Tauon Music Box is playlist based and doesn't offer all the features that a typical library based player might.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.
 - You demand 100% FOSS. Currently, Tauon Music Box includes BASS which is proprietary. There is a GStreamer back-end mode, however it currently lacks feature implementation.
 - You want sync functionality. Tauon Music Box currently has no built-in functionality for this.

**Q: What is the license?**

The source code and files written by me in this git repository are released under the GPLv3. However included BASS libraries in release packages are closed source / proprietary and cannot be freely distributed commercially. See http://www.un4seen.com/ for further details on BASS. The windows installer is released under CC BY-NC-ND 4.0.

**Q: What toolkit is this program using?**

It's using a custom hardware accelerated UI written in Python built upon SDL with dependency on Cairo/GObject.

**Q: Are HiDPI displays supported?**

You can try adjust the experimental `ui-scale` setting in Tauon's config file. Decimal values are accepted. This uses full native rendering without zooming.

**Q: Can I run under Wayland?**

Should run fine under xwayland. As for native Wayland, support is dependent on SDL2's Wayland support, which is still a little rough for daily use.