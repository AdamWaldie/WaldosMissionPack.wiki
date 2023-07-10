_Associated Files: MissionScripts\MissionFlow\ACRE2Init.sqf_

This script allows for the automatic pre-setting of radio channels for ACRE 2 Radios based on the group name.

This script Must only be called from the init.sqf.

Your group must be named in the editor, you should use the CBA lobby screen naming functionality as well, and finally, ingame group names must match the name given in the parameters.

The following radios are supported:
* AN/PRC 343 (Setup Automatically and without manual setup in the parameters)
* AN/PRC 152
* AN/PC 148
* AN/PRC 117F

## Setup And Examples

1. In the init.sqf find the ACRE 2 setup section. It should look similar to the below:

![Image of the ACRE2Init function call in the init.sqf](https://i.imgur.com/HlIns4C.png)

2. Uncomment the section (Remove the /* and */). Use VS code as described in th quickstart to make it easier for you.

![Image of the ACRE2Init function call in the init.sqf](https://i.imgur.com/CtiJHVw.png)

3. The mission maker must then specify the radio channels each radio will be set to for each group with the following format:

`["Callsign",343RadioChannel,152RadioChannel,148RadioChannel,117FRadioChannel]`

Where the "Callsign" matches the group name you have entered in the Callsign attribute of the group.

![Example of the Callsign in a group init](https://i.imgur.com/QCGhr49.png)

Where 343RadioChannel matches the number you wish the 343 Radio to be set to. Be aware that Blocks are not noted programmatically, so Block 1, Channel 15, will be 15, whereas Block 2, Channel 1, will be 17.

Where 152RadioChannel, 148RadioChannel & 117FRadioChannel radio channels are selected to the mission maker's requirement.

Please note that all parameters must be given regardless of whether that group has or has not got any of those radios and that each line bar the last should have a comma at the end.

Below is an example of the code, and the associated ingame setup to make this system work.

![Example of a ACRE2 setup call from init.sqf](https://i.imgur.com/TqJlhgH.png)

![Example of Thor and Odin groups, named correctly in callsign](https://i.imgur.com/QCGhr49.png)


Please note that this script is designed for accessibility over controllability. As such multiple radios of the same type will be set to the same radio channel. This is due to the radios not being added via specific targets and instead being tuned on the player. I am currently investigating alternative implementations which would not require as much detail from you, the end user, to remedy this.