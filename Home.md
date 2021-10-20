# Introduction
GC Framework (based on Olsen's Framework) is an efficient and modular mission making framework designed to help create large scale, high quality ArmA 3 scenarios. It can be used in different types of communities and servers due to it's modular nature and high flexibility.

## Code Editor
We highly recommend using a code editor like [**Notepad++**](http://notepad-plus-plus.org/download/) or [**Visual Studio**](https://code.visualstudio.com/). It will help you spot errors in your code by using syntax highlighting. You can download a plugin for Notepad++ that is specifically made for ArmA 3 code [**here**](http://www.armaholic.com/page.php?id=8680).  
As an alternative you can also use [**Atom**](https://atom.io/), it also has [**a plugin**](https://atom.io/packages/language-arma-atom) for SQF syntax highlighting with snippets and [**a linter**](https://atom.io/packages/linter-sqf).

## Important Note
The ArmA 3 coding community is riddled with **bad code** based on **guess work** and **trial and error**. So if you need a feature for your mission that is not in the framework, post it on the [**issue tracker**](https://github.com/Global-Conflicts-ArmA/Olsen-Framework-Arma-3/issues) and let us make a framework compatible module, so that **others can benefit** from the feature.

# Built in features
The following features are currently hard coded into the framework so you will have to work with the framework implementation.
* [[End Screen]]
* [[End Conditions|endConditions.sqf]]
* Spectating
* [[Briefing|briefing.sqf]]
* [[Infantry Custom Gear|gear.sqf]]
* [[Vehicle Custom Gear|vehGear.sqf]]
* [[Time-Limit|settings.sqf]]

# Using the Framework
Utilizing the framework to make a mission consists of:
- editing the `modules/modules.sqf` file to include the modules you wish to use in your mission
- customizing the module settings by editing the `modules/<module name>/settings.sqf` file for each module
- customizing the main missions settings and briefings by editing the files within the customization folder
- creating the mission inside the editor

See the ***[[Making your first mission|Making your first mission]]*** page for a guide to create your first mission.

# Framework structure
Overview of the file structure in the framework, also being an index into the framework.
* core
* [[modules|Modules]]
* [[customization|Customization]]
* init.sqf
* description.ext

# Current modules
This is a list of all the currently available framework modules.

Modules that are ON by default:
* Anti-ND
* Auto track AI assets
* JIP Teleport

Remaining modules:
* ArmA 3 End Screen
* ACE Medical customisation
* ACRE Babel setup
* AI Attack
* AI Behaviour
* AI Drivers
* AI Link
* AI Skill
* Ambient Animation
* Ambient Effects
* Backpack on Chest
* Call Mission
* Capture zone
* Cover Map
* CVC Check
* Mission parameters
* Extract
* Firemission
* Gas Script
* Grad Fortifications
* Headless AI
* Hostage
* Knock Down
* Kobold Billboards
* Kobold Daylight
* Marker control
* Radio channel names
* Radio scrambler
* Random Scenario
* Remove Map
* Self Actions
* Setup Timer
* Start in Parachute
* Start in Vehicle
* Start on Team Colour
* Start Text
* Task Control
* Vehicle Boost
* Weapon Helper
