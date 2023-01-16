**This page is currently a work in progress.**

This page is designed to give you quick access to the knowledge you need to use non-automatic sections of the script pack. Basic Setup is covered in the [Quickstart Guide ](https://github.com/AdamWaldie/WaldosMissionPack/wiki/Quickstart-Guide).

This guide will break down the more significant features of the pack into separate sections below, while the single-line functions can be found with a descriptor in the miscellaneous category. 

Zeus Enhanced Modules will be covered separately.

Third-party scripts will not be noted here.

**Please Make Liberal use Of The Sidebar To Navigate!**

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

This script allows for the automatic pre-setting of radio channels for ACRE 2 Radios based on the group name and the radio type.

This script Must only be called from the init.sqf, and by default, is commented out in the supplied pack.

Your group must be named in the editor, and must match the name given in the parameters.

The following radios are supported:
* AN/PRC 343
* AN/PRC 152
* AN/PC 148
* AN/PRC 117F

Vehicle radios cannot be set in this way.

## Setup And Examples

1. In the init.sqf find the ACRE 2 setup section. It should look similar to the below:

![Image of the ACRE2Init function call in the init.sqf](https://i.imgur.com/HlIns4C.png)

2. Uncomment the section (Remove the /* and */). Use VS code as described in th quickstart to make it easier for you.

![Image of the ACRE2Init function call in the init.sqf](https://i.imgur.com/CtiJHVw.png)

3. The mission maker must then specify the radio channels each radio will be set to for each group with the following format:

["Callsign",343RadioChannel,152RadioChannel,148RadioChannel,117FRadioChannel]

Where the "Callsign" matches the group name you have entered in the Callsign attribute of the group.

![Example of the Callsign in a group init](https://i.imgur.com/QCGhr49.png)

Where 343RadioChannel matches the number you wish the 343 Radio to be set to. Be aware that Blocks are not noted programmatically, so Block 1, Channel 15, will be 15, whereas Block 2, Channel 1, will be 17.

Where 152RadioChannel, 148RadioChannel & 117FRadioChannel radio channels are selected to the mission maker's requirement.

Please note that all parameters must be given regardless of whether that group has or has not got any of those radios and that each line bar the last should have a comma at the end.

Below is an example of the code, and the associated ingame setup to make this system work.

![Example of a ACRE2 setup call from init.sqf](https://i.imgur.com/TqJlhgH.png)

![Example of Thor and Odin groups, named correctly in callsign](https://i.imgur.com/QCGhr49.png)

# AI Tweak 
Associated Files: MissionScripts\AiScripting\AISkillAdjustmentSystem.sqf

This script alters the base AI subskills to improve responsiveness while allowing for a reasonably balanced PvE environment. When used in conjunction with Lambs.danger, this script allows for the AI to trigger more Ai behaviours than the default, which results in a more responsive and dangerous AI, while remaining balanced.

## Setup And Examples
There are two modes available: DAY and NIGHT.

Both can be selected via the init.sqf to change which is active, comment out the undesired setting and uncomment the desired setting.

Below is the DAY mode function, uncommented, which places the AI into daytime mode.
!["DAY" call Waldo_fnc_AITweak;](https://i.imgur.com/N1YXEBx.png)

# Vehicle Actions & Paradrop
Associated Files: 
* MissionScripts\VehicleActionsSetup
* MissionScripts\Paradrop

The following actions are available:
* Static Line Parachuting and Halo Jumping
* Player Dismount Side Selection for two-door helicopters (E.g UH-60)
* Set ACE Cargo and movement settings for an object.

CUP, RHS and Vanilla assets have these automatically applied by default, as well as preliminary support for medical class vehicles from any mod. As such if you are using these mods, you don't need to do anything else.

## Set Cargo Attributes
Associated Files: MissionScripts\VehicleActionsSetup\SetCargoAttributes.sqf

This function allows you to set the cargo space and size of the given object and if you can drag or carry it.

Arguments:
* 0: Vehicle       <OBJECT>
* 1: Cargo Space   <NUMBER> (nil to keep default value)
* 2: Cargo Size    <NUMBER> (nil to keep default value) 
* 3: Draggable     <BOOLEAN> (Default; true)
* 4: Carryable     <BOOLEAN> (Default; true)

Example:
* `[myTruck] call Waldo_fnc_SetCargoAttributes;`
* `[myTruck, 30, -1] call Waldo_fnc_SetCargoAttributes;`
* `[myCrate, -1, 2] call Waldo_fnc_SetCargoAttributes;`
* `[myCrate, -1, 2, true, false] call Waldo_fnc_SetCargoAttributes;`
* `[myCrate, nil, nil, true, false] call Waldo_fnc_SetCargoAttributes;`

## Exit Side Selection
Associated Files: MissionScripts\VehicleActionsSetup\AddExitAction.sqf

This function adds two addictions available for players in passenger positions to choose whether to exit to the left or right of the vehicle. Mission Makers should only attempt to apply this to helicopters with two side doors for expected results.

Arguments:
* 0: Object <OBJECT>
* 1: Color Action <BOOL>

Example:
* `[this] call Waldo_fnc_AddExitActions;`
* `[this, true] call Waldo_fnc_AddExitActions;`

## Paradrop/HALO Setup
Associated Files: MissionScripts\Paradrop

This is only required if the vehicle is not already set up by the pack during init.

For the default setup, simply paste the below code into the init of the drop vehicle.

`[this] call Waldo_fnc_VehicleJumpSetup;`

You can also customise the parameters for all jump aircraft in the initServer.sqf Pictured below:

![Plane Parameters](https://i.imgur.com/qrayy7a.png)

Static Line:

* **WALDO_STATIC_MINALTITUDE** is the minimum altitude the plane must exceed to perform a static line jump.
* **WALDO_STATIC_MAXALTITUDE** is the maximum altitude the plane must not exceed to perform a static line jump.
* **WALDO_STATIC_MAXSPEED** is the maximum vehicle speed before the static line becomes unavailable.
* **WALDO_STATIC_STATICCHUTE** is the class name of the chute you wish to use for static line jumps.

HALO:
* **WALDO_PARA_HALOALTITUDE** is the minimum altitude the plane must exceed to perform a HALO jump.
* **WALDO_PARA_HALOCHUTE** is the class name of the chute you wish to use for HALO jumps.

# Teleportation & Move Into Cargo Interactions
Associated Files:
* MissionScripts\Paradrop\moveInCargoPlane.sqf
* MissionScripts\Logistics\LogiHelpers\teleport.sqf

Both of these scripts perform teleportation and can be applied to any object. They have been grouped here for convenience.

## Teleport Object
This teleports a target to a given marker or any other kind of object.

Parameters:
* 0: Object <OBJECT>
* 1: Label text <STRING>
* 2: Destination <MARKER/OBJECT/LOCATION/GROUP/TASK>


Examples:
* `[this,"Teleport - Airfield", Airstrip] call Waldo_fnc_Teleport`  <- Arma 3 Map Location (Predefined)
* `[this,"Teleport - Base", MyBase] call Waldo_fnc_Teleport ` <- Object
* `[this,"Teleport - Bart", "FOB_Bart"] call Waldo_fnc_Teleport` <- Arma 3 Map Location (Predefined)
* `[this,"Teleport - Base", "respawn_west"] call Waldo_fnc_Teleport` <- Marker variable name

Please note that this script requires the destination to have a variable name to reference.

## Move-In Cargo Object

This function adds a "move-in-cargo" teleporter to an object, which allows a player to use an addaction to board an aircraft already in the air. Helpful in shortening drop times.

Arguments:
* 0: Teleporter Object
* 1: Aircraft variable Name To Teleport Into
* 2: Custom String Name For the Plane (Optional)

Example:
* `[this, aircraft] call Waldo_fnc_MoveInCargoPlane;`
* `[this, aircraft, "ARGUS 1-4"] call Waldo_fnc_MoveInCargoPlane;`

Please note that this script requires the destination to have a variable name to reference.

# Construction Objects
Associated Files: MissionScripts\Logistics\Construction\ConstructionObjects.sqf

This function allows you to fake the construction of defences/objects/scenery from a single object via Ace Interaction.

Objects must be pre-placed in the editor around the item you wish to build from, but the interactable object does not need to be stationary.

Construction objects can be transported in ACE cargo and retain its abilities.

Setting Up in Eden;
* Place the object or object that you want to have the respawn deployable from, and provide it a variable name
* Place a Game Logic down as close as possible to the object. This can be found near the same menu as Modules.
* Place any objects you wish to appear when the object is interacted with..
* If you are using an object as your primary object and any of your deployable objects should be resting on the floor, then raise them about a foot, to allow for the drop of the object's suspension once the game has initialised.
* Select all the objects that will be deployable, right-click and synchronise them to the Game Logic.
* In the object's init, paste the example below, and alter it to suit your needs.

Parameters:
* _target - Vehicle or Object to use as the interactable to build synced objects from
* _UseModernConsturctionAudio - boolean (true/false) | Options: True = Modern construction Noises, False = Old Wooden Sounding Construction Noises.

Call:

`[_target,_UseModernConsturctionAudio] call Waldo_fnc_ConstructionObjects;`

e.g.

`[this,true] call Waldo_fnc_ConstructionObjects; - use modern audio`

Below is an example of the construction script correctly setup. The ammo box is the object the player interacts with:
![Picture of the construction script in the editor](https://i.imgur.com/gYf9HQq.png)

# Vehicle Camo / Vehicle Ambush Script
Associated Files: MissionScripts\Logistics\VehicleCamoScript\vehicleCamo.sqf

A script which allows for the creation of "camo" objects to assist in hiding a vehicle in ambush. The script also accounts for limited dismounted movement around the vehicle in concealment (civ).

If the Player:
* Is spotted
* Fires the vehicles weapons
* Moves more than 40 meters from the vehicle
* Takes damage (Player or vehicle)

The player is returned to their side (potential game-restricted delay of up to 30 seconds) however the camo objects will remain until the vehicle moves, or the camo is removed by the indicated ace action.

Designed for vehicles.

Setting Up in Eden;
* Place the vehicle or object that you want to have the respawn deployable from, and provide it a variable name
* Place a Game Logic down as close as possible to the vehicle. This can be found near the same menu as Modules.
* Place any objects you wish to appear when the camo is deployed.
* If you are using a vehicle as your primary object and any of your deployable objects should be resting on the floor, then raise them about a foot, to allow for the drop of the vehicle's suspension once the game has initialised.
* Select all the objects that will be deployable, right-click and synchronise them to the Game Logic.
* In the init of the vehicle, paste the example below, and alter it to suit the needs you have.

Parameters:
* _target - Vehicle or Object to deploy camo from.

Example:

`[this] call Waldo_fnc_VehicleCamoSetup;`

Below is an example of a setup camo system in the eden editor. The Nazi Tank is the interaction object:
![Camo script example in the editor](https://i.imgur.com/dlyoKsk.png)

