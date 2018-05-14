### Technical

- Tauon Music Box uses the proprietary BASS Audio Library for audio processing and output
- Output audio sample-rate is re-sampled to 48000 hz

### Codec and tag support

|     | Playback | Metadata | Picture |
| --- | ---      | ---      | ---     |
| MP3 | Y        | Y        | Y       |
| FLAC| Y        | Y        | Y       |
| APE | Y        | APEv2    | APEv2   |
| WV  | Y        | APEv2    | APEv2   |
| TTA | Y        | APEv2    | APEv2   |
| M4A | Y        | Y        | Y       |
| OGG | Y        | Y        |         |
| OPUS| Y        | Y        |         |
| WMA | Windows  | Windows  |         |
| WAV | Y        | N/A      | N/A     |
| MPC |          |          |         |
| AIFF|          |          |         |
| CD  |          |          |         |
| MOD |          |          |         |


Only standard tags for a particular codec are supported. i.e Ape tags in MP3 files are not supported.