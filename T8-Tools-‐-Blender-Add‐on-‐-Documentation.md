
# T8 Tools – Blender Add-On

This is a growing and evolving tool I designed to help me with modding Tekken 8; however, many of it's function can be applied to other tasks in Blender and will eventually branch out as necessity guides invention. This documentation will go over the features and their use.

# ⚡ Baking Tools
<details>
<summary>Texture Baker and Batch Map Baking</summary>

# ✨ Texture Baker
Texture Baker automates baking consolidated texture maps (RMA, MRA, OBD, TSE, Color, ID, Normal, etc.) from your materials using a temporary node setup. 

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/ddf73792-5e4b-4c96-9acc-3c72dfc5fdc8" />
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/190798ac-ac5b-45ae-8c1b-98e23e6e3a27" />


## Type:
Choose the texture map type you want to bake:
- **RMA** – Roughness / Metallic / AO  
- **MRA** – Metallic / Roughness / AO  
- **OBD** – Opacity / Black / Dirt  
- **TSE** – Translucency / Specular / Emissive  
- **Normal** - Normal Map (OpenGl)
- **Color/PC** - Base Color with Alpha
- **ID** - ID from Base Color (manual switch) or ID System (see ID System for more info)
- **Diffuse/Grey** - Base Color, no Alpha. When selected an option to convert to greyscale is available.

## Image Resolution:
- Set width and height of baked texture

## Build / Refresh Setup
- Sets up temporary nodes in the material shader based on the type selected. This provides an opportunity to make adjustments prior to baking.
## Bake
- Bakes the texture according to the type and resolution. Texture gets suffix based on type and is named based on the active object. More than one object can be baked at once but make sure the active UVs don't conflict for best results. You can use the "Consolidate UVs" feature to assist with that. Bakes are not automatically saved, in image viewer save the textures.
## Clear Temporary Nodes
- Removes the temporary nodes created. It only will clear from objects that are selected.

# ⚙️ Setup Requirements & Notes

- Works best when the material contains a **Principled BSDF**.  
  If you use a custom shader group, route outputs into a Principled BSDF → Material Output.
- Materials without a Principled BSDF are skipped.
- All mesh objects must have at least one UV map.
- Remove UV overlaps for clean results.
- **RMA AO** option is slower and AO tweaks must be done in the temporary node group.
- **OBD:**  
  - B-channel defaults to **0**  
  - For Dirt maps, press **Build**, connect Dirt → B, then Bake.
- **Color (PC):**  
  - Alpha channel is included → useful for decals.
- **ID map:**  
  - Same logic as Color but without alpha.  
  - Feed ID masks into Base Color manually.
  - Looks for ID output if using the ID system feature.

# 📝 Baking Instructions

1. Select all mesh objects to bake.
2. Choose the map type.
3. Set the resolution.
4. Press **Build** (optional) to preview or edit.
5. Press **Bake**.
6. Save the generated image.
7. Press **Clear Temporary Nodes** when finished.

---

## Batch Map Baking

Allows batch map baking. Type specific settings will be inherited from the texture baking section. ID maps are saved as two files...a linear alpha and an RGB. Bakes are saved into a destination folder. 

<img width="378" height="300" alt="17678107127944889571135625479052" src="https://github.com/user-attachments/assets/21ce24be-af18-45e6-baea-76a689fe4c14" />

</details>

# ⚡ Quick Tools
<details>
<summary>Consolidate UVs, Quick Weight Transfer, Duplicate Material Cleanup, Modifier Pause</summary>

## Consolidate UVs
Creates a new shared UV map (default name **"Consolidated"**) for all selected objects.

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/4d6b1107-a8df-4cc4-9ea2-c4d6085a91f5" />

### Usage:
1. Select your objects.
2. Enter a custom name (or keep "Consolidated").
3. Enable **Override Existing** to replace a same-named UV map.
4. Press **Create / Pack UVs**.

