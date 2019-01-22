> **Note**: This is an experimental feature. It may be modified or removed entirely in a future update.

> **WARNING:** This function writes and erases things. There may be bugs and cases not accounted for. Use with caution and not around data you cannot afford to lose.

This function facilitates the moving folders between library locations.

Performing this is a two step process:

  1. Right click any track of a folder you want to move and select `Copy`

  2. Find an already imported track that exists in a location you wish to copy the folder to... **right click** it and select `Transfer Folder Here`.

This function will attempt to find the upper most directory level that is used for artist names. It will then create a directory for the artist and move the folder there.

The resulting path structure will then be `/folder_with_music(hopefully)/artist/original_folder_name`

> **WARNING:** The entire source directory will be moved, so make sure it only contains folders and files you want to transfer. (So try not to like... end up trying to move your entire home directory or something. There's checks for this so it shouldn't happen, but you get the idea.)
