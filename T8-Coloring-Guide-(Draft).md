

Step 1: Create a proper ID Map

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


