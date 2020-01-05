By default, the Flatpak install will run in a restricted sandbox. However for some functionality to be available, some additional permissions will need to be granted.

#### Allow file access to a specific path:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=/mnt/example/mymusic/`

#### Provide access to all host files:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=host`

#### Edit with Picard + Other functions:   
`sudo flatpak override com.github.taiko2k.tauonmb --talk-name=org.freedesktop.Flatpak`

> **Note**: This permission allows the running of commands in the host environment. Only host installed (non-flatpak) type Picard is supported

## Discord RP

#### Flatpak Tauon to non-Flatpack Discord:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`

> **Note**: With this, you will need to have Discord running before starting Tauon for presence with Tauon to work.

#### Non-Flatpak Tauon to Flatpak Discord:

 `ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-0`

> **Note**: You may need to re-run that command after every reboot

Restart the app if open for change to take effect.

## To revert permissions

If you later want to revert to the default permissions, run:  
`sudo flatpak override com.github.taiko2k.tauonmb --reset`
