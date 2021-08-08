Tauon gives you the option of choosing between two different audio backends. A **GStreamer** based backed, and a custom built-in backend named **Phazor**.

You can change the backend by going `MENU` > `Settings` > `Audio`. There you can select either **GStreamer** or **PHAzOR**. This change takes effect immediately.

Feature support and stability differ between the two, so the best to choose may be up to your use case. 

### To summarise:

 - Phazor has smoother sound transitions.
 - Phazor works with gapless MP3 albums.
 - Phazor may work better with network servers that use transcoding.
 - GStreamer may work better with network servers that don't use transcoding.
 - GStreamer supports custom output configurations.

___

### Detailed feature difference between backends:

| Feature | GStreamer | Phazor |
|--------|---|---------|
| **Gapless** | FLAC, Vorbis | FLAC, MP3*, Vorbis |
| **Fade on jump** | No | Optional |
| **Smooth seek** | No | Yes | 
| **Smooth volume** | No | Yes |
| **Output selector** | Yes** (Broken?) | Yes (PulseAudio only) |
| **Seeking over network** | Yes (Except transcodes) | Partial (Must wait to buffer) | 
| **EQ** | Yes | No |
| **Tracker support** | | Yes (added v6.5.0) |

> **\*** MP3 can be gapless when encoded using LAME.

> **\*\*** Can select PulseAudio devices. Can also specify a custom GStreamer output.

> **Note:** Specifically, GStreamer here refers to Tauons implementation of GStreamer, not necessarily what GStreamer itself is potentially capable of.