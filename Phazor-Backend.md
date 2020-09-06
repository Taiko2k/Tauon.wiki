Introducing PHAzOR, an experiemental audio backend for Tauon. This is a work in progress custom solution intended to be an alternative to the GStreamer based backend.

## Features and non-features

Phazor is in the alpha stage of development. It can currently play the following formats:
 
- FLAC, 16bit or 24bit (24 bit will be downscaled to 16bit)
- Common MP3s (By common I mean 16 bit of which the vast majority of MP3 are, but its not the only possible MP3 format)
- OGG Vorbis
- OGG Opus

Currently it only outputs to PulseAudio. No resampling is performed, instead the samplerate is passed on to the Pulseaudio server. Built in resampling may be added later.

#### Phazor currently has the following advantages over the GStreamer based backend:

 - Smooth volume control
 - Smooth vs fast seeking option

#### The following features are currently *unavailable*:
 
  - Device selection
  - Internet radio
  - Network sources

#### The following codecs are (currently) unsupported

 - APE
 - TTA
 - M4A/AAC
 - M4A/ALAC
 - WMA
 - others...

## Trying it out

Phazor is not currently built or packaged with any releases. To try it out, you will need to have a portable installation of Tauon based on the latest git master branch.

You will need the following packages installed to build Phazor (Here I've listed the package names as they are in Arch Linux)

 - libpulse
 - libvorbis
 - libopus
 - mpg123
 - flac
 
With those packages installed, you should be able to run `bash compile-phazor.sh`. If that worked, when you next run Tauon you should then see an option for PHAzOR in the audio tab of settings.

Feel free to report any issues.

## Known Issues

 - [Phazor] OGG codec is currently only determined by file extension.
 - [Phazor] Lack of error handling
 - [Tauon] Transition from standard file into CUE track issue.
 