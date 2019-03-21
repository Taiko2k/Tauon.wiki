(As of v3.9.2)

To improve font rendering, Tauon will symlink the flatpak sandbox to your local fontconfig at `~/.config/fontconfig`. (Only settings here will be read, global settings wont be).

It may be necessary to update the cache?

1.  Run Tauon Music Box at least once (then close)
2. `flatpak run --command=sh com.github.taiko2k.tauonmb`
3. `fc-cache -f`
4. `exit`


