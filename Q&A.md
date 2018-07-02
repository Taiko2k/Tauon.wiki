**Q: Is the application lightweight?**

Depends on what you mean by that. A design goal of Tauon Music Box to provide a smooth user experience. In terms of optimisation of resource usage, this is not as much of a priority as you may find with other projects. You can expect ram usage to be around 300MB with a medium to large music library.

**Q: Is gapless playback supported?**

No. Cross-fades are always used. Some improvement is needed in the transitioning code but you shouldn't notice any issue in most cases so this isn't a priority. However, if you rip and import an album as a single file plus .CUE sheet; gapless playback should work perfectly in this case. 

**Q: What is the license situation?**

The source code and files written by me in this git repository are released under the GPLv3. However included BASS libraries in packages are closed source / proprietary and cannot be used for commercial purposes.

**Q: What toolkit is this program using?**

It's using a custom hardware accelerated UI written in Python and built upon SDL with dependency on GObject