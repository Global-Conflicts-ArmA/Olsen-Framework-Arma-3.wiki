The end screen is shown when the mission has been completed based on the [[End Conditions|End-Conditions]]. It can show a message about the end condition outcome reached, the amount of rounds fired per side, the casualty figures, and damaged equipment if tracked. 

![](https://img001.prntscr.com/file/img001/XXOtYyWETx-g3seF9meX6A.png)

## Calling the End Screen

The mission end screen is activated is activated within the [[End Conditions|End-Conditions]] file with either the `EndMission` or the `SoftEndMission` functions. 

### EndMission

The `EndMission` function call immediately brings up the end screen on players' machines. It will slightly fade in, then display for 30 seconds, then end the mission itself. The message the end screen displays is determined by the string in the call parameter, eg:

```sqf
"USMC VICTORY<br />VDV has retreated due to casualties." call FUNC(EndMission);
```

results in: 

![](https://img001.prntscr.com/file/img001/vBqxBSbbRG6tVmVKbXnrmw.png)

Note the line break using `<br/>`

### SoftEndMission

If you do not want the end screen to immediately activate but rather display a warning message before the actual end of the mission, you can use the `SoftEndMission` function. eg:

```sqf
["USMC VICTORY<br />VDV has retreated due to casualties.", "VDV has retreated due to casualties.", 10] call FUNC(softEndMission)
```

would result in the warn text appearing at the center top of every players' screen before the wait timer counts down and shows the regular end screen with the end message string.

![](https://img001.prntscr.com/file/img001/Xzr39q3MQf2bjjQr_QRZtg.png)

```sqf
[
 <MISSION END MESSAGE: STRING>, 
 <MISSION END WARN MESSAGE: STRING | OPTIONAL>, 
 <TIME TO WAIT: NUMBER | OPTIONAL>
] call FUNC(SoftEndMission);
```

 is called from the [[End Conditions|End-Conditions]].

### message only mode: 

Setting the time to wait parameter to -1 will stop the `SoftEndMission` from stopping the mission and showing the end screen. eg:


```sqf
[
 "USMC VICTORY<br />VDV has retreated due to casualties.", 
 "VDV has retreated due to casualties.", 
 -1
] call FUNC(SoftEndMission);
```
