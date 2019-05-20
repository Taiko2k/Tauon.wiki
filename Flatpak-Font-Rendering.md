Flatpak (as of writing this) does not appear to utilize the host font configuration.

Relevant issues:  
https://github.com/flatpak/flatpak/issues/2738  
https://github.com/flatpak/flatpak/issues/2272  
https://github.com/flatpak/flatpak/issues/1647  

This may cause font rendering to not match your host config.

As a workaround, Tauon will symlink the flatpak sandbox to your local home fontconfig. 

Not all distros have this user configuration by default. If the font rendering is not to your liking, see if `~/.config/fontconfig` is populated or not, if it isn't, for a workaround solution you *could* copy in the files from the system configuration from `/etc/fonts/` and/or make sure the user fontconfig is configured to your liking.


#### Update the cache

You may need to update the cache for the new modified fontconfig to apply:

1.  Run Tauon Music Box at least once (then close)
2. `flatpak run --command=sh com.github.taiko2k.tauonmb`
3. `fc-cache -f`
4. `exit`


### Japanese font style note

On my Arch Linux system, I noticed Japanese characters were using an incorrect font, to correct this, I added this to my fonts.conf file in `~/.config/fontconfig` (before the line `</fontconfig>`)

```
<!-- Default font for the ja_JP locale (no fc-match pattern) -->
 <match>
  <test compare="contains" name="lang">
   <string>ja</string>
  </test>
  <edit mode="prepend" name="family">
   <string>Noto Sans CJK JP</string>
  </edit>
 </match>
```