All objects receive the UV map, and islands are automatically packed without overlaps.

---

## Quick Weight Transfer
Transfers vertex group weights from the **active** mesh to all selected meshes. Updated to no longer use modifiers for speed and ease of use. 

<img width="253" height="213" alt="17678084654622793970799301338709" src="https://github.com/user-attachments/assets/54ce416b-daf5-4adc-b8c0-6c1724aab5db" />

### Features:
- Clear Dest Weights First: Removes weights of all selected besides active for a clean transfer. 
- Vertex mode: Nearest Face Interpolated / Nearest Vertex
- Mix Mode: Replace / Add
- Ray Distance: Default to 10.
- Object Transform: Standard Default is on.
- By Name: Default wi4hout thus is Active Group

### Usage:
1. Select target objects first, source object last (active object).
2. Adjust settings if necessary
3. Apply the transfer.

---

## Duplicate Material Cleanup
Consolidates duplicate material instances.

<img width="243" height="96" alt="17678092266146902744300035962284" src="https://github.com/user-attachments/assets/0381a9d5-36ad-4138-b699-575b5e36a932" />


For example:

Material
Material.001
Material.002

→ All remapped to:

Material

To make a duplicate the new “primary,” rename it before running the tool (remove the numeric suffix).

---

## Modifier Pause

This tool will temporarily disable modifiers for selected objects and let them be restored to help when multiple modifiers effects cause system lag or visibility issues when editing objects.

<img width="242" height="256" alt="17678103069343668403089168810904" src="https://github.com/user-attachments/assets/3cbf4058-e650-4f4c-b584-b751f3ae5687" />


</details>

# ⚡ Image Tools

<details>
<summary>Image Tools</summary

## Collect Images

Save all textures utilized in a material to help with export.


<img width="200" height="117" alt="17678094243414036061712708763669" src="https://github.com/user-attachments/assets/4f3aa69e-2bc8-4092-89f3-aecb3ce1019f" />

## Features: 
Depending on the Shader setup, it can be difficult making sure all relevant texture maps are exported for use outside of Blender. This option lets the user select a mesh and then select a destination folder for textures. The add on will cycle through every material on the selected mesh objects and save them to the identified folder. 

### Usage:
1. Select your objects.
2. Hit Collect Images button.
3. Navigate to a desired folder or create a new one.
4. Once the folder is chosen the addon will put all the textures within that folder.
NOTE: It does not change any of the texture setup on the model. If you wanted to use a texture from the destination folder you would need to set that up manually within the material node setup.

The addon should not create duplicates and only save or include unique images.

</details>

# ⚡ Mesh Tools
<details>
<summary> Blend Mode Switch, Rig Matcher, Multires Pipeline</summary>

## Blend Mode Switch

<img width="244" height="155" alt="17678083379043055609949020675566" src="https://github.com/user-attachments/assets/c91ed23a-47b2-46ea-bc06-0b5fc66c8a03" />

Changes the blend mode for all selected objects.

Compatible with **Blender 3.6 → 4.5 LTS**.

---

## Rig Matcher

Copy the rest position of one identical rig to another as a pose which allows deformation of a parented mesh object. Since its a pose its non-destructive.

<img width="259" height="272" alt="17678099944304324146802020913034" src="https://github.com/user-attachments/assets/f91397a0-6af2-4ed8-8c07-b56fdcf3e926" />

---

## Multires Pipeline

(Experimental) In development to help expedite certain multires tools.

<img width="242" height="256" alt="17678103069343668403089168810904" src="https://github.com/user-attachments/assets/96706d6f-5794-4ee5-88b8-5cd52779e72c" />



</details>

# 💼 Compatibility

Fully compatible with:

- **Blender 3.6**
- **Blender 4.0**
- **Blender 4.1**
- **Blender 4.2 LTS**
- **Blender 4.3**
- **Blender 4.5 LTS**

The add-on auto-adapts to version-specific node and material differences.

---

# 📘 Documentation


