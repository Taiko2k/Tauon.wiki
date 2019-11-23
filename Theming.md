### Creating a user theme

To create a new user theme, look in this repos `theme` folder and copy an existing theme file (`*.ttheme`) to the user theme folder. Rename the file to give it a new name.
  > The user **theme folder** is inside the **user data folder**.  
  > You can find the user data folder with `MENU` > `Settings...` > `Functions` > `Open data folder`.

Then edit the values in the file to change colours. 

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
