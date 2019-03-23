Flatpak (currently) does not appear to utilize the host font configuration.

To improve font rendering, Tauon will symlink the flatpak sandbox to your local fontconfig at `~/.config/fontconfig`. (Only settings here will be read, global settings wont be).

For example, if you want subpixel rendering, you will need to have that enabled at `~/.config/fontconfig`. Also things like fallback fonts for non-Latin glyphs etc. (Note the default font used in Tauon is Noto Sans)

You may need to update the cache for the fontconfig to apply:

1.  Run Tauon Music Box at least once (then close)
2. `flatpak run --command=sh com.github.taiko2k.tauonmb`
3. `fc-cache -f`
4. `exit`


