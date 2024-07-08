# How Coloring works in T8

## Intro to the Assets

Item Prefab (IP): Consists of 3 assets: Base Item (BI), Base Character Item (BCI), and Customize Item (CI). This works similar to the CCI in Tekken 7.

Customize Item (CI): This asset holds the data for the slots and default attributes for IDs within identified Material Instances (MI).

Material Instance (MI): This is the instance of your material shader and is made up of the textures to color you models including the ID and Pattern textures. This also has the SplitNumberPerChannel parameter which tells the game which IDs to use and what color values to register from each channel. This also includes the ID Parameters for default colors, and additional details.

ID Texture: This is a four-channel texture which is used to mask off regions of texture to specified areas. Each texture can hold up to 16 different ID masks (4 per channel). Each channel is black and white and depending on the number of IDs that are to be assigned to the channel the values required to be used will change.

<details><summary>More Info on ID Texture setup. </summary>
 
IDs are split into 4 groups of 4 per channel.

| Channel | IDs |
|-|-|
| Red | 01-04 |
| Green | 05-08 |
| Blue | 09-12 | 
| Alpha | 13-16 |


This is how hues are set based on the number of IDs being used in the channel. I’ll use the R channel as the example (IDs 01-04)
| No. of IDs Used | ID 01| ID 02 | ID 03 | ID 04 |
|-|-|-|-|-|
| 1: | 1.0 | 0.0 | 0.0 | 0.0 |
| 2: | 1.0 | 0.212 | 0.0 | 0.0 | 
| 3: | 1.0 | 0.397 | 0.089 | 0.0 |
| 4: | 1.0 | 0.521 | 0.212 | 0.05 |

</details>

## The flow of information.

Dev determines how many IDs they want to use for specific material and sets the values in each channel accordingly. The number of IDs they want to use per channel is set in the material instance SplitNumberPerChannel parameter. If used, the detail normal and colors for the IDs will be set in the material instance. Once the material instances is set the dev will add the material instances to the CI in the AssignPerMaterialArray section. This acts like an override and can change the default color or detail info of the material instances or just repeat it. This also allows the Devs to assign an ID to a specific color slot starting from 0 to infinity. Once the AssignPerMaterialArray section is complete then the Devs will set the DesignAssignArray section and set the info for the color slots in the order they are defined in the AssignPerMaterialArray section. This CI will be referenced in the appropriate IP. You will pack up the mod with the necessary assets and have fun in game or test to see if everything is working as planned.

## Examples:
<details><summary>Example 1:</summary>

One material called MI_CH_ExampleA with 5 IDs. 2 in the Red channel, 2 in the Green channel, 1 in the Blue channel, and none in the Alpha channel.

### Texture Setup
| ID | Channel and Value |
|-|-|
| ID 01 | R: 0.212 |
| ID 02 | R: 1.00 |
| ID 05 | G: 0.212 |
| ID 06 | G: 1.00 |
| ID 09 | B: 1.00 |

Note: When not using the alpha channel be sure the ID mask still contains an alpha channel that is full black. If you are not able to do this before importing your texture to UE5 then you can set the Max Alpha to 0 in the texture editor window within UE5.

### Material Setup
SplitNumberPerChannel
| Channel | Number |
|-|-|
| R | 2 |
| G | 2 |
| B | 1 |
| A | 0 |

Within each ID area, set the colors you want to use, detail normal maps and their uv scale, and any other parameters. Leave all IDs not in use blank.

### CI Setup



</details>
