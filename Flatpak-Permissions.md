By default, the Flatpak version will run in a restricted sandbox. However for some functionality to be available, some additional permissions will need to be granted.

For each function you want, run the associated command to unlock permission.

 - **Full filesystem access**
     - `sudo flatpak override com.github.taiko2k.tauonmb --filesystem=host`
 - **Edit with Picard** / Various functions that rely on external apps
     - `sudo flatpak override com.github.taiko2k.tauonmb --talk-name=org.freedesktop.Flatpak`
    > **Note**: Only host installed (non-flatpak) editors are supported at this time 
 - Output device selection / access
     - `sudo flatpak override com.github.taiko2k.tauonmb --device=all`

If application is open, restart it for change to take effect.

#### To revert permissions

If you later want to revert to the default permissions, run `sudo flatpak override com.github.taiko2k.tauonmb --reset`
