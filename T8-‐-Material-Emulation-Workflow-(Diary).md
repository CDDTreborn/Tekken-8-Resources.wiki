# Introduction
In normal UE development you can make your own materials and they will work as well as you create them. In modding, we are governed by the way the developers made the materials and can then make alterations based on the initial structure. This can be very confusing if you have never modded or only done your own developments. This guide is focused on Tekken 8 modding but may be useful when working with other materials.

# Basic Info

I can try and explain how materials work but it's much easier to go to the source: https://docs.unrealengine.com/5.2/en-US/unreal-engine-materials/

# Dirty MI

Now that you know a bit more about how UE handles materials we can look at how to use that info when modding.

With UE we can rely a lot on references and UE's assumptions. So if we look at a MI that has a texture parameter. That is simply telling UE/T8 to go to the path referenced in the MI and load the texture then apply whatever changes or calculations are set in the MI parameters. UE pulls that path information based on where it is placed in the folder structure.

Let's say in-game there is a texture called _T_CoolestTextureEva_C_ and it's located at Content > Universal > Shared > uni. In our editor we need to create that same folder path and place a texture asset called _T_CoolestTextureEva_C_. The in-game picture can be a giraffe and our editor picture can be just a black square. When we load the game with our MI and the reference it will load _T_CoolestTextureEva_C_ and it will be a giraffe. 

BAD: Content > Universal > Shared > uni > T_CoolesttTextureEva_C

BAD: Content > Universal > Shared > T_CoolestTextureEva_C

GOOD: Content > Universal > Shared > uni > T_CoolestTextureEva_C

Another thing we can use as modders is the fact that UE assumes the parent material is properly set up and verifies it at runtime by working or not. What t














