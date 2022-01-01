# What does it do?
The firemission module allows players and AI to call in firemissions for AI crewed artillery to fire. For players this is via a GUI, for AI set as forward observers they will call in artillery available to them when they become aware of enemies. How accurate this fire is and other settings can all be configured.

# Where does it live?
_\<mission root directory\>\modules\firemission_

# How do I use it?
## Place your artillery
In the editor place **crewed AI units** for the artillery you want to have available to you. For example, you can place a podnos mortar, M109 etc.. **Give the placed artillery units a variable name.**

## Enable it
Uncomment the respective line for the module in the _\<mission root directory\>\modules\modules.sqf_ file:

`#include "firemission\root.sqf"`

## Setup for players
In the init of any players you want to be able to call in artillery firemissions put this:

`[this, [<artillery units available>]] call FW_fnc_FIREMIS_ArtMakePlayerObserver;`

For example:

`[this, [mortar1, mortar2]] call FW_fnc_FIREMIS_ArtMakePlayerObserver;`

## Setup for AI
In the init of any AI you want to be able to call in artillery firemissions put this:


`[this, [<artillery units available>]] call FW_fnc_FIREMIS_RegisterForwardObserver;`

For example:

`[this, [arty11, arty12, arty13, arty14], 1, 300, 1000, 10, 5, 10, 300, 150, 0] call FW_fnc_FIREMIS_RegisterForwardObserver;`