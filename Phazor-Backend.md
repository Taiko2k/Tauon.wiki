Introducing PHAzOR, an experiemental audio backend for Tauon. This is a work in progress custom solution intended to be an alternative to the GStreamer based backend.

## Features and non-features

Phazor is in the alpha stage of development. It can currently play the following formats:
 
- FLAC, 16bit or 24bit (24 bit will be downscaled to 16bit)
- Common MP3s (By common I mean 16 bit of which the vast majority of MP3 are, but its not the only possible MP3 format)
- OGG Vorbis
- OGG Opus
- Other codecs using FFMPEG. Seeking can be slower with this.

Currently it only outputs to the default PulseAudio device.

#### Phazor currently has the following advantages over the GStreamer based backend:

 - Ramped volume control and seeking
 - Better buffering/seeking experience with *some* network sources (notably PLEX)
 - Gapless MP3 playback

#### The following features are currently *unavailable*:
 
  - Device selection
  - OGG internet radio metadata

#### The following features are unlikely to be added:

 - ReplayGain
 - EQ
 - Built in decoders for *less-free* codecs