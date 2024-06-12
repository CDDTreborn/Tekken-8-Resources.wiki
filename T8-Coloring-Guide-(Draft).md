# Using reference to In-Game material instance (MI) and Customize Item (CI)

## Step 1: Identify the SplitNumberPerChannel

<details><summary>How to Find the split channel in Fmodel</summary>

1. Navigate to the SK you want to look at and double click on it. 
2. A new window will open up that shows the SK with a listing of materials on the bottom left of the window.
3. If you select one of the MI listed the information about the MI will change on the right side of the window.
4. Look for the SplitNumberPerChannel on the right side. It will have a colored box beside it. Hover over the box and it 
will show you the breakdown. For example: R: 2, G: 2, B: 0, A: 0.

This same process can be done by navigating to a specific material instance. It will just show the material by itself instead
of the SK and the other MI on the SK.

Another option is to look at the data of the MI. When you click on an asset in Fmodel it will open up another window if the 
asset can be viewed but it will also open up the data for the asset in the section right next to where you clicked on it. If 
you started by looking at the SK you will need to look through the data for the MI which will have a link. You can then click 
on the link and a new tab will be created showing the data for that MI. You can search for "split" to locate the SNPC values.

Of course if you started at the MI just search the data for "split" since you are already at your destination.

Note: Not all MI use the SNPC parameter and in those cases the default ID map is typically just full red (1.0). 
</details>

## Step 2: Create a proper ID Map

<details> <summary> T8 ID Map Breakdown </summary> 

In tekken 8 the ID maps are used to identify different areas to be colored, excluded, and textured (detail normal maps, roughness, 
specular, etc.)

ID maps are channel packed so that each color channel plus alpha (RGBA) can be utilized individually to color items. As a result 
our color choices per material have gone from 4 in T7 to 16 in T8.

The ID maps are aligned with a SplitNumberPerChannel (SNPC) parameter that assigns a value of 0,1,2,3,4 per color channel. Based on the 
number assigned to the channel a specific hue will be triggered to be applied to a specific ID region.

The SNPC to Channel hue correllation that i've found so far is below: 

    SNPC: ID01 / ID02 / ID03 / ID04
    0: 0.0 / 0.0 / 0.0 / 0.0
    1: 1.0 / 0.0 / 0.0 / 0.0
    2: 1.0 / 0.212 / 0.0 / 0.0 
    3: 1.0 / 0.397 / 0.089 / 0.0
    4: 1.0 / 0.521 / 0.212 / 0.05

I have created some blender node groups to help with setting up a T8 ID map. Also note, I am still working on the math for this
so these numbers may get updated or a better process will reveal itself. But for now these have worked well. You can set this 
manually by isolating a channel and then adjusting the Value to these numbers (HSV = Hue Saturation Value).

The values per channel may change but the ID numbers do not.

    R: ID01 - ID04
    G: ID05 - ID08
    B: ID09 - ID12
    A: ID13 - ID16

So one of the most basic SNPC would be RGBA/1000; Only ID01 is being used. The colorable parts would be full red and the rest black.
Also note, that this image should also appear to be blank because the alpha would need to be set to 0.0. If you look at per channel
you will then see that BGA would be black and only colorable parts of R would be white. If you aren't using a proper image with
an alpha channel then the ID map you create will be RGBA/1001 which tells the game you have map that references ID01 (specific 
parts and ID13 (completely filled white); this may not give you the results you are looking for. 

So the easiest SNPC to utilize would be one that is RGBA/0001. This is simply a full black texture.

</details>

## Step 3. Identify the Colorable Slots in the Customize_Item asset (CI)
<details><summary> How to identify the colorable slots</summary>

When looking at the CI it is essentially split into two sections: DesignAssignArray and PerMaterialAssignArray(?).

The DesignAssignArray is used to set the default color for a particular indexed colorable ID. This section is best to be completed after setting up the PerMaterialAssignArray.

Setting up the PerMaterialAssign Array.

Add an array item and select a material instance that is included on your mesh that you wish to be colorable. Then add 16 items to your index array (0-15). Note: Indices start at 0 so ID01 is Index 0 of the array.

Now, based on your ID Map and SNPC you will start to setup the coloring.

As an example lets use a MI_ch_example_A.

- SNPC: 2222
- All IDs are colorable.
- In the CI perMaterialAssignArray you will set the color for Indices 0-1, 4-5, 8-9, and 12-13.

You also need to setup the color slot index to make sure it's properly set to a selectable color slot. In this example we would set it up as follows:

ID - Index - Slot
01 - 0 - 0
02 - 1 - 1
05 - 4 - 2
06 - 5 - 3
09 - 8 - 4
10 - 9 - 5
13 - 12 - 6
14 - 13 - 7

Make sure to check the following boxes for each color index. For all non-colorable slots do nothing.

Now let's add another MI called MI_ch_example_B.

- SNPC: 3,2,4,1
- Colorable IDs: 01-02, 06, 09, and 11.
- In the CI perMaterialAssignArray you will set the color for Indices 0-2, 4-5, and 8-13.
- You will only set the color slot index for the colorable items. Keep in mind the slot index will now continue from where the previous material left off (7)

ID - Index - Slot
01 - 0 - 8
02 - 1 - 9
03 - 2 - NULL
05 - 4 - NULL
06 - 5 - 10
09 - 8 - 11
10 - 9 - NULL
11 - 10 - 12
12 - 11 - NULL
13 - 12 - NULL

Once the material IDs are all set then you need to go back to the DesignAssignArray and set the default colors. Make sure that the colors you set for each index match the slot index you set up in the 

</details>

## Step 4. Setup your MI

<details>
<summary>
</summary>
</details>

## Step 5. Chunk your mod for use
<details>
<summary>Data Asset Label Method
</summary>
</details>
<details>
<summary>Right-Click Assign Method
</summary>
</details>


