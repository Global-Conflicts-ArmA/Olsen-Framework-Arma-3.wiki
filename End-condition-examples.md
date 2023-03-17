## Description

This page contains a selection of various end conditions to assist you with creating your own ending for the mission.  
End conditions can be very-very expansive and in theory can have almost anything work so long as you can program it.  

## Conditions 
### Casualty percentage 
Ends the mission when a certain side has reach a casualty % of the overall team.  
```sqf
private _westCasualty = "USMC" call FUNC(CasualtyPercentage);
```   
```sqf
if (_westCasualty >= 50) exitWith {
	"VDV VICTORY<br />USMC has retreated due to casualties." call FUNC(EndMission);
};
```  
* ```"USMC"``` - Change this to the team name in [[serverSettings.sqf|serverSettings.sqf]] that you wish the end condition to check for.
* ```_westCasualty >= 50``` - Change ```50``` to the % of casualties you wish the team to sustain to trigger the end condition.

### % of alive extracted
Ends the mission when a % of the ALIVE players on a team reach an extraction zone.  
```sqf
_resForce = allUnits select {side _x == west}; 
_resAlive = _resForce select {_x call FNC_alive}; 
_resArea = _resForce select {_x inArea "extract"};

if ((count _resArea > (count _resAlive * 0.2))) exitWith {
    "USMC VICTORY!<br />The platoon of US Marines managed to extract, well done!" call FUNC(EndMission);
};
```  
* ```side _x == west``` - ```west``` is the team that is counted, can be either ```west```, ```east```, ```resistance```, ```civilian```
* ```_x inArea "extract"``` - ```extract``` is the variable name of the area marker you placed that is the extraction zone you wish to count the players in.  
* ```count _resAlive * 0.2``` - ```0.2``` is the % of ALIVE players needed in the extraction zone. Value ranges from 0.01 - 1 with 0.01 being 1% and 1 being 100%.  
### Is X alive  
This ends the mission when a certain object, player, or vehicle is dead/destroyed.  
```sqf
if (!alive HVT) exitWith {
    "USMC VICTORY!<br />The USMC platoon has managed to kill the HVT, well done!" call FUNC(EndMission);
};
```
* ```!alive HVT``` - Change ```HVT``` to the variable of the object, player, or vehicle you want to check for being dead/destroyed.

