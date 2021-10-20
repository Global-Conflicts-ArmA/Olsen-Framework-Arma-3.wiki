The end screen is shown when the mission has been completed based on the [[endConditions.sqf]].

# End scenario
The end screen comes up when **"TEXT" call FUNC(EndMission)** is called from the [[endConditions.sqf]].

You can use **`<br/>`** to make line breaks, just like pressing enter, in the end screen text.

Example: 

    "BLUFOR WIN!" call FUNC(EndMission);

# Setting up teams
The teams displayed on the end screen are configured in [[settings.sqf]] with **[SIDE, "TEAMNAME", "player"] call FUNC(AddTeam)** for **players** and **[SIDE, "TEAMNAME", "ai"] call FUNC(AddTeam)** for **ai's**. 

**SIDE** is the actual Arma 3 team ([west](http://community.bistudio.com/wiki/west), [east](http://community.bistudio.com/wiki/east), [resistance](http://community.bistudio.com/wiki/resistance), [civilian](http://community.bistudio.com/wiki/civilian)). 

**TEAMNAME** is the **framework name** for the team, that is displayed on the end screen.

Example:

    [west, "NATO", "player"] call FUNC(AddTeam);
    
    [east, "CSAT", "ai"] call FUNC(AddTeam);
    
    [independent, "AAF", "ai"] call FUNC(AddTeam);
    
    [civilian, "Altis Locals", "ai"] call FUNC(AddTeam);

# Tracking vehicles
To add **vehicles** or **static weapons** to be tracked by the end screen you use **[this, NAME, TEAM] call FW_fnc_TrackAsset** in the init of the unit on the editor. The **TEAM** has to corresponding with the **framework name** of the team. 

Example:

    [this, "M-ATV", "NATO"] call FW_fnc_TrackAsset;

    [this, "KamAZ Truck", "CSAT"] call FW_fnc_TrackAsset;

![End screen example](http://i40.tinypic.com/1rw2ft.png)