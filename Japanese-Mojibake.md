In case of [mojibake](https://en.wikipedia.org/wiki/Mojibake) (where displayed characters from Japanese language metadata is garbled), the ideal solution is to re-apply tags in a tag editor, preferably using UTF-8 if the tag format supports it.

As a quick temporary solution, a 'fix mojibake' function is available under:

`Track Menu` > `Meta...` > `Fix Mojibake`

This function will attempt to detect the original Japanese encoding and apply changes to all tracks in the folder/album.

> __Note__: Changes made by these functions only apply to internal database and are not written back to the tags on disk

> __Tip__: To undo these database changes and revert to original tags, use `Track Menu` > `Meta...` > `Reload Metadata`