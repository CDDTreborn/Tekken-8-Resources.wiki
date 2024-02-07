# Introduction
At the current time we have some limitations but i'll explain what options we currently do have.

## LIMITATIONS:
1. No edits of umaps via hex. The T7 method is obsolete in T8
2. Can't add any objects directly to a level/umap. It will crash.
3. Filtering out assets via blueprint might be possible but not successfully accomplished yet

## OPTIONS:
1. Replace levels with empty levels.
2. Load assets into a level by spawning thru the level-blueprint
3. Stream sublevels.

## Pre-requisites:
1. Basic understanding of levels and blueprints in ue5. 
2. Ability to seek to extrapolate the information here to make things specific to your desires.

## Quick Tips
1. Use Fmodel to get all of the stage names and locations
2. You can load the stages in fmodel to get an idea of what they contain
3. You can search the asset data section to look for specific components and location info.
4. Have patience with the process and yourself. 

# Option 1 - Replace levels with empty levels.

1. Create an Empty Level
<p align="center">
<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/71516211-5970-4e42-9885-12d908a8b4d2>
</p>
2. Save the Current Level As the name of the level you want to replace and place it in the correct folder. For Example: You want replace the npcs from Urban Square. The mobs are in the ST01_Mob_1 map. Save this empty level as ST01_Mob_1 and place it in correct folder. In this example its Content > Stages > ST03_NeoCity > Sublevels
3. Save, package, and you're done. Whatever was in that sublevel is now gone in your game. 

# Option 2 - Using the level-blueprint

1. Create an empty level and set it up like instructed in Option 1. 
2. Create a blueprint, select the Actor class, and give it a name like BP_NewObject
3. Open the blueprint and select add static mesh component. On the right you can pick which static mesh you want to be loaded. You can set its relative position or keep it at 0 and set the position when it loads into the level.
4. Open the level blueprint for the empty level. 
<p align="center">
<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/593f7359-7f5c-430a-a402-5da65dfcec03>
</p>
5. In the Level blueprint spawn your bp that contains the static mesh. _The image below is a temporary example pulled from UE docs._ You will need to set the location and other stuff but essentially any blueprint actions should work.
<p align="center">
<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/2f758622-453d-4844-a336-74365ad32b0e>
</p>

6. Compile and Save the BP. You can test it by hitting the play button in the editor.
7. Make sure to include all relative assets in a chunk.
8. Save, package, done

# Option 3 - Stream levels

1. Create an empty level but this time save it in the main folder for the stage: Content > Stages > ST03_NeoCity. This will replace the persistent level and allow for us to determine which sublevels are loaded when we pick a stage.
2. Create the sublevels we want to load. Follow the same process as Option 1.
3. Once the sublevels are done we need to set them as streaming. Make sure you have the persistent level as loaded. 
4. Go to Windows > Levels. Click on the levels drop down and choose add existing. Select all the levels you want to be streamed in.
5. Once you have all the levels you want then select them all and right-click and set the streaming mode to Always Loaded.
6. Make sure to not include any of the empty sublevels when packaging. I use the data asset method, make sure the include directories is off then select each persistent level in the explicit assets array. You can also right-click and assign to a chunk each of the persistent levels you want loaded. I prefer the data asset method for this because i can quickly add or remove assets to chunk from one location.
7. Save, package, done.