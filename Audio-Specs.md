DSD files are not supported.

High resolution playback is supported but only with FLAC.

Tauon's codec implementation status:


|            | Codec                   | Preserve high resolution? | Preserve Samplerate?           |
|------------|-------------------------|---------------------------|--------------------------------|
| Category 1 | FLAC                    | Yes, 24bit supported      | Yes with "Avoid Resampling" on* | 
| Category 2 | MP3, OGG, OPUS, WavPack          | Only 16bit supported             | Yes with "Avoid Resampling" on* | 
| Category 3 | WAV, M4A, ALAC, APE, TTA, WMA | Downscaled to 16bit   | No, may use resampling            | 

* \*[Linux] To get samplerates forwarded to your DAC, enable setting "*Avoid Resampling*" in Tauon under MENU > Settings > Audio. You will also need to enable dynamic samplerates in your Pipewire configuration, see [here](https://wiki.archlinux.org/title/PipeWire#Changing_the_allowed_sample_rate(s)) on how to do that.

 - The downside of enabling *Avoid Resampling* is that fades will no longer occur between tracks of differing samplerates   