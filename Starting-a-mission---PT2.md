Now that we've created the mission file and mounted the framework to it, we can go in-game and begin to edit and place basic mission features you'll do each time you create a new mission.

## Editing basic mission details  
### General  
We want to edit basic details of the mission such as name and author. To do this, while in the editor, at the top bar click Attributes > General.  

```Title``` - The name of your mission, the same as the mission file we created in PT1, but with spaces instead of underscores ```_```, and also your mission version name at the end.  
```Author``` - The name of the mission maker(s).  
```Picture``` - Leave this blank, we'll come to this in a little bit.   
```Text``` - Shows a short description of the mission in the mission selection screen, add your mission description here.  
```Require DLC``` - Untick this box.

![general](https://user-images.githubusercontent.com/4511118/224697269-59b14a07-e271-41b9-a035-e34a5ef276df.png)

If you scroll down to the next two tabs, you'll see Overview and Overview (Locked).  
There's no need to have these different from each other so copy.  
```Picture``` - Here we will add our loading image for the mission. Enter the file path, name, and file format, i.e ```images\MyLoadingImage.jpg```  
```Text``` - Shows a short description of the mission while loading into the mission. 
* Note that only .JPG and .PAA files are supported.

![overviewimage](https://user-images.githubusercontent.com/4511118/224697460-f61c44a4-4a49-4f33-93a1-84b7dc32a13d.png)

### Multiplayer
Once you've done general, move to multiplayer. To do this, while in the editor, at the top bar click Attributes > Multiplayer.

```Gametype``` - You can pick any of these, it doesn't matter. Although it's good practice to choose appropriately.  
```Min Players``` - The minimum number of players the mission is designed.  
```Max Players``` - The maximum number of players the mission will allow connected at one time.
* If you have spectator slots, make sure this number accounts for the playable units and the spectator slots. 
 
```Summary``` - This is a short description of the mission with important brief info shown in the lobby/role selection screen.  
* If this mission is a COTVT or TVT, you **MUST** put the team ratios at the start in the following format so our ratio calculator can give the correct ratio:
```1:2```  
The calculator reads the ratio in order of the sides ```blufor```, ```opfor```, ```indfor```, so if you wanted a ratio of for every 1 blufor player, there are two opfor player, you'd write ```1:2```, or if you wanted the same ratio but for indfor to also have players, you'd give them a ratio also such as ```1:2:1```  
Decimal points are supported, so you can create ratios like ```1.7:3:0.5```

![summary](https://user-images.githubusercontent.com/4511118/224702312-75fcfdb8-4916-4a33-8640-77fcbff15cc2.png)
![summary1](https://user-images.githubusercontent.com/4511118/224703492-e920dfad-af18-434e-ae40-2a7163c73433.png)

```Enable AI``` - Untick this box.  
```Singeplayer death screen``` - Untick this box.  



