## Tasks

Tasks are missions/actions that you can assign to groups of AI that affect behaviour and responses. Tasks are set for groups via the `PZAI_fnc_setInit` function in the group init. Some responses require task positions or a radius for the group task to work properly. Requirements for tasks are listed in their task descriptions. 

### Patrol

Patrol is the default task if no assigned task or waypoints have been detected for the group. Groups on patrol will choose a random spot within a radius of their taskPos, defaulted to their spawn location, and will continue moving in formation to random spots within this radius until they are under contact. Groups patrolling near buildings have a chance of searching within them.

* taskPos = position which the patrol radius emanates from (defaults to group spawn position)
* taskRadius = radius of the patrol area (default 30)

```sqf
[this, "task", "patrol", "taskPos", getPos hillLogicObject, "taskRadius", 200] call PZAI_fnc_setInit
```
