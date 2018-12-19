### Welcome to Tauon Music Box.

While the interface may seem a little unintuitive at first. I hope that once familiar with it, you'll find that it is fast and comfortable to use.

If you don't want to read this whole page, here's some quick tips to take note of in getting started:

 - Importing is performed by drag and drop from your file manager.
 - The playlist scroll bar is on the left side, shown when moused over.
 - Right clicking the play button functions as 'show currently playing'.

### Paradigm

Tauon Music Box is a music player based around disposable playlists and the assumption that **folders are albums**.

While playlists can be used as traditional *playlists*. They are also intended to function as a kind of workspace or to keep different music collections separate.

For best experience you should have an organized and structured music library, ideally with each album in its own folder.

> **Suggestion:** If you have a large and varied music library, try keeping albums in respective folders based on genre in order to keep similar albums together.

### Importing Tracks

 - Drag and drop files and folders from your file manager to anywhere in the window. Tracks will be added to the end of the currently viewed playlist.

- If you want to import music from your home music folder. You can do so from the main MENU. (new in v3.5.1)

  > **Tip:** Try importing all your music to a single playlist to get started

### Updating Tracks
Updates to your music collection need to be done manually. There is no background monitoring.

There are two ways of doing this:

 - Simply clear playlist and re-import. It should be faster the second time.
 - Select `Rescan Folder` from the playlist tab menu. (new in v3.5.1)
    > **Explanation:** The folder re-scanned by this function is the first folder ever imported into the playlist. To take advantage of this feature, you should import just the single top level folder of your music collection after making the playlist e.g. `/mnt/drive/mymusic` rather than importing multiple lower level folders simultaneously.

### Playback

 - Double click a track to start playing
 - Right click the play button to **show / jump** to jump the view back to the currently playing track after scrolling or switching away.

 > **Feature:** If there is a matching track in the currently viewed playlist, it will be jumped to and will be set to be the playing track.

### Track Navigation

 - **Forward** and **Back** buttons play the next and previous tracks as they appear in the playlist.

 - With shuffle mode on, **Back** plays songs from playback history.

### Extra UI Functions

   ![Screenshot - Panel](https://user-images.githubusercontent.com/17271572/39978934-700b390e-5797-11e8-82bc-0576072c5f4f.png)


### Playlist Scrolling

 - The playlist scroll bar is to the **left** of the playlist, hidden until moused over.
 - Click above or below the scroll bar to scroll quickly in that direction.
 - Right click anywhere in the scroll field to jump immediately to that location.

> **Feature:** Each playlist remembers its position individually

### Gallery View

 - To enter gallery view, click **MENU** then click the second icon from top **or** press mouse button 4 *(if you have a 5 button mouse).*
 - Clicking an album picture plays the album.
 - To select an album using the keyboard only: Press <kbd>Tab</kbd> to toggle keyboard control mode.

### Moving Playlist Tabs

 - Playlist tabs can be rearranged by dragging them onto one another.
 - If shift is held, the playlist will be merged and appended onto.

### Moving Tracks

 - A single track can be quickly copied to the end of another playlist by dragging it onto a playlist tab.
 - Single tracks can be repositioned within a playlist by holding shift while dragging.
 - To move a album block, click the title and drag.
 - To make a selection of tracks, click the first track, then hold shift and click the last track.

## Extra functions:

 - **Radio Random**: Plays a random track with a random starting time.

 > Useful for helping discover songs you may have previously disregarded

 - **Revert**: Resumes from the previous position of the previous track played.

 > Useful if you accidentally change track and want to return immediately back where you left off


 - **Album Repeat Mode**: Repeat from beginning of album once end is reached.
    
    To activate:
    1. Enable 'Repeat mode'
    2. Right click repeat toggle button to toggle album repeat on/off


 - **Album Shuffle Mode**: Shuffle tracks within a single album.
    
    To activate:
    1. Enable 'Album repeat mode' as above
    2. Enable 'Shuffle mode'

 - **Force Queue**

    You can override what tracks will be played next by middle mouse clicking (wheel clicking) a track. This will add it to the queue. A number will be shown next to queued tracks indicating their position in the queue. The track to be played next will be marked with **`N`**.

    You can **clear** the queue by accessing the menu in the bottom panel and selecting `Clear Queue`.

    (New in v3.5.0) You can stop playback at end of the queue by activating "**Stop at end**" (Right click stop button to toggle)

    (New in v3.5.0) You can view the queue by opening the left side playlist panel (button in top left corner). From this view you can:

     - Re-arange the order of queued tracks
     - Remove individual queued tracks
     - **Pause** the queue (In right click context menu)