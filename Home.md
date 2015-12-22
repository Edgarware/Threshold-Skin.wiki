#Customization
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
###Account name
By default, your account name is shown next to your avatar. This can be removed by performing the following:
* Copy the contents of `Steam/skins/Threshold/Customization/Account Name/Hide Account Name` to `Steam/skins/Threshold`.
* Select "Replace Files" when prompted.
* Restart Steam.

To bring back the account name, follow the same instructions but copy the contents of `Steam/skins/Threshold/Customization/Account Name/Show Account Name` instead.

#FAQ
###Where's the URL Bar?
The URL Bar was removed from the main window to reduce clutter. The URL of the current page can be found by right clicking on the web page in steam and choosing "Copy Page URL". Having "Display URL Bar" enabled in steam settings still shows the reload/stop button.

--
###Where's the Forward button?
The forward button on the main window is hidden when it cannot be clicked (no page to go forward to). It returns when you can navigate forward.