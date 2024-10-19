
**BLUF:** Tekken 8 uses an ID system to establish up to 16 specific areas of control per material instance to apply color or other specific details through a set of material functions in unreal engine. This ID system is the foundation of the coloring system within the game and has allowed the devs to significantly increase the quality and control of the materials used.

If that didn't explain everything you need to know then keep reading.

<details><summary>What is a mask?</summary>

A mask is as simple as it sounds. It covers or masks something. In texturing we use black and white masks to show what areas are being covered; Black is not covered at all, white is fully covered, and anything in between is varying degrees of opacity. In textures we can use this to isolate specific areas of the texture so we can put whatever we want there without affecting the rest of the texture. In Tekken 8 we get to use up to 16 masks total per texture compared to the 4 we could use in Tekken 7 which can significantly decrease the amount materials needed to get the same or better results. It does this, by utilizing channel packing and giving the devs up to 4 masks per color channel.
</details>

<details><summary>What is a channel?</summary>

Every texture is made up of 4 channels: Red, Green, Blue, and Alpha. These channels are just pixels with values between 0.0 (black) and 1.0 (white). When these channels are combined we get colored images with or without transparency. If a texture does not have transparency then the alpha channel is default to full white (1.0) even if you can't select it.
</details>

<details><summary>How do masks and channels work together?</summary>

This is where things get a little tricky but once you understand the concept it should get easier again. In Tekken 8, we get to use up to 4 different masks per channel. The game differentiates the masks in the channel by their particular values. A person using this technique for themselves can in theory pack even more masks into a channel by establishing more values but that's not us...we're modders; which means we have to stay within the game's structure and design for now. Here's how it works mathematically.

If a user wanted to use a single mask in a channel they would set the mask to have a value of 1.00. Easy.
If the user wants to use four masks in the channel they would need to establish 4 different values per each mask.
Since we are modders we need to use the values the devs set in order for us to use the devs system for coloring. I've gone thru many textures in the game and after all of my research if figured out what the values are depending on how many masks will be used in a channel. The chart below is showing what values are depending on how many masks per CHANNEL..not in total.

| No. of Masks | 1 | 2 | 3 | 4|
|--|--|--|--|--|
| 1 | 1.00 |||
| 2 | 0.212 | 1.00 |
| 3 | 0.89 | 0.397 | 1.00 |
| 4 | 0.05 | 0.212 | 0.521 | 1.00 |

</details>

<details><summary>What are IDs?</summary>

IDs are the way the game devs refer to utilize the masks. As stated before, we have up to 16 potential masks and so we have 16 IDs. I didn't say potential, because IDs are finite and exist whether we use them or not. IDs start at ID01 all the way to ID16. Each channel is given a specific set of IDs to use. 

|Channel|IDs|
|--|--|
|Red|01-04|
|Green|05-08|
|Blue|09-12|
|Alpha|13-16|

</details>

<details><summary>What are ID Maps?</summary>

ID Maps are the texture image we create and import into UE. To make a texture map you need to use the information above to determine a few things: 

- how many areas do you want to color with that material
- do you need/want any of the masked areas to overlap
- what channels do you want to use for each mask
- based on the amount of masks per channel, what value will each mask need to be

</details>

<details><summary>ID Map Example A</summary>

A simple texture with 3 areas to color. One area is the main part of a shirt, one area is a tie, and one is some buttons. None of the areas currently overlap and you want to be as simple as possible with the mask so only 1 color per channel.

So we would likely use RGB and not A. Each channel is only using 1 mask so, per the chart, each mask value will be 1.0. Nothing is overlapping so it doesn't matter what area is masked in any particular channel. Pretty simple.

<details><summary>Image with additional detail </Summary>

This is a screenshot from Blender. The mesh (right window) is a simple shirt with a tie. The four images in the upper left show 3 separate masks and a blank mask. The bottom left is a blender material shader with each image acting as a mask fed thru a mix color node to ensure its full white (1.0) and then each mask is added to a channel in the mix color node that combines them into one and is visible on the shirt mesh.

