**Q: My music isn't detected any more! (Its in `/run` or `/mnt` and I'm using Flatpak)**

Its unfortunate that Flatpak is designed to inconvenience the user in this way. You can work around this "*feature*" by using the instructions here: https://github.com/Taiko2k/Tauon/wiki/Flatpak-Extra-Steps

**Q: I'm using Flatpak with NVIDIA and the window just shows an empty border on launch**

Try run `flatpak update`.

**Q: I tried installing/updating the Flatpak but it gives error "Aborted due to failure..."**

Try run: `sudo flatpak repair && flatpak repair --user && flatpak update`

**Q: I'm using an AUR installation and it broke after a big system update**

In the event of a major `python` update, all python AUR packages need to be rebuilt. You can see which packages need to be rebuild by, as guide, using a command like this `pacman -Qoq /usr/lib/python3.9` (replace 3.9 with the last version that was upgraded from).

**Q: I added new items to my home music folder, but they didn't then immediately show up in Tauon, why?**

Tauon doesn't have background scanning. You need to either manually import items, or use the "Rescan Folders" function from a playlist tab context menu.

**Q: Some of my albums don't have album art!**

It *should* be detected if you have them. If you don't have thee it's up to you to manage your library and provide them. For convenience, while playing a particular album you can right click the album art viewport in the right side panel and select "Quick fetch cover art".

**Q: Some of the thumbnails in the gallery aren't showing the correct cover image, how to I change it?**

Right click the thumbnail, choose "Image...", then choose "Next".
