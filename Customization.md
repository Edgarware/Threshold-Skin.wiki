###Colors
Threshold comes with multiple different accent colors. To change from the default "Cobalt", follow these steps:
* Open `Steam/skins/Threshold/config.ini` in your choice of text editor (notepad, word, etc.)
* In the "Accent Color" section, remove the slashes in front of (uncomment) the color of your choice, and add them back to the choice you don't want. All colors but your choice should have slashes.
* Save the file and Restart Steam.  

--
###Titlebars
Like Windows 10, the titlebars can be changed to compliment the accent color. To change to accent colored titlebars:
* Open `Steam/skins/Threshold/config.ini` in your choice of text editor (notepad, word, etc.)
* In the "Titlebar Color" section, add two forward slashes (comment) to the "include" line. 
* Save the file and Restart Steam.

--
###Sidebar Size
The sidebar can be resized to be smaller and only contain icons. To make this change:
* Copy the contents of `Steam/skins/Threshold/Customization/Sidebar Width/Collapsed Sidebar` to `Steam/skins/Threshold`.
* Select "Replace Files" when prompted.
* Restart Steam.

To change back to the larger, default sidebars, follow the same instructions but copy the contents of `Steam/skins/Threshold/Customization/Sidebar Width/Expanded Sidebar` instead.

--
###URL Bar
The default skin hides the URL bar to save space. To bring it back: 
* Copy the contents of `Steam/skins/Threshold/Customization/URL Bar/Show URL Bar` to `Steam/skins/Threshold`.
* Select "Replace Files" when prompted.
* Restart Steam.

Don't forget to also set steam to show the URL Bar, under Settings->Interface->Display Steam URL address bar when available

To hide your user info again, follow the same instructions but copy the contents of `Steam/skins/Threshold/Customization/URL Bar/Hide URL Bar` instead.

--
###Avatar Shape
The circular avatar icons can be reverted back to the stock square shape by:
* Copy the contents of `Steam/skins/Threshold/Customization/Avatar Shape/Square` to `Steam/skins/Threshold`.
* Select "Replace Files" when prompted.
* Restart Steam.

To change back to the circle avatars, follow the same instructions but copy the contents of `Steam/skins/Threshold/Customization/Avatar Shape/Circle` instead.

--
###Account name
By default, your account name is shown next to your avatar. This can be removed by performing the following:
* Copy the contents of `Steam/skins/Threshold/Customization/Account Name/Hide Account Name` to `Steam/skins/Threshold`.
* Select "Replace Files" when prompted.
* Restart Steam.

To bring back the account name, follow the same instructions but copy the contents of `Steam/skins/Threshold/Customization/Account Name/Show Account Name` instead.