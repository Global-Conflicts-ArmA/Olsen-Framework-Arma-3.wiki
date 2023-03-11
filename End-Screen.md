The end screen is shown when the mission has been completed based on the [[End Conditions|End-Conditions]].

# End scenario
The end screen comes up when 
```sqf
<MISSION END MESSAGE: STRING> call FUNC(EndMission)
```
or 
```sqf
[
 <MISSION END MESSAGE: STRING>, 
 <MISSION END WARN MESSAGE: STRING | OPTIONAL>, 
 <TIME TO WAIT: NUMBER | OPTIONAL>
] call FUNC(SoftEndMission);
```
 is called from the [[End Conditions|End-Conditions]].

You can use **`<br/>`** to make line breaks, just like pressing enter, in the end screen text.

Example: 
```sqf
"BLUFOR WIN!" call FUNC(EndMission);
```
# Setting up teams
The teams displayed on the end screen are configured in the [[serverSettings.sqf]] file
