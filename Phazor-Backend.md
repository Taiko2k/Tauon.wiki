Introducing PHAzOR, an experiemental audio backend for Tauon. This is a work in progress custom solution intended to be an alternative to the GStreamer based backend.

## Features and non-features

Phazor is in the alpha stage of development. It can currently play the following formats:
 
- FLAC, 16bit or 24bit (24 bit will be downscaled to 16bit)
- Common MP3s (By common I mean 16 bit of which the vast majority of MP3 are, but its not the only possible MP3 format)
- OGG Vorbis
- OGG Opus

Other codecs are supported using FFMPEG. Seeking can be slower with this.

Currently it only outputs to the default PulseAudio device.

#### Phazor currently has the following advantages over the GStreamer based backend:

 - Ramped volume control
 - Better buffering/seeking experience with some network sources (notably PLEX)
 - Gapless MP3 playback

#### The following features are currently *unavailable*:
 
  - Device selection

## Trying it out

Phazor is not currently built or packaged with any releases. To try it out, you will need to have a portable installation of Tauon based on the latest git master branch.

You will need the following packages installed to build Phazor (Here I've listed the package names as they are in Arch Linux)

 - libpulse
 - libvorbis
 - libopusfile
 - mpg123
 - flac
 - ffmpeg
 
With those packages installed, you should be able to run `bash compile-phazor.sh`. If that worked, when you next run Tauon you should then see an option for PHAzOR in the audio tab of settings.

Feel free to report any issues.

## Known Issues

 - [Phazor] General lack of error handling
 
## Which backend should I choose?

Here's some guidelines to help you choose:

- If you want replay-gain, choose GStreamer
- If you have advanced output requirements, choose GStreamer
- If you often play rare/non-free codecs such as APE, TTA, M4A; choose GStreamer
- If you run into issues with seeking network tracks with GStreamer, try Phazor
- If you have gapless MP3 albums you want to play gaplessly, choose Phazor
- If you prefer smoother sounding seeking/volume adjustments, choose Phazor
- If one is not working for any reason, you can choose the other as a backup.

## Work needed

 - Using libav instead of FFMPEG would speed up seeking on codec types that need it.
 - Streaming network HTTP files would conserve bandwidth instead of downloading the whole file immediately.