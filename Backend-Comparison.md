Current feature status of backends:  (As of v6.3.4)

| Feature | GStreamer | Phazor |
|--------|---|---------|
| **Gapless** | FLAC, ~~MP3~~, others? | FLAC, MP3, others? |
| **Fade on pause** | Optional | Optional | 
| **Fade on jump** | No | Optional |
| **Smooth seek** | No | Optional | 
| **Smooth volume** | No | Yes |
| **Replay gain** | Yes? | No |
| **Radio metadata** | ICY, OGG | ICY |
| **Output selector** | Unreliable? | No |
| **EQ** | Yes | No (Feature not intended) |
| **Codec compatibility** | Best | FLAC, MP3: Good<br>OGG, OPUS: Okay?<br> Others: Bad | 

> **Note:** Specifically, GStreamer here refers to Tauons implementation of GStreamer, not necessarily what GStreamer itself is potentially capable of.