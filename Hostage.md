## Description 

This module allows mission makers to easily manage extractions for hostages.  

## Usage


1. Go to modules>modules.sqf and enable the hostage module.
2. Place down and scale an area marker, give it a variable name, this will represent the rescue zone for the hostage(s).
3. Place down your hostage(s) and give it a variable name.
4. Place the following line in the hostage(s) init.  
```sqf
[hostage,"ExtractZone", false, false ,false] call HOST_fnc_setHostage
```

```hostage``` - This is the variable name of the hostage.  
```ExtractZone``` - This is the variable name of the extract zone the hostage can extract from.  
```false``` - Can the hostage join your group, visa versa. Either ```true``` or ```false```.  
```false``` - Is the hostage set to "careless" mode. Either ```true``` or ```false```.  
```true``` - Will the hostage sit down once reaching the extraction zone. Either ```true``` or ```false```

### End condition example

**Hostage rescued**  
```sqf
if (hostage1 call EFUNC(HOST,IsRescued) && {hostage2 call EFUNC(HOST,IsRescued)}) exitWith {
		"Hostages Rescued" call FUNC(EndMission);
 };
```  
**Hostage killed**  

```sqf
if (!([hostage1] call FUNC(isAlive)) && {!([hostage2] call FUNC(isAlive))}) exitWith {
		"Hostages Killed" call FUNC(EndMission);
};
```