#### Todo

 - Internet radio is sometimes unreliable to start?
 - Internet radio sometimes takes a long time to buffer? (Phazor)
 - Internet radio resumes momentarily after stopping. (Phazor)
 - Internet radio stops after song on some streams. (Phazor / FFmpeg)

#### Known cause but low priority:

- **[GStreamer]** Some network track types cannot seek. (Affects PLEX the worst)
- Hints don't update when keyboard shortcuts are remapped.
- No keyboard support for menu navigation
- Can't calculate length of older versions of APE files
- Can't drag slide text box text
- Gapless playback with CUE files does not function when using the queue album function
- Scroll hold speed of main playlist is somewhat CPU speed bound (fixed with other scroll bars)
- Coloured menu icons do not show with coloured background or UI scaling
- UI briefly glitches when background art changes on or off
- Bottom panel title hiding has inconsistent behaviour
- UI presents track transitions a few seconds before actual end of track
- Force closing can result in various changes not being saved
- No support for RTL localisation

#### Root cause unknown:

 - Device selector randomly lists no devices (GStreamer)

#### Known cause is (likely) 3rd party:

 - **[GStreamer]** Gapless playback doesn't work with MP3 (Looks like may be going to be fixed in a future GStreamer version https://gitlab.freedesktop.org/gstreamer/gst-plugins-good/-/merge_requests/344)
 - **[GStreamer]** WMA files stutter after seek
 - **[GStreamer]** Audible pop after seek or volume change
 - **[GDK]** Application always segfaults on startup on some environments (GDK bug, workaround in place)
 - **[Wayland native]** Colour rendering is incorrect (SDL bug)
 - **[Wayland native]** Cursor set does not match environment (SDL bug)
 - **[Wayland native]** Cursor cannot be tracked when outside of window (SDL bug)
 - **[Wayland native]** Holding down a key does not produce repeats (SDL bug)
 - **[Flatpak]** Drag and drop from outside music folder requires manual permission (Flatpak/XDG-Dekstop-Portal issue)
 - **[Flatpak]** Host font config is not imported into sandbox (Flatpak issue, partial workaround in place)



