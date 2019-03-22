Requires [Visual C++ Redistributable 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145). If you get an error message on starting Tauon Music Box, this is likely the cause.



Testing Windows support as of v4.0.0

#### For Transcoding: 

 - Create a folder named `encoder` in data directory (TauonMusicBox in home music folder) and place `ffmpeg.exe` in this folder

#### For Edit with Picard:

 - Should work with 32bit MusicBrainz Picard out of box, otherwise, update location in `config.txt` in data dir (TauonMusicBox in home music folder)

#### Not working:

 - RAR, 7Z support
 - FLAC extract image support

#### Not tested:

 - PLEX Streaming
