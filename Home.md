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
* [[End Conditions|end-Conditions]]
* [[Spectating|Spectator]]
* [[Briefing|briefings]]
* [[Infantry Custom Gear|loadouts]]
* [[Vehicle Custom Gear|vehGearSettings.sqf]]
* [[Time-Limit|settings.sqf]]

# Framework and mission introduction 
### Mission making guides
[[Foundations of mission making|Foundations of mission making]]  
[[Starting a mission PT1|Starting-a-mission---PT1]]  
[[Starting a mission PT2|Starting-a-mission---PT2]]  
### Framework guides

[[Making your first mission|Making your first mission]] 

Utilizing the framework to make a mission consists of:
- editing the `modules/modules.sqf` file to include the modules you wish to use in your mission
- customizing the module settings by editing the `modules/<module name>/settings.sqf` file for each module
- customizing the main missions settings and briefings by editing the files within the customization folder
- creating the mission inside the editor

# Framework structure
An overall overview of the file structure in the framework, also being an index into the framework.
* [[core|core]]
* [[customization|Customization]]
* [[modules|Modules]]
* [description.ext](https://community.bistudio.com/wiki/Description.ext)

# Current modules
This is a list of all the currently available framework modules.

### Modules that are ON by default:
* ACRE Setup
* AI Drivers
* Anti ND
* JIP
* Self Actions
* Weapon Helper

### Remaining modules:
* A3 Endscreen
* ACE Medical
* AI Behaviour
* AI Link
* AI Skill
* AI Tasks
* Ambient Animation
* Ambient Effects
* AO Limit
* AO Limit Soft
* Backpack On Chest
* Billboards
* Call Mission
* Capture Zone
* [[Clicker|Clicker]]
* Cover Map
* Currency
* CVC Check
* Daylight
* Env Parameters
* Extract
* Firemission
* Gas
* Grad Fortifications
* [[Headless AI|Headless-AI]]
* Hostage
* In Game Brief
* Knock Down
* Marker Control
* [[Paraflare|ParaFlare]]
* Rank Icons
* Remove Map
* Set Face
* Setup Timer
* [[Snow|Snow]]
* Start In Parachute
* Start On Team Color
* Start Text
* Task Control
* Tracking Markers
* Vehicle Boost

### Experimental modules:
These modules may or may not work and aren't supported in their current state
* AI Attack
* Radio Messages
* Random Scenario
