# Linux

Media keys should be automatically handled by your DE and forwarded to media players using MPRIS2 via dbus. For GNOME and KDE no extra configuration should be needed.

### Manual commands

You can manually send dbus commands. For example:

`dbus-send --print-reply --session --dest=org.mpris.MediaPlayer2.tauon /org/mpris/MediaPlayer2 org.mpris.MediaPlayer2.Player.Next`

*todo list commands*

Instead of `dbus-send` you can also use `playerctl` which offers a more user friendly CLI for controlling MPRIS2 players.

Alternatively you can use `tauon --no-start --next` (note this interface may be changed in the future).

*todo list commands*

# Windows

Basic play/pause, stop, next, previous keyboard keys should work

# macOS

Media keys not currently supported on macOS.