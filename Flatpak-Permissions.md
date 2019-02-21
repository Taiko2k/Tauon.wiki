> Work in progress, contents of this page may not be applicable

By default, the Flatpak version will run in a restricted sandbox.

However for some functionality to be available, some additional permissions will need to be granted.

These functions include:

 - Full filesystem access
 - Tag editor / external app launching
    > **Note**: Only host installed (non-flatpak) editors are supported at this time 
 - Output device selection / access

#### To give permissions

To apply these extra permissions, run this command: 

`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=host --talk-name=org.freedesktop.Flatpak --device=all`

You may need to restart the application for changes to take effect. You can remove a subset of items from the command if you desire.

#### To revert permissions

If you later want to revert to the default permissions, run `sudo flatpak override com.github.taiko2k.tauonmb --reset`

___

### Details:

`--filesystem=host` is required for **drag and drop** access of files outside of your home music folder.

`--talk-name=org.freedesktop.Flatpak` is required to **launch external apps** such as Picard

`--device=all` is required for **direct audio output** to a selected device