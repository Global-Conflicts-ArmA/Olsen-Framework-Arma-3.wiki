Reveals all current spawned mines on the map at mission start for X side, with choice of marker type and colour.

Place the following code in the preinitclient.sqf

```sqf
[{!isNull ace_player}, {
    if (playerSide isEqualTo independent) then {
        {
            private _markerName = format ["IED_%1", _forEachIndex]; 
            private _marker = createMarkerLocal [_markerName, getPos _x]; 
            _marker setMarkerTypeLocal "Waypoint"; 
            _marker setMarkerColorLocal "ColorRed";
        } forEach allMines;
    };
}] call CBA_fnc_waitUntilAndExecute;
```

* ```independent``` - [Side](https://community.bistudio.com/wiki/side) of the choosen team you want to see the markers.
* ```Waypoint``` - [Marker type](https://community.bistudio.com/wiki/Arma_3:_CfgMarkers) you wish to spawn.
* ```ColorRed``` - [Color](https://community.bistudio.com/wiki/Arma_3:_CfgMarkerColors) of the marker.

