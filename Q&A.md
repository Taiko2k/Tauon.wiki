**Q: Why did you create Tauon Music Box?**

Back when I was a Windows user, I had wanted to switch to GNU/Linux but there were no music players to my liking at the time, so I decided to make my own. It was a way to help me transition to Linux and also a project for fun where I could experiment with different ideas I had. Originally it was developed just for myself but eventually I considered it good enough I could share it with other people.

**Q: Is this app free?**

Yes it is! (Its GPLv3 licensed). But it would be great if you could consider becoming a supporter/sponsor if you find the app useful to you!

**Q: Are there downloads for Windows?**

There is a current BETA build for Windows. Check the discord server for details.

**Q: Can this application handle large music collections?**

Tauon Music Box is intended to work well with ***medium*** to large music libraries. However, if you have a *huge* number of tracks, you may notice longer load times and degraded UI performance in some elements such as search.

There's no hard limit to the number of tracks you can import, but to give a ballpark number, it should handle at least up to ~50k tracks comfortably.

**Q: Is this application lightweight?**

Depends on what you mean by that. The design goal has been to provide a smooth user experience. In terms of optimization of resource usage, this has not been as much of a priority as you may find with other projects. You can expect system RAM usage to be around 300MB with a medium sized music library, and VRAM usage to around 150MB.

**Q: Does Tauon Music Box respect my privacy?**

User privacy has been a design priority. See [Privacy and Network Access](https://github.com/Taiko2k/TauonMusicBox/wiki/Privacy-and-Network-Access).

**Q: Amazing. Are there any reasons I wouldn't want to use this player?**

Maybe? Here are some reasons I can think of.

 - You want a player that organises your music primarily on a library based paradigm. Tauon Music Box is playlist based.
 - You want an app that matches the visual style of your desktop environment. Tauon Music Box uses a custom user interface.
 - You want a player that handles importing millions of tracks.

**Q: What is the license?**

GPLv3+. 

**Q: What toolkit is this program using?**

It's using a custom GPU accelerated UI written in Python built upon SDL2 with dependency on Cairo/GTK.

**Q: Are HiDPI displays supported?**

Yes. See [HiDPI](https://github.com/Taiko2k/TauonMusicBox/wiki/HiDPI).

**Q: Can I run under Wayland?**

It should run fine under xwayland. As for native Wayland, support is dependent on SDL2's Wayland support which isn't yet enabled by default yet.

**Q: What audio backend does this application use? Does it use GStreamer?**

No. It uses its own built-in audio processing solution.

**Q: What audio outputs does it support?**

Linux: Only PulseAudio compatible sound servers are supported (inc PipeWire). 

By default, audio output is resampled to 48000hz 32bit.

**Q: How to I pronounce the name Tauon?**

Its intended to be pronounced *taw-on*. Not *2on* or *toron*. 

