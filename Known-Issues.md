

High Priority:

- Genre field shows last field instead of genre

Medium Priority:



Low Priority:

- Download indicator stalls when scanning archives that do not contain music (?)
- Can't load older versions of APE, WV tags
- Text fields overrun and don't truncate to their box
- CUE sheets representing files greater than 99 minutes import with incorrect times
- Some changes since last start may be lost if player crashes or is closed unexpectedly
- Tracks not in a bottom level folder may not be sorted together when using 'standard sort'
- ~~**[Flatpak]** Unrar is not detected~~
- "Folder" and "Album" terminology is used interchangeably and may be confusing
- Scale factor does not affect album art
- Some icons are missing on higher scaling settings
- ~~Search text highlight doesn't cover height of text~~
- ~~Show current sometimes does not jump view if item just out of view~~

Blocked:

 - **[Flatpak]** Picard spontaneously closes (Gnome bug?) (fixed?)
 - **[Arch Linux]** IME input is non-functional https://bugs.archlinux.org/task/59260?project=1&string=sdl2 
 - Clicking to focus window sometimes does not register a click (SDL bug?)
 - Possible pop's and crackles in audio for a short duration after first starting player (Bass bug? Pulseaudio bug?)
 - **[Wayland native]** Cursor size does not match system size (SDL bug)

Hard:

 - Keyboard shortcuts are not user mappable
 - No keyboard support for menu navigation
 - Spectrogram scroll animation is slightly jerky
 - Laggy drawing when resizing window

___
If something is **high** priority, I probably already have a fix on the way. For **medium** and **low**, I'm probably ignoring it, but feel free to create an issue if its impacting you and I'll refocus attention. For **hard** and **blocked**, there's probably not much I can immediately do about it. :grimacing: