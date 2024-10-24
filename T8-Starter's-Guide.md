This guide aims to get you started with modding T8 and setting up any necessary software.
# Pre-Requisite Software


[Visual Studio (Community)](https://visualstudio.microsoft.com/downloads/)

[.Net 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

# Install Custom UE5
Pre-compiled Alternate Link (Courtesy of Stoner backup of Misberave): https://drive.google.com/drive/folders/1TUmRc7qTq1xTUkGcWnPz6-2KuA4RTPOf

Pre-compiled version: [Part 1](https://mega.nz/file/YiEUnK6S#hV7SmvrWHnuM34Dx5Qmqc0kAaxrWCBfULOMOYpEE2DM)
[Part 2](https://mega.nz/file/p6dHnRAB#zKuRJptHd0L8fUrYH41j62RwjT-QMgkQz3sDhdwF2yM)

*NOTE: I moved the hosting of files to mega.nz and it may have a daily download limit of 5gb. Each part is just under 5GB if you don't have an account with them.

<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/7da50b1a-d4e5-45e3-8e25-0cef9ef9f61e width=50% height=50%>

Once the files are unzipped your engine is essentially done. No need to build or compile you can just use it. It's advised that you save it in a base directory like C: or G: to avoid long file path names in the future. 
The exe for the editor should be here: (Location and folder you saved the engine to)\Windows\Engine\Binaries\Win64\UnrealEditor.exe

# Setup UE5
| | | |
| -- | -- | -- |
| 1. | Download a pre-built project ([Koejni's Project])(https://github.com/koenjicode/Polaris-Project) or create a new one when you start up the editor. NOTE: When opening the pre-built it will say some things are missing. Just say OK and then it will look like it does nothing for a while. Be patient and wait till it opens up, it's building some stuff in the background. I'd give it a good 15 min at least. | |
| 2. | Go to project settings. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/b14c2d60-66a2-4fb8-9914-8ad5821d6087 width=50%> |
| 3. | Search for "chunks" and make sure "Generate Chunks" is checked. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/8af70182-4b29-409b-825d-940ac2886224 >
| 4. | Select Packaging under the Project Section on the left side and make sure "Use Paks" and "Use Io Store" is checked. Also make sure the "Build Configuration" is set to "Shipping" | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/bb24a9d8-25cd-47cd-8dac-92ffaebe0011> | 
| X. | Search for "materials" and make sure "Share Material Shader Code" is NOT checked. | ![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/ff31fee4-19de-41c5-9b9a-d021f5b30c38) |
| X. | Go to editor preferences | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/62473128-8931-4ba6-a449-950d77702aeb width=50%> |
| X. | Search for "assign" and make sure "Allow ChunckID Assignments is checked. | ![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/09e9d8a5-f93e-4cab-bc47-c63c81ad0a40) |
| X. | Now perform an initial package. The first time takes the longest so it's best to just get it out of the way before you start modding. This will also let you know that everything is set up and working.
| X. | To package, Go To Platforms > Windows > Package Project. NOTE: Make sure the package mode is set to "Use Project Setting (Shipping)" or Select "Shipping". | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/e94d2a0c-6486-4df0-877c-9eebfcb9621a> |
| X. | Set the save folder to your root project folder. In my example, the project is called "MyProject". If you are using Koenji's project it is called "Polaris" | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/40fdc59e-a6c4-492d-8428-ea96b136c5dd> |
| X. | A small box will show up in the bottom right to show that your packaging is in progress. You also have the option to cancel the process at any time. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/f797983d-62c3-4ca8-9851-84764cb5c207> |
| X. | If you want to watch the progress you can open up the "Output Log" Window. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/821608ee-0870-4e69-81ea-e05b694b9ccf width=50% > |
| X. | The Output Log is where you may able to identify errors and also confirm that the build was successful. For me, I watch it because I'm impatient and I"m eager to see it finish XD. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/97bf0efe-b957-4259-aa59-6aa261aa180d> |
| X. | Once the package is done, go to the folder that you selected. The path to your cooked mod files will be: (Your Project Name)\Windows\(Your Project Name)\Content\Paks | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/8da1fd2e-fa6a-4833-bec3-ccbde8812645> |

# Add basic resources to your project

| | | |
| -- | -- | -- |
|1.|Add SKT_CH_base_msl and SKT_CH_base_prp | Download and unzip [MSL_PRP_SKT](https://github.com/CDDTreborn/Tekken-8-Resources/raw/refs/heads/main/MSL_PRP_SKT.7z). Copy the folder that says "Content" and (using Windows Explorer) paste it into the root folder of your project. Note: It's the folder where your .uproject hangs out. | Why: Tekken 8 uses a master armature/rig for the two different types used in the game: msl and prp. Whenever you import a custom model you will need to reference these SKT depending on what you're doing.|
|2.| Add Master Material (optional) | Download [Materials_v3_1](https://mega.nz/file/NmURwC5B#wXKOwzJbKFe1nroXtJmnOV1uCysASiMTzb4ubGLMNLg). Unzip then copy and paste the "Content" folder into the root folder of your project.| Why: When modding Tekken 8 we reference material instances to use with our mesh. Two primary options are available: Use a dirty MI or an emulated MI. A dirty MI is a working material instance but you can't view it in editor and an emulated MI is one that a person has reverse-engineered so that it functions in full or part in editor as it does in game. This is for the emulated option.|


## Pre-requisites
1. [Fmodel](https://fmodel.app/) or [Umodel](https://www.gildor.org/en/projects/umodel) [Umodel with UE5 Materials Setup](https://github.com/CDDTreborn/Tekken-8-Resources/raw/main/umodel_win32_t8.7z). These tools allow you to extract assets from the game but also provide a look at the folder structure of the game. [FModel Setup Guide](https://github.com/CDDTreborn/Tekken-8-Resources/wiki/T8-Resources-%E2%80%90-FModel-Setup-and-Basic-Use.)

2. [Blender PSK Import Addon](https://github.com/CDDTreborn/Tekken-8-Resources/raw/main/io_import_scene_unreal_psa_psk_280%20(1).7z). To install, unzip from the folder, due the typical blender install method, but choose the extracted .py file when you hit the Install option.
3. If you have not set your Blender for Tekken modding, go to [TekkenMods.com Custom Mesh Guide](https://tekkenmods.com/guide/51/importing-custom-meshes-to-tekken-7-using-blender) and scroll down to the Working in Blender section. Follow the instructions to fix Blender FBX export issues.

## Base SKT from Fmodel to Blender


1. _In this example, I'll be using Fmodel._ Navigate to Content > Character > Item > shared > skeleton. Then right-click and save SK_CH_base_dummy_msl as psk. Repeat for SK_CH_base_dummy_prp.

<details><img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/edac48c5-40c6-4932-8951-3c5feac203f6 width=50%>
</details>

2. Upon successful export you will see a message at the bottom saying "Successfully saved and a link to where the export was saved to. If you don't see this box then click on the little white arrows at the bottom of the window. If failed, check the troubleshooting section (insert link).

<details><img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/1aaf4205-7344-4b77-9643-6bc0afa520a9></details>

3. Open Blender and import SK_CH_base_dummy_msl.psk and SK_CH_base_dummy_prp.psk using the .psk addon. These are my import settings. Reorient Bones: OFF, Split UV data: OFF, Don't invert root bone: ON, Scale down: OFF, and sRGB vertex color: ON.

<details><img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/cde5cc20-c695-4cc1-8cb5-75ad6fb490ab></details>

4. Set up your Blender scene for export. In the Scene Tab of the outliner, Set the unit scale to "0.01" and length to "centimeters"

<details><img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/85e890bf-f737-46e5-b663-91b9e33717e4 width=50%></details>

5. At this point you should have done nothing to the mesh besides import so select the msl armature and rig. If new to Blender, the 3d view port is the main area where the mesh is and the Outliner is the section that shows list of all the elements in your blender scene. When selecting multiple objects in the 3d view then select the object, hold shift, then select the next object(s). If selecting multiple objects in the Outliner select the object, hold ctrl, then select the next object(s). NOTE: The mesh for the dummy SK we're using is just a tiny square so make sure you have it selected.

6. With just the armature/rig and the mesh selected go to File > Export > FBX

<details><img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/5191c4ee-f406-45a3-85e6-09331928eb35 width=50%></details>







