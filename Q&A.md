**Q: Why did you create Tauon Music Box?**

Back when I was a Windows user, I had wanted to switch to GNU/Linux but there were no music players to my liking at the time, so I decided to make my own. It was a way to help me transition to Linux and also a project for fun where I could experiment with different ideas I had. Originally it was developed just for myself but eventually I considered it good enough I could share it with other people.

Thanks to peoples feedback and support I've steadily continued development ever since. I think Tauon is now something really awesome. I couldn't have made it this far without you!

**Q: Are there downloads for Windows?**

Windows is no longer supported. Mainly due do packaging and licensing issues, plus being time consuming, I'd rather give full priority to making the experience great on Linux.

**Q: Can this application handle large music collections?**

Tauon Music Box is intended to work well with ***medium*** to large music libraries. However, if you have a *huge* number of tracks, you may notice longer load times and degraded UI performance in some elements such as search.

There's no hard limit to the number of tracks you can import, but to give a ballpark number, it should handle at least up to ~50k tracks comfortably.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage to around 150MB.

Being on the slightly heavier side for CPU usage, this app may not be suitable for laptops where power saving is a concern. 

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority. See [Privacy and Network Access](https://github.com/Taiko2k/TauonMusicBox/wiki/Privacy-and-Network-Access)


**Q: Amazing. Are there any reasons I wouldn't want to use this player?**

Maybe? Here are some reasons I can think of.

 - You want minimal CPU and RAM usage. Tauon Music Box is a little on the high side and intended for desktop use.
 - You want a player that organises your music primarily on a library based paradigm. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.

**Q: What is the license?**

GPLv3+. 

**Q: What toolkit is this program using?**

It's using a custom GPU accelerated UI written in Python built upon SDL2 with dependency on Cairo/GObject.

**Q: Are HiDPI displays supported?**

By default, Tauon will apply a UI scale based on your xft-dpi setting. You can manually adjust the scale Tauon uses by going `MENU` > `Settings...` > `Window` and adjusting the slider. There may be various issues that need work.

> **Tip:** If album art tends to look too small, consider enabling the setting `Zoom album art to fit` under `Settings...` > `View`.

> **Tip:** If text in the tracklist seems vertically off-centre, consider tweaking the setting `Baseline offset` under `Settings...` > `Tracklist` to whatever looks visually best to you.

**Q: Can I run under Wayland?**

It should run fine under xwayland. As for native Wayland, support is dependent on SDL2's Wayland support which is currently too broken for general use.

**Q: What audio backend does this application use?**

There are currently two maintained backends, a **GStreamer** based backend and a built in backend named **PHAzOR**.

**Q: What happened to the BASS backend?**

It was removed in order to focus development toward a fully free out-of-box feature set.