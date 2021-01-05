By default, the Flatpak install will run in a restricted sandbox. However for some functionality to be available, some additional permissions will need to be granted.

#### Allow file access to a specific path:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=/mnt/example/mymusic/`

#### Provide access to all host files:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=host`

#### Edit with Picard:   
`sudo flatpak override com.github.taiko2k.tauonmb --talk-name=org.freedesktop.Flatpak`

> **Important:** If the flatpak is installed as ***user*** instead of ***system***, run any override commands without `sudo` and include the `--user` flag. So, grant access to all host files becomes `flatpak override --user com.github.taiko2k.tauonmb --filesystem=host`

> **Note**: This permission allows the running of commands in the host environment. 

> **Note**: Only host installed (non-flatpak) type Picard is supported at this time.

Restart the app if open for changes to take effect.

## Discord RP

#### Flatpak Tauon to non-Flatpack Discord:  
`sudo flatpak override com.github.taiko2k.tauonmb --filesystem=xdg-run/discord-ipc-0`

> **Note**: From then on, you will need to have Discord running before starting Tauon for RP to work.

#### Non-Flatpak Tauon to Flatpak Discord:

 `ln -sf {app/com.discordapp.Discord,$XDG_RUNTIME_DIR}/discord-ipc-0`

> **Note**: Effect may be lost on system reboot. Run before starting Tauon.

#### Flatpak Tauon to Flatpak Discord

No special configuration should be necessary.

## To revert permissions

If you later want to revert to the default permissions, run:  
`sudo flatpak override com.github.taiko2k.tauonmb --reset`
