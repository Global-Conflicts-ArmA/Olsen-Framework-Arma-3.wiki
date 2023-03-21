## Description  

The setup_timer module allows for mission makers to restrict a certain side, and also certain selection of players to an area for X amount of time at the beginning of a mission.  The setup timer will visually display a count down timer and final seconds count down effect.  
This is very useful for allowing defenders time to dig in before an attacking player team leaves spawn.  

## Usage  
1. Go to modules>module.sqf and enable the tracking_markers module.  
2. In the editor, place down your chosen markers that you wish for to track/follow a unit and give it a variable name.
3. Go to modules>tracking_markers>settings.sqf  

In the settings.sqf file you'll see the following

```GVAR(trackedMarkers) = [[]];``` - Don't touch this.  
```GVAR(markerUpdateInterval) = 30;``` - How often the markers update on the map in seconds. 
 
```["trackingMarker", test_unit] call FUNC(trackMarker);```
* ```trackingMarker``` - This is the variable of the marker(s) you placed that you wish to follow the unit.
* ``` test_unit``` - This is the variable of the unit you wish the marker to track/follow.
