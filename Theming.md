### Installing a custom theme

To install a custom theme (`.ttheme` file), place it in the `theme` folder inside Tauon's **user data folder**.
  > **Tip:** You can find the user data folder by going `MENU` > `Settings...` > `Functions` > `Open data folder`.

### Creating a user theme

To create a new user theme, look in this repos `theme` folder and copy an existing theme file. Give the theme a new name by renaming the file.

Edit the values in the file to change colours. 

#### Columns view

You can change the colours for individual columns by adding lines using the name format `column-` plus the name of the column.

```
240,50,50		column-codec
50,240,50		column-comment
50,50,240		column-title
240,50,240		column-album-artist
```

You can also specify the columns ***playing*** row colour by using a `+` like this:

```
240,50,50		column+codec
50,240,50		column+comment
50,50,240		column+title
240,50,240		column+album-artist
```

#### Notes: 

 - Themes are intended to be dark/negative styles only.
 - Some fields may no longer be used.
 - Some elements are hard-coded or are generated during runtime.
