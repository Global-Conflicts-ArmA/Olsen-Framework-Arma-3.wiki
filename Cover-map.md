## Description

The cover map module allows missions makers to create a cover layer over maps.  
This allows missions to only show certain areas to certain sides on their maps.

## Usage

1. Go to modules>modules.sqf and enable the cover_map module.
2. Place an area marker down on the map in the editor and give it a variable name.
3. Go to modules>cover_map>settings.sqf.  

Below is an example.

```sqf
private _AOMarkers = [
  ["AOMarker_1", true, 0.4, "AO", "ColorGrey"],
  ["AOMarker_2", true, 0.8, "AO 2", "ColorGrey"]
];
```

* ```AOMarker_1``` - This is the variable name of the area marker you placed in the editor.  
* ```true``` - Is the cover map centred? Just leave this set to ```true```.  
* ```0.4``` - This is how far you can zoom in to the map. Lower the value to decrease how face you can zoom in.  
* ```AO``` - Give your AO a unquie name such as AO1, AO2, AO3.   
* ```ColourGrey``` This is the colour of the cover map, you can find a list of colours below.  
<html>
<body>
<!--StartFragment--><h1 style="color: rgb(0, 0, 0); margin: 1em 0px 0.25em; padding: 0px; overflow: hidden; border-bottom: 1px solid rgb(162, 169, 177); font-size: 1.8em; font-weight: normal; font-family: &quot;Linux Libertine&quot;, Georgia, Times, serif; line-height: 1.3; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Marker_Color_Classes">Marker Color Classes</span></h1>

Config Name | RGBA
-- | --
Default | [0,0,0,1]
ColorBlack | [0,0,0,1]
ColorGrey | [0.5,0.5,0.5,1]
ColorRed | [0.9,0,0,1]
ColorBrown | [0.5,0.25,0,1]
ColorOrange | [0.85,0.4,0,1]
ColorYellow | [0.85,0.85,0,1]
ColorKhaki | [0.5,0.6,0.4,1]
ColorGreen | [0,0.8,0,1]
ColorBlue | [0,0,1,1]
ColorPink | [1,0.3,0.4,1]
ColorWhite | [1,1,1,1]
ColorWEST | [0,0.3,0.6,1]
ColorEAST | [0.5,0,0,1]
ColorGUER | [0,0.5,0,1]
ColorCIV | [0.4,0,0.5,1]
ColorUNKNOWN | [0.7,0.6,0,1]
colorBLUFOR | [0,0.3,0.6,1]
colorOPFOR | [0.5,0,0,1]
colorIndependent | [0,0.5,0,1]
colorCivilian | [0.4,0,0.5,1]
Color1_FD_F | [0.694118,0.2,0.223529,1]
Color2_FD_F | [0.678431,0.74902,0.513726,1]
Color3_FD_F | [0.941176,0.509804,0.192157,1]
Color4_FD_F | [0.403922,0.545098,0.607843,1]
Color5_FD_F | [0.690196,0.25098,0.654902,1]
Color6_FD_F | [0.352941,0.34902,0.352941,1]

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>