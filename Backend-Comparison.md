Currently, Tauon gives you the option of choosing between two different audio backends. A **GStreamer** based backed, and a custom built-in backend named **Phazor**. Feature support and stability differ between the two, so the best to choose may be up to your use case.

Current feature status of backends:  (As of v6.3.4)

| Feature | GStreamer | Phazor |
|--------|---|---------|
| **Gapless** | FLAC, ~~MP3~~, others? | FLAC, MP3, others? |
| **Fade on pause** | Optional | Optional | 
| **Fade on jump** | No | Optional (Same samplerate only) |
| **Smooth seek** | No | Optional | 
| **Smooth volume** | No | Yes |
| **Replay gain** | Yes? | No |
| **Radio metadata** | ICY, OGG | ICY |
| **Output selector** | Yes* (Broken?) | Yes (PulseAudio only) |
| **Seeking over network** | Yes (Except transcodes) | Partial (Must wait to buffer) | 
| **EQ** | Yes | No (Feature not intended) |
| **Codec compatibility** | Best | FLAC, MP3: Good<br>OGG, OPUS: Okay?<br> Others: Poor | 

> **\*** Can select PulseAudio devices. Can use custom output except on Flatpak.

> **Note:** Specifically, GStreamer here refers to Tauons implementation of GStreamer, not necessarily what GStreamer itself is potentially capable of.