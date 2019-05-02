This feature lets you put a transparent image in the bottom right corner of the main playlist.

To use, place a PNG image named `bg.png` in the user-data folder. 
> This folder can be found by going to `MENU` > `Settings...` > `Function` and clicking the `Open data folder` button.

Some recommendations:

 - The image should have a transparent background.
 - The contents of the image should be either free floating or aligned to the bottom of the image, but not the sides or top.
 - The maximum height of the image should be about 400px

> **Warning:** Due to the current implementation of how text is rendered, this feature may cause a moderate performance hit. To minimize this, try use only small images and make sure to **crop away any unused border area of the image**.