**This page is currently a work in progress.**

This page is designed to give you quick access to the knowledge you need to use non-automatic sections of the script pack. Basic Setup is covered in the [Quickstart Guide ](https://github.com/AdamWaldie/WaldosMissionPack/wiki/Quickstart-Guide).

This guide will break down the more significant features of the pack into separate sections below, while the single-line functions can be found with a descriptor in the miscellaneous category. 

Third-party scripts will not be noted here.

# Mission Intro/Title Text
Associated Files: MissionScripts\MissionFlow\infoText.sqf

This feature is designed to create a formatted and easily customised title text sequence to run on mission start, displaying the following information:
1. Mission Title (Pulled from the description.ext or manually specified by the mission maker)
2. Mission Time/Date (Automatic)
3. Name of the map the mission is on (Customisable directly by the mission maker)
4. Grid reference of the player at the time of the title. (Automatic)
5. Group name, Player Rank and Player Name. (Automatic)

By default, an uncustomised version of this will run via the init.sqf.

## Setup And Examples

Two parameters can be manually specified by the mission maker - the Name Of The Mission & The locale of the mission.

The below is the most basic form, this will function adequately in most maps.

`[] spawn Waldo_fnc_ENDEX;`

You can also customise the information text directly by providing additional parameters. 

Parameters:
1. Title - The Title Text.
2. Locale - The location you wish to appear.

You may leave one or both parameters as an empty string as seen in the Ardennes example.

`["CUSTOM TITLE", "CUSTOM LOCALE"] spawn Waldo_fnc_InfoText;`

This may be required when you are using a map which has a weird extension. For example, the Ardennes map from Northen Fronts has this extension: SWU_Ardennes_1940. This displays ingame in the same formatting, so it is required to manually specify the locale parameter.

`["","Montherme, Belguim"] call Waldo_fnc_InfoText;`

# ACRE 2 Radio Init Script.
Associated Files: MissionScripts\MissionFlow\ACRE2Init.sqf



