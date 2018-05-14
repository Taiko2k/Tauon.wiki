### Details

This function transcodes albums to a dedicated output folder.

 - The original files and folders are not modified
 - Each album is put in its own folder in the output directory
 - Metadata is kept. A thumbnail file is generated from the first track in the batch
 - Requires FFMPEG

The intended purpose is that you can easily copy all the generated output folders to a portable music player or Andorid smartphone

## How to:

1. Ensure FFMPEG is avaliable.
     - For Windows, download ffmpeg from https://ffmpeg.org/ and place 'ffmpeg.exe' in encoder directory. To find this folder press F9 while the Tauon Music Box window is focused.
     - For Linux, install ffmpeg using your distro's package manager.
     - If you need MP3 output, repeat above steps for LAME (lame.exe). For Windows you may find lame.exe on the internet. For Linux consult your package manager.

2. Set **codec** and **bitrate** settings in `MENU -> SETTINGS...-> TRANSCODE`
     - 64Kbps OPUS provides decent sound quality with small file size, but not many players are compatible with it.
          > **Tip:** Enabling the **'write as .ogg extension'** setting will improve compatibility on Android
     - 96kbps OGG, or 128kbs MP3 provide comparable quality and are more widely compatible.

     - The FLAC option should only be used to convert other lossless audio files. Note that the generated picture will still be a lossy thumbnail. (So you should delete it manually copy any original image)

3. Right click a track and select, `TRANSCODE FOLDER` to transcode the the tracks in the folder to which the track resides. Wait for it to finish.

   > **Hint:** It doesn't matter which track of an album you click, it will still transcode the whole album/block

   > **Troubleshooting:** If the yellow text in the top panel does not change for an extended amount of time, the transcode may have stalled. In this case you will need to restart the application as there is currently no handling on errors.

To see the resulting folders in your file manager. Press F9.

