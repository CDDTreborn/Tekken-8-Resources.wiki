This guide is aimed at getting you started with modding T8 and setting up any necessary software.

# Install Custom UE5
1. Link to full build instructions
2. Or download the pre-built version: [Part 1](https://drive.google.com/file/d/1724ggmrpdGmG1TSuhCj7cSNJiHG7rUKp/view?usp=drive_link)
[Part 2](https://drive.google.com/file/d/12F3lRWO1apSAC6PLo5L4q_bHUVXKPP5W/view?usp=drive_link)

<img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/7da50b1a-d4e5-45e3-8e25-0cef9ef9f61e width=50% height=50%>

# Setup UE5
|   |   |  |
| -- | -- | -- |
| 1. | Create a new blank project. | |
| 2. | Go to project settings. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/b14c2d60-66a2-4fb8-9914-8ad5821d6087 width=50%> |
| 3. | Search for "chunks" and make sure "Generate Chunks" is checked. | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/8af70182-4b29-409b-825d-940ac2886224 >
| 4. | Select Packaging under the Project Section on the left side and make sure "Use Paks" and "Use Io Store" is checked. Also make sure the "Build Configuration" is set to "Shipping" | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/bb24a9d8-25cd-47cd-8dac-92ffaebe0011> | 
| X. | Search for "materials" and make sure "Share Material Shader Code" is NOT checked. | ![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/ff31fee4-19de-41c5-9b9a-d021f5b30c38) |
| X. | Go to editor preferences | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/62473128-8931-4ba6-a449-950d77702aeb width=50%> |
| X. | Search for "assign" and make sure "Allow ChunckID Assignments is checked. | ![image](https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/09e9d8a5-f93e-4cab-bc47-c63c81ad0a40) |
| X. | Now perform an initial package. The first time takes the longest so it's best to just get it out of the way before you start modding. This will also let you know that everything is set up and working.
| X. | To package, Go To Platforms > Windows > Package Project. NOTE: Make sure the package mode is set to "Use Project Setting (Shipping)" or Select the "Shipping". | <img src=https://github.com/CDDTreborn/Tekken-8-Resources/assets/67129479/e94d2a0c-6486-4df0-877c-9eebfcb9621a> |


