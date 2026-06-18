OK so i finally got with times to see if i can appreciate Umin and friend's work on the modloader and damn they hit the spot.

This tool let's modders create new slots and lets players use them which is especially helpful if you happen to be a mod junkie and want every mod that you have available for use.

Afaik there isn't a way to transfer existing mods to this new system without a full rebuild or assistance from the OC but that's fine by me.

# PLAYERS AND MODDERS
## **Step 1:** Install the ModLoader [link](https://github.com/umin135/Polaris_TKDataModLoader/releases)
1. I wasn't able to get chrome to download Polaris_TKDataLoader_0.802.zip so I downloaded PolarisModLoader_Installer.exe instead which is what I would recommend.

2. Download this file wherever you want to then run it. Verify the file path is to your Tekken 8 folder (ex. ...steam\steamapps\common\TEKKEN 8). then Install.

3. If you don't see PolarisTkdataModLoader.asi in your ...steam\steamapps\common\TEKKEN 8\Polaris\Binaries\Win64 folder then it's likely being blocked by your antivirus and you will need to create an exclusion of the ...Win64 folder to prevent it from deleting it. Run the program again and Re-Install.

4. You can also verify that it works by loading Tekken 8 and hitting ctl+P to open the UI.

## **Step 2:** Load a tkdata ready mod.
1. Download the mod as usual for any regular mod and put it in your "mods" folder...any name is usually fine as long as it is not "~mods" which is primarily only used for audio mods. This is the mod made up of the 3 mod files (.pak, .utoc, .ucas).

2. There will be a file ending with *.tkmod. place this in ...steam\steamapps\common\TEKKEN 8\Polaris\Binaries\Mods\tkmod\*.tkmod. This is necessary for the mod to actually be seen and loaded into the game.

## Step 3: Turn on Tekken 8 and enjoy. 
1. If you want to do a little more with the tool then check out the next section aimed towards modders.

2. When you get to customization you should see a brand new slot and not just a replacement of an existing one.

# MODDERS
## **Step 4:** Create a tkmod ready mod in UE.
1. 

## **Step 5:** Install PolarisTKDataEditor [link](https://github.com/umin135/Polaris_TKDataModEditor/releases/tag/v0.2.0b)
1. Download and place where ever you want to.
2. Run the program and got to FBSDATA menu (left hand side of the most recent version) and hit "New" (top left)
3. 