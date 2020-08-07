
**Q: Are there downloads for Windows?**

You can download an experimental installer here [v5.5.5-6](https://github.com/Taiko2k/TauonMusicBox/releases/download/v5.5.3/tauon-setup64-v5.5.5-testing-6.exe). I no longer have the time to fully maintain and give proper QA for the Windows version, so this may not be updated often and should be regarded as testing quality.

    Known issues:
     - Issues with font rendering
     - Window maximize not working
     - Other possible quality issues

**Q: Whats the point of enabling the BASS backend?**

Currently the following features require BASS:

  - Outbound broadcasting
  - Visualizers
  - Crossfades
  - Radio recording

The BASS backend performs better generally. Your experience may vary.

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
 - You want a player that organises your music primarily on a library based paradigm. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.

**Q: What is the license?**

GPLv3. 

The BASS add-on is closed source / proprietary and cannot be freely distributed commercially. See http://www.un4seen.com/ for further details on BASS.

**Q: What toolkit is this program using?**

It's using a custom GPU accelerated UI written in Python built upon SDL2 with dependency on Cairo/GObject.

**Q: Are HiDPI displays supported?**

By default, Tauon will apply a UI scale based on your xft-dpi setting. You can manually adjust the scale by going `MENU` > `Settings...` > `Window` and adjusting the slider. This uses full native rendering without zooming. There may be various issues that need work.

If album art tends to look too small, consider enabling the setting `Zoom album art to fit` under `Settings...` > `View`.

If text in the tracklist seems vertically off-centre, consider tweaking the setting `Baseline offset` under `Settings...` > `Tracklist` to whatever looks visually best to you.

**Q: Can I run under Wayland?**

Should run fine under xwayland. As for native Wayland, support is dependent on SDL2's Wayland support which is currently too broken for general use.