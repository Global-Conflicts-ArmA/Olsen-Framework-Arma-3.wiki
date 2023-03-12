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

## Setting group tasks

Tasks are set by group init akin to other setInit function parameters. Please see [[tasks|Headless-AI:tasks]]

## Setting item names / variables

Because the item is recreated on the headless client machine, it needs to be reassigned a variable name if you wish to use one. The setting for variable names is `varName` and the input value is a string of the varname desired. If two items are spawned with the same desired varName, the latter item will receive an underscore and a number suffix. eg ("Tank", "Tank_1")

```sqf
[this, "varName", "hostage1"] call PZAI_fnc_setInit;
```


