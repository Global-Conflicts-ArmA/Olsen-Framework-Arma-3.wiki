# The setInit function

In order to transfer special data and variables about the objects and units transferred to the HC we need to use the setInit function in the editor init box for the object, unit, or group we want to modify.  

```sqf
[this, "task", "stationary", "stance", "MIDDLE"] call PZAI_fnc_setInit;
```

The first parameter of the setInit function will always be `this` which will reference the modified item directly. Any subsequent parameters are grouped up in pairs: the first of the two will always be a string of the setting name, and the following parameter will be the value of that setting name. For example:

```sqf
[
 this, // item referenced, in this case a unit group init
 "task", // task setting
 "stationary", // Value of the task setting
 "stance", // stance setting
 "MIDDLE" // Value of the stance setting
] call PZAI_fnc_setInit;
```

Having it broken up via setting names and setting values allows mission makers to simply input the values they want without having to worry about parameter order. All that is needed is the right setting name and an appropriate value.

