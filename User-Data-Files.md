### User data files

When program is installed to program files via installer, program user data files are kept in a dedicated location. `C:\Users\<user>\Music\TauonMusicBox` on Windows and `~/.tauonmb-user` on Linux.

`state.p` Contains playlists, track database information and settings. Delete to reset player.

`star.p` Contains track play time and love information independent of main database, tracks are uniquely identified by a matching filename, artist and track title. Can be transferred between platforms.

`config.txt` Contains boring settings not shown in the UI. You can safely delete this and not lose any setting if you haven't already customised it.