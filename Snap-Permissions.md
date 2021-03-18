If you get an error message while trying to import your music from an external HDD/device, then you likely need to enable this permission. 

To do so, locate *Tauon Music Box* in the Software Center, and click **Permissions**:

![Screenshot from 2020-05-05 15-47-20-cropped](https://user-images.githubusercontent.com/17271572/81033457-dc219780-8ee7-11ea-9571-ce1a76987f8e.jpg)

Then, make sure the setting "*Read/write files on removable storage devices*" is enabled:

![Screenshot from 2020-05-11 22-30-37-cropped-cropped](https://user-images.githubusercontent.com/17271572/81552341-734e8980-93d7-11ea-9abb-0ea3c034dada.jpg)

This can also be accomplished on the terminal with the following.

`sudo snap connect tauon:removable-media :removable-media`


____

> **Details:** This setting extends access to `/media`, `/run/media` and `/mnt`.