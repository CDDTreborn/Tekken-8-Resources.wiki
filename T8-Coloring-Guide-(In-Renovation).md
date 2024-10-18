# How Coloring works in T8

**BLUF:** Tekken 8 uses an ID system to establish up 16 specific areas of control per material instance to apply color or other specific details through a set of material functions in unreal engine. This ID system is the foundation of the coloring system within the game and has allowed the devs to significantly increase the quality and control of the materials used.

If that didn't explain everything you need to know then keep reading.

**What is a mask?**
- A mask is as simple as it sounds. It covers or masks something. In texturing we use black and white masks to show what areas are being covered; Black is not covered at all, white is fully covered, and anything in between is varying degrees of opacity. In textures we can use this to isolate specific areas of the texture so we can put whatever we want there without affecting the rest of the texture. In Tekken 8 we get to use up to 16 masks total per texture compared to the 4 we could use in Tekken 7 which can significantly decrease the amount materials needed to get the same or better results. It does this, by utilizing channel packing and giving the devs up to 4 masks per color channel.

**What is a channel?**
- Every texture is made up of 4 channels: Red, Green, Blue, and Alpha. These channels are just pixels with values between 0.0 (black) and 1.0 (white). When these channels are combined we get colored images with or without transparency. If a texture does not have transparency then the alpha channel is default to full white (1.0) even if you can't select it.

**How do masks and channels work together?**
- This is where things get a little tricky but once you understand the concept it should get easier again. In Tekken 8, we get to use up to 4 different masks per channel. The game differentiates the masks in the channel by their particular values. A person using this technique for themselves can in theory pack even more masks into a channel by establishing more values but that's not us...we're modders; which means we have to stay within the game's structure and design for now. Here's how it works mathematically.

If a user wanted to use a single mask in a channel they would set the mask to have a value of 1.00. Easy.
If the user wants to use four masks in the channel they would need to establish 4 different values per each mask.
Since we are modders we need to use the values the devs set in order for us to use the devs system for coloring. I've gone thru many textures in the game and after all of my research if figured out what the values are depending on how many masks will be used in a channel. The chart below is showing what values are depending on how many masks per CHANNEL..not in total.

| No. of Masks | 1 | 2 | 3 | 4|
|--|--|--|--|--|
| 1 | 1.00 |||
| 2 | 0.212 | 1.00 |
| 3 | 0.89 | 0.397 | 1.00 |
| 4 | 0.05 | 0.212 | 0.521 | 1.00 |




## How ID Maps and ID Masks work and function in Tekken 8

**BLUF:** ID Masks are values of grey areas established in a textures color channels that can be used to apply details to a specific area of a mesh. ID_Maps are the combination of the masks into a single, channel packed RGBA texture.

### ID Mask

A 
### ID_Map: 

This is a texture made of up to 16 separate color masks which are used to assign color or additional details to a mesh. This texture relies on channel packing to function. Channel packing allows a user to treat each color channel and the alpha channel as a unique image independent of the others. Each channel is a black and white image that can contain values between 0.0 (full black) and 1.0 (full white). 
When viewing an ID_Map you will see the combination of all the masks in each channel. For example, if R channel and G channel have masks where parts overlap then when you look at all the channels combined you will see areas that are red, green, and yellow where overlapped. If you have a texture with nothing in the alpha channel, when you look at it, you will see nothing even though there are masks in the other channels. 
When setting up your ID_Map, keep in mind that within the channels you cannot have overlapping grey areas and the channels overlap each other with the R channel at the bottom and the A channel at the top. This precedence allows you to set a base color for an item within the R channel and then a design pattern overtop of it in the G channel with a trim around the whole thing in the B channel. This is good to remember because when colors border each other they may try to blend and that could impact the clarity and accuracy of the mask when put into the game. 
Lastly, you need an alpha channel even if you’re not using it. You can set the alpha to 0 in the texture editor within UE5; however, I’ve found that importing a texture with the alpha channel already established before import has much better results.
Before you start assigning shades of gray to parts of your channels you need to decide how many IDs you want to use per channel. I’ve created a chart to  help with setting up what values to use based on your desired amount of IDs per channel.

