> **v4.5.2 Update:** You can now find a setting to force subpixel rendering in Tauon Music Box settings under `Settings` > `View` > `Window`.

## Subpixel rendering

The font rending used will **follow your fontconfig**.

**If you want subpixel rendering**, this will need to be enabled in your system or local fontconfig.
  > For **Flatpak version**, Tauon will symlink your host ***local*** fontconfig into the sandbox, but not the system config

If it isn't enabled, and you want it to be, **you can try enable it**. The following should enable it for your local user (if your LCD uses RGB arrangement):

1. Make home fontconfig folders if they don't exist:  
  `mkdir --parents ~/.config/fontconfig/conf.d/`

2. Enable subpixel rendering by creating link:  
  `ln -s /etc/fonts/conf.avail/10-sub-pixel-rgb.conf ~/.config/fontconfig/conf.d/`

#### For Flatpak, you may need to update the cache manually

1.  Run Tauon Music Box at least once (then close)
2. `flatpak run --command=sh com.github.taiko2k.tauonmb`
3. `fc-cache -f`
4. `exit`


## Japanese font style note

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

