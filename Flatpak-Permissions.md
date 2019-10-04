By default, the Flatpak install will run in a restricted sandbox. However for some functionality to be available, some additional permissions will need to be granted.

For each function you want, run the associated command to unlock permission.

 - **File access**
     - Allow a specific path:  
       `sudo flatpak override com.github.taiko2k.tauonmb --filesystem=`**`/mnt/example/mymusic/`**
     - Provide access to all host files:  
       `sudo flatpak override com.github.taiko2k.tauonmb --filesystem=host`

 - **Edit with Picard + Other functions** (This permission allows the running of commands in the host environment.)
     - `sudo flatpak override com.github.taiko2k.tauonmb --talk-name=org.freedesktop.Flatpak`
    > **Note**: Only host installed (non-flatpak) type Picard is supported

 - **~~Output device selection~~** (Possibly not working. Flatpak regression?)
     - ~~`sudo flatpak override com.github.taiko2k.tauonmb --device=all`~~

 - **Flatpak Tauon to non-Flatpack Discord RP**
     - `sudo flatpak override com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`
     > **Note**: With this, you will need to have Discord running before starting Tauon for presence with Tauon to work.

Restart the app if open for change to take effect.

### To revert permissions

If you later want to revert to the default permissions, run `sudo flatpak override com.github.taiko2k.tauonmb --reset`
