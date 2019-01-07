Playtimes are kept in a file called `star.p` along with whether a track is marked as loved. Tracks are uniquely identified by a matching **filename**, **artist** and **track title**.

Therefore in order to keep track of these, you must not change the filename or metadata outside of functions provided by Tauon Music Box.

> **Feature**: If you *do* lose the playtimes of an album, you can try getting them back by using the `Vacuum Playtimes` feature available from the folder title context menu while holding <kbd>Shift</kbd>. This function will take playtimes of any matching track in the database while ignoring the filename. (new in v3.5.2)

> **Tip**: If you're moving installation and want to keep playtimes, just make sure to copy the `star.p` file from the old program data folder to the new one.

> **Backups**: Currently, the `star.p` file is duplicated monthly as `star.p.backup12` where the number is the month of the year. This is so you can restore a backup in the unlikely case the main `star.p` file becomes corrupted.