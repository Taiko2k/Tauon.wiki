> **Note:** This feature is experimental and may be removed or altered in a future update

This feature lets you put a transparent png image in the bottom right corner of the main playlist.

To use, place an image named `bg.png` in the data folder. This folder can be found by going to `MENU` > `Settings...` > `Function` and clicking the `Open data folder` button.

Some recommendations:

 - The image should have a transparent background.
 - The subject of the image should be either free floating or aligned to the bottom of the image, but not the sides or top.
 - The height of the image should be about 400px or less

> **Warning:** Due to the current implementation of how text is composited, cached and rendered, this feature may cause a moderate performance hit. To minimize this, try use only small images and make sure to **crop away any unused border area**.