Flatpak (currently) does not appear to utilize the host font configuration.

To improve font rendering, Tauon will symlink the flatpak sandbox to your local fontconfig at `~/.config/fontconfig`. (As of v4.0.0) (Only settings here will be read, global settings wont be).

For example, if you want subpixel rendering, you will need to have that enabled at `~/.config/fontconfig`.

If its not working, try update the cache?

1.  Run Tauon Music Box at least once (then close)
2. `flatpak run --command=sh com.github.taiko2k.tauonmb`
3. `fc-cache -f`
4. `exit`


