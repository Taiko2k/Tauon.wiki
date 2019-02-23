To create a new user theme (User folder themes added in v3.7.1):
  1. Open data folder `MENU` > `Settings...` > `Functions` > `Open data folder`
  2. Create a new folder named `theme` in that folder (If it does not already exist)
  3. Create an empty file in the `theme` folder, name it whatever you want to name of the new theme to be and give the file extension `.ttheme`
  4. Look in the git repo here, under the folder `theme` and copy the contents of one of the existing themes and paste it into your new file
  5. Play around with the RGB colour values

#### Notes: 

 - Themes are intended to be dark/negative styles. Light style themes are currently only partially supported.
 - Structure of theme files may change in future versions
 - Some fields are no longer used
 - Some UI elements are not provisioned to the theme files or are generated during runtime
 - Playing Highlight and Selection Highlight support a 4th alpha value.