![image](https://github.com/user-attachments/assets/084dbf4f-825b-4cf3-9eb2-37efca3d27b7)

</details>

</details>

<details><summary>ID Map Example B</summary>

You have a dress with a fancy pattern design that you want overtop of it. There's a trim for the dress and the buttons for the dress you want colored are baked into the base texture. In total you want to use 4 masks. You don't know how to make a proper alpha channel and aren't willing to try at this time.

So we have 4 mask and two overlapping situations: pattern over design and buttons overtop of everything. We aren't going to use the alpha so we will need to have at least two masks in one of the remaining RGB channels. In this case we'd put the base mask for the dress in the R channel. We'd put the pattern mask in the green channel so that it's overtop of the dress mask, and then we'd use the B channel for the buttons and the trim since both need to overlap the base and/or the trim. The buttons are not on a seperate uv space but they are far removed from the trim so they won't need to overlap in the mask. The R and G masks will both be 1.0 and the B masks will be 0.212 and 1.00 respectively. 

<details><summary>Image with additional detail </summary>

In the bottom left window, there are a bunch of things going on. The group of image nodes to the far left shows the Dress pattern in the R channel, the Stripes in the G channel, and the Buttons and Trim in the B channel. The B channel has the buttons masked section set to a value of 0.212 and the trim parts to 1.0. Next to that setup is the Blender version of the math and how the game handles masks like this. The channels of the texture are split and the R channel is applied, followed by the green channel, and then the blue channel with the alpha being last. The Blue channel has more than one shade of grey in it so some fun math is required to separate the colors back into separate masks. The game then applies whatever custom colors we want using those masks. This is shown in the right window with the customized mesh on the left and the combined RGBA ID mask on the right. 

![image](https://github.com/user-attachments/assets/d7af511d-e681-4a72-8ace-2b7579440ceb)

</details>

</details>

<details><summary>Getting the ID Map into the MI</summary>

ID Maps are loaded into a material instance the same as other maps. If we did things correctly the ID Map portions should be 95-100% complete. If you are not using the alpha channel but can't figure out how to blank out the channel you can use the Texture editor in UE. Once your good to go its time to look at the SplitNumberPerChannel parameter.

<details><summary>How to set Alpha to 0 in UE</summary>

forthcoming...

</details>
</details>

<details><summary>What is a SplitNumberPerChannel?</summary>

Now we need to set the SplitNumberPerChannel parameter. This is a vector parameter which means it is made up of 4 parts which is often used for colors (e.g. RGBA) but can also be used to store data. Tekken 8 uses this property to identify and tell the game what values to isolate from the ID Map color channels and set to the appropriate ID numbers. If this parameter is not aligned with what you are using in your ID mask then it's very likely your colors will be messed up or not even work at all.

Insert Image of SplitNumberParameter

If we take the information from Example A which had 1 mask in each of the RGB channels and none in the A channel the split number parameter would read:

|Channel|Value|
|--|--|
|R|1|
|G|1|
|B|1|
|A|0|

I prefer to write this in this format RGBA 1110 and will refer to it like this for the rest of this document.

If we look at example B we had 1 mask in each of the R and G channels with 2 in the B channel and none in the alpha. The SplitNumber would be RGBA 1120.

I have an emulated master material with preset_materials you can reference and view in the editor if you want to use them: [Emulated Materials](https://github.com/CDDTreborn/Tekken-8-Resources/raw/refs/heads/main/Materials_v3.7z)

That's pretty much all you need to do with regard to the material instances. Just know that as far as I know, only the MI that are used for the main characters, their items, and the avatars are colorable. I also haven't done a lot of extensive research on the avatar materials yet so I recommend sticking with the main character materials. Additionally, we cannot use character materials with cloth physics.

</details>

<details><summary>What is a CI?</summary>
The CI is a Customization Item Asset used in the game to override parts of a material instance so that the player can customize their character or item. 
You can use Fmodel to look up the CI for an item: Content / Character / Item / Customize_Item / (char abbreviation) / (slot category) / CI_. These items allow you to swap out an existing material that is assigned to a mesh, set default coloring options for the item, change some of the material parameters like roughness or metallic and turn on or off IDs. In the community there are two ways of approaching this item...create a custom one yourself or using peek's python scripts to import a game one then edit that. I only know how to make custom ones.

</details>

<details><summary>How to set up the CI</summary>

A CI is primarily two parts: AssignPerMaterialArray (Material Assign) and the DesignAssignSlotArray (Slot Assign)

<details><summary>Screenshot</summary>

![image](https://github.com/user-attachments/assets/7b7e8f1c-1431-4300-9796-719119550473)

</details>

When you make a custom CI, you will notice that there are "+" next to each array and nothing under them. Since the purpose of this asset is to override existing stuff, it makes sense that it will do nothing if you don't give it anything to override, and the slot will become uncolorable. This is helpful when making non-colorable mods; in Tekken 7, if we did this, the user could still try to color the mod and cause the game to crash.  

Before I go into detail, I will go through the process of what happens in this asset.

BLUF: The Assign per Material section provides an index/array for you to set the material to be colored or override an existing material. Within this index is a DesignAssignArray that allows you to set the color and other parameters per ID, decide which IDs will be colorable, and assign them to a color slot. It is important to note that IDs go from 1-16 but indexes go from 0-15. Repeat this process for every material you want to be included in your CI except for references to in-game skin material instances.


But we're here to override so let's start with the Assign Per Material Array.

Press the "+" to create a new index. 
<details><summary>Screenshot: Assign Per Material Array </summary>

![image](https://github.com/user-attachments/assets/d793a54b-bb97-44f5-80a2-15a177102b21)

</details>

Once that's open and set then it's time to start setting up the index.



CI - DesignAssignArray...

Additional setup to make things look better in game...




