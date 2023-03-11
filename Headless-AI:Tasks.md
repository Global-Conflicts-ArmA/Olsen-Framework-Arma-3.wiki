## Tasks

Tasks are missions/actions that you can assign to groups of AI that affect behaviour and responses. Some responses require task positions or a radius for the group task to work properly. Requirements for tasks are listed in their task descriptions. 

### Patrol

Patrol is the default task if no assigned task or waypoints have been detected for the group. Groups on patrol will choose a random spot within a radius of their taskPos, defaulted to their spawn location, and will continue moving in formation to random spots within this radius until they are under contact. Groups patrolling near buildings have a chance of searching within them.

```sqf
[this, "task", "patrol"] call PZAI_fnc_setInit
```