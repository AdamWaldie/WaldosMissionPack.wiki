1. Download the [latest Waldos Mission Pack](https://github.com/AdamWaldie/WaldosMissionPack/releases/latest) (Thats the download Labelled with WMP-VersionNumber.zip) & The Compositions to accompany it
2. Its recommended that you download Visual Studio Code & Its SQF plugins. Itll make any script reading in Arma 3 easier on you! 
    - Visual Studio Code: https://code.visualstudio.com/
    - SQF Language Extension: https://marketplace.visualstudio.com/items?itemName=vlad333000.sqf
    - SQF Debugger Extension: https://marketplace.visualstudio.com/items?itemName=billw2011.sqf-debugger
3. Copy everything from that folder into your mission.
4. Ensure that the mission.sqm is unbinarized  (attributes --> General --> under Misc --> uncheck the "binarize the scenario file" box)
5. Fill out the relevant information in description.ext as you like, you may also choose to replace the loading.jpg image in the Pictures folder as well.
6. Waldos AI Tweak mode can be set in the init.sqf (DAY or NIGHT modes) as labelled in the init.sqf file.
7. Remove the UnitInsignias folder if it's present and you don't wish to make use of the textures within.
8. Edit init.sqf, initServer.sqf & initPlayerLocal.sqf as you like to enable/disable different aspects of the pack.

[Tutorial Video](https://www.youtube.com/watch?v=jw6cQdyEyWY) (Sleep Deprived Edition)

***


### IF USING ACE 3
* Disable ACE 3 Respawn in server & Mission Addon Settings (Settings --> Addon Settings --> ACE Respawn).
* See [Loadout Saving and Respawn](https://github.com/AdamWaldie/WaldosMissionPack/wiki/Loadout-Saving-and-Respawn) for more details.


***


### IF USING ACRE2
* Player groups must be given a callsign (Click on the group --> Callsign) & have that callsign and radio frequencies assigned in init.sqf
* See [ACRE 2 Radio Presetting And Saving](https://github.com/AdamWaldie/WaldosMissionPack/wiki/ACRE-2-Radio-Pre-setting-And-Saving) for more details.

# Full Pack Features
While this quickstart guide will setup the bare minimum of what is available in the pack, you may wish to reference [Feature Tutorials](https://github.com/AdamWaldie/WaldosMissionPack/wiki/Feature-Tutorials), which provides a more comprehensive look at using the packs features.

# Compositions
Supplied for you are several compositions, available via a separate download on the release page.

These contain a number of use cases which should expedite your mission building process, including setting up the pack's arsenal, supply crate and logistics systems.

Other compositions include an example of a specific part of the pack - such as the Paradrop script and its accompanying "lost equipment & weapons on drop" script.

## Composition Installation
1. Download WMP_Compositions-versionNumber.zip (E.g WMP_Compositions-v4.6.1.zip) from the [latest release](https://github.com/AdamWaldie/WaldosMissionPack/releases/latest) and open it.
2. Navigate to your Arma 3 Profile folder in your documents.
3. Open your compositions folder
4. Drag and drop the contents from the downloaded compositions folder into your compositions folder.

If you already have an older version of the compositions, it is wise to delete them first and then copy across the new compositions.