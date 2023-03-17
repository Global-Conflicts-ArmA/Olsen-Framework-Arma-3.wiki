## Description

This page contains a selection of various end conditions to assist you with creating your own ending for the mission.  
End conditions can be very-very expansive and in theory can have almost anything work so long as you can program it.  

## Conditions 
1. Ends the mission when a certain side has reach a casualty % of the overall team.  
```sqf
private _westCasualty = "USMC" call FUNC(CasualtyPercentage);
```   
```sqf
if (_westCasualty >= 50) exitWith {
	"VDV VICTORY<br />USMC has retreated due to casualties." call FUNC(EndMission);
};
```  
* ```"USMC"``` - change this to the team name in [[serverSettings.sqf|serverSettings.sqf]]  

2. 
