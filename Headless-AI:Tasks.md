## Tasks

Tasks are missions/actions that you can assign to groups of AI that affect behaviour and responses. Tasks are set for groups via the `PZAI_fnc_setInit` function in the group init. Some responses require task positions or a radius for the group task to work properly. Requirements for tasks are listed in their task descriptions. 

### Patrol

Patrol is the default task if no assigned task or waypoints have been detected for the group. Groups on patrol will choose a random spot within a radius of their taskPos, defaulted to their spawn location, and will continue moving in formation to random spots within this radius until they are under contact. Groups patrolling near buildings have a chance of searching within them.

* taskPos = position which the patrol radius emanates from (defaults to group spawn position)
* taskRadius = radius of the patrol area (default 30)

```sqf
[this, "task", "PATROL", "taskPos", getPos hillLogicObject, "taskRadius", 200] call PZAI_fnc_setInit
```

### Perimeter Patrol

Perimeter Patrol is the same as the patrol task except waypoints are chosen along the outside radius of the area selected, meaning that the group will patrol around the perimeter of the area chosen instead of random points throughout it.

* taskPos = position which the patrol radius emanates from (defaults to group spawn position)
* taskRadius = radius of the patrol area (default 30)

```sqf
[this, "task", "PERIMPATROL", "taskPos", getPos hillLogicObject, "taskRadius", 200] call PZAI_fnc_setInit
```

### Sentry

Sentry has the group move back and forth between their start position and a waypoint at their set taskPos. If no taskPos is set, they go to a waypoint the taskRadius distance in front of them and back until contact.

* taskPos = position that the group patrols to before cycling back to their spawn position
* taskRadius = distance of the sentry waypoint from spawn pos (default 30)

```sqf
[this, "task", "SENTRY", "taskPos", getPos hillLogicObject, "taskRadius", 200] call PZAI_fnc_setInit
```

### Stationary

Stationary tasks set the group still, disabling their pathing while letting the AI rotate and chance stances. This is ideal for hand placing AI within buildings or fortifications to create entrenched enemies. 

```sqf
[this, "task", "STATIONARY"] call PZAI_fnc_setInit
```

### Defend

Defend will detect occupyable buildings and set the AI group members within building positions via the garrison task. If no buildings are found, it will switch to the Defend task and the AI will look for cover objects, or at least set into a defensive formation.

* taskPos = position that the group defends from
* taskRadius = distance of search function for buildings, as well as the max search area for cover objects if in defend task.

```sqf
[this, "task", "DEFEND", "taskPos", getPos townLogicObject, "taskRadius", 150] call PZAI_fnc_setInit
```

### Loiter

Loiter will have the AI choose random actions of loitering, resting, casually patrolling, to simulate a relaxed loitering posture. 

```sqf
[this, "task", "LOITER"] call PZAI_fnc_setInit
```