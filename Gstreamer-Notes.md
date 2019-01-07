### Gstreamer backend (experimental / testing)

v3.5.2 adds a setting to allow switching the audio backend to GStreamer. This will allow Tauon Music Box to run as fully free software.

Unfortunately the following features are not currently implemented for this and will be unavailable if using GStreamer: 

- ReplayGain
- Inbound and Outbound streaming
- Audio Visualizers
- Audio fading/crossfading
- Some codes may be unavailable with Flatpak package version

The following feature will be gained by switching to GStreamer

- WMA playback support (Excludes Flatpak version)