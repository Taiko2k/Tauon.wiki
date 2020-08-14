Low Priority:

- Hints don't update when keyboard shortcuts are remapped.
- No keyboard support for menu navigation
- Can't calculate length of older versions of APE files
- Can't drag slide text box text
- Networked tracks do not function with outbound broadcast function
- Gapless playback with CUE files does not function when using the queue album function
- Scroll hold speed of main playlist is somewhat CPU speed bound (fixed with other scroll bars)
- Coloured menu icons do not show with coloured background or UI scaling

Unknown:

 - **[GStreamer]** Some network track types are unseekable.
 - **[GStreamer]** Slight crackle on volume change.

Blocked:

 - **[GStreamer]** Application sometimes segfaults on startup.
 - **[GDK]** Application always segfaults on startup on some environments (GDK bug, use flag `--nogdk` to bypass)
 - **[Wayland native]** Cursor set does not match environment (SDL bug)
 - **[Wayland native]** Cursor cannot be tracked when outside of window (SDL bug)
 - **[Wayland native]** Holding down a key does not produce repeats (SDL bug)
 - **[Flatpak]** Drag and drop from outside music folder requires manual permission (Flatpak/XDG-Dekstop-Portal issue)
 - **[Flatpak]** Selecting output ALSA device for BASS fails, even with explicit permission (Flatpak bug? BASS bug?)
 - **[Flatpak]** Host font config is not imported into sandbox (Flatpak issue, partial workaround in place)



