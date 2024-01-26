This is an example of how to replace a static mesh in Tekken 8. This guide assumes you know basic terminology about 3d modeling and unreal engine software and have or can attain any identified software.

Before we start, a static mesh (SM) is a mesh that has no bones assigned to it and a skeletal mesh (SK) is parented to a rig with bones. Both mesh can be animated however a static mesh is a very simple animation like being thrown or sitting on your nose; a skeletal mesh is typically used for things with a lot of movement like a person, a dog named Sugar, some clothing accessories, etc. A good thing to know is that an SM is typically recognizable in T8 because the asset starts or has "SM" at the beginning of the file name. 

1. Identify what you want to replace. In this example, I saw that Raven had some cool swords that might look better as loaves of bread.

<img src="https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/b05ac0f6-8a7d-4709-a368-bdf556c0e98d" width="25%" height="25%">

2. Locate the Mesh you wish to replace in the game and verify it's a static mesh. Link: (Add link to info)

<img src="https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/842c1cf3-8908-4261-b578-d49798cbd7e0" width="75%" height="75%">

3. Right-click on the mesh and extract the mesh as .psk
<img src="https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/12c99824-6c77-496e-8b57-d290c3901ca3" width="75%" height="75%">

If it's good to go, a link to the object will show up at the bottom of Fmodel.
![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/1fe14510-86fd-44b9-8f10-b944c1f66a46)

4. Import the game mesh to Blender. Find or create a mesh to replace it nd bring that into the same blend file. Use the game mesh to get an idea of what size the replacement should be. I typically size my in game mesh up to 1.0  if it imports smaller. 

Another good tip is to set the new mesh to have the same orgin point as the game mesh.

5. Once sizing is done the mesh is ready to go but materials may not be ready. Check out this link for more info: How to convert textures for use in T8.

6. Export as .fbx and make sure to only export the new mesh. If the custom mesh was rigged then unparent it before exporting. If you really don't want to do this then just export as .fbx with a rig and convert it to static mesh in UE5. Note: Naming is not important at this point.

7. Import to UE5. I use the settings below. Once imported, the mesh should indicate that it's a static mesh in your outliner. If not, be sure to convert it to a static mesh actor.

(insert image)
