# Setting up the project for the first time

## Download the tools

Use this page to get the tools set up:  
  
[Dota 2 Workshop Tools](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Installing_and_Launching_Tools)  

[This link will visually show how to see the tools](http://www.gfycat.com/DisfiguredFamousCondor) 

## Clone the repo

`cd where/you/want/to/develop/in`  
`git clone https://github.com/Tethrinaa/Swat2.0.git Swat2.0` // Clone the repo into it

## Link the repo files into the dota 2 client

Dota 2 has a weird system in place to actually play/edit mods. We will need to have our files in two different places in the dota 2 game folder in order for the editor to see. We obviously don't want our git repo in these locations, so we will want to set up a symbolic link. 
  
You need to symbolically link the following:  
*  `Swat2.0\Content\Swat2.0` -> `Steam\steamapps\common\dota 2 beta\content\dota_addons\Swat2.0`
*  `Swat2.0\game\Swat2.0` -> `Steam\steamapps\common\dota 2 beta\game\dota_addons\Swat2.0`

If you are unfamiliar with symbolic links, you should download [Link Shell Extension](http://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html#download) to help make this process easier.  

And then do the following:  
1. In windows explorer, navigate to the cloned repo.
* Open `Swat2.0\Content`
* Right click on Swat2.0 and choose `Pick Link Source`
* Navigate to `Steam\SteamApps\common\dota 2 beta\content\dota_addons`
* Right click and select: `drop as > Symbolic Link`  
  
2. In windows explorer, navigate to the cloned repo.
* Open `Swat2.0\game`
* Right click on Swat2.0 and choose `Pick Link Source`
* Navigate to `Steam\SteamApps\common\dota 2 beta\game\dota_addons`
* Right click and select: `drop as > Symbolic Link`

## Run the tools

* You can run the tools by selecting Dota 2 in your Steam Games folder and selecting the tools option from the opening box.
* You should see the Swat2.0 mod in the list of mods that appear. Select it and open it.
* This will open up both Dota 2 and the assets editor.
* From the assets editor, select `Tools -> Hammer`. A new hammer editor window should appear.
* From the hammer editor, click F9 and it should open up a window asking you to build. Build the project and it should compile and build everything and run it in the Dota 2 instance that is up.