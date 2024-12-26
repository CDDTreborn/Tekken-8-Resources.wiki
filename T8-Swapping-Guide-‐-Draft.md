Objective
This is a guide to help people mod using the swapping technique. Swapping is a simpler mod that tells the game to load a different asset than it normally would. 

Pre-Requisites
Before you get too far, please make sure you have the following already set up and working. You can check the main page of my wiki for setup information and links to other prerequisites.
- UE5 Custom Build
- FModel
- Tekken 8 on PC
- Koenji's Tekken Project

Breakdown of the Process

In Tekken 8 there is hierarchy of assets and how they get loaded.
CS_ (Customize Set) are the default presets. They contain references to Item_Prefabs and are static, so the player can't change or alter them. These result in full outfits like the player would make in the customization mode.

IP_ (Item Prefab) are assets that tell the game to load assets that are defined to specific categories like Upper body, Lower Body, Head Items, Accessories, etc. The IPs reference 3 types of assets: BI (Base Item) BCI (Base Character Item) and CI (Customize Item). This is one of the simplest assets to deal with but also very important.

BCI (Base Character Item) is a very simple asset. This asset identifies the Figher ID number and in some cases it contains special assets that help the game fit upper and lower bodies together. In most cases you won't have to do any type of filling in and just create it.

BI (Base Item) is the asset where we reference the Skeletal or Static Meshes, Position ID, and if it is a common item.

CI (Customize Item) is the asset that allows the devs to dynamically change a material instance applied to a mesh and/or setup how a player will be able to color the models in-game.

It's important to note that when I say that the asset references something else that what is being referred to is the path of a certain item. For example (completely made up)

CS_bob_DemoModel
Contains references to a Face, Hair, and a Full Body IP.
- Content/Character/Item/Item_Prefab/bob/fac/IP_bob_fac_1p
- Content/Character/Item/Item_Prefab/bob/har/IP_bob_har_1p
- Content/Character/Item/Item_Prefab/bob/bdf/IP_bob_bdf_1p

IP_bob_fac_1p
Contains references to the BI, BCI, and CI
- Content/Character/Item/Base_Item/bob/fac/BI_bob_fac_1p
- Content/Character/Item/Base_Character_Item/bob/fac/BCI_bob_fac_1p
- Content/Character/Item/Customize_Item/bob/fac/CI_bob_fac_1p

This setup would apply to each of the IPs referenced in the CI.

It's important to understand how it works so you don't do too little or too much work when building your mod. At this point, the majority of the assets we are dealing with are just information. In T8 we have to create the assets or dummy versions of them to load the reference information into them. 

To do this, we need to match the environment in the custom UE to how it is in the game. We can use Fmodel to see the game's structure. In the examples above I made a fictional version of the paths. If those paths don't exist in your project (most won't) you will need to create them. Be very mindful to match everything exactly because misspelling or missing a folder in your reference will send T8 on a wild goose chase that will either cause the game to infinitely load or just crash. Once you create the proper folders, create your reference asset and place it there. If it's an in-game asset then make sure it matches. If it's an asset from a mod you will do the same but need to match the way the previous modders set things up. Using koenji's project you just r-click on a blank place in the Content Browser window and select the asset type you want.

So now that you know how to make a reference and have a general idea of what's happening here is a quick example of how a swap mod would be setup.

A Customize Set mod to change bob's InGameA set to tim's outfit and hair with glasses item loaded.

- CS_bob_InGameA
- IP_bob_fac_InGameC (In Game Face for bob)
- IP_tim_har_InGameC (In Game Hair C for tim)
- IP_tim_bdf_InGameDLC (DLC Full Body item for tim)
- IP_cmn_gla_InGameA (Common glasses item A)

You would create all four assets. Make sure they are all in their original places to match the game. You will need to fill in the CS but not for the IPs because all we need from them is the reference information that tells the game to load those when we choose CS_bob_InGameA. Load the IPs into the CS. Package the mod and only include the single CS file. Done.

A Item Prefab 


