> ### Contents
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#summary)    
> 1.1. [Requirements](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#requirements)    
> 1.2. [Restrictions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#restrictions)    
> 2. [Weekly Clears](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#weekly-clears)    
> 3. [Weekly CM's](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#weekly-cms)    
> 4. [Locations](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#locations)    
> 5. [Dailies](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking#dailies)    

## Summary

End of Dragons' Strike Tracking is a combination of Weekly Clear, Weekly CM, and Daily tracking, with informative markers telling you what the current and next daily will be.

### Requirements

Lua Scripts are required for all Daily tracking and informative features. If you don't know how to enable Lua Scripts, please check out the home page's [set-up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up "https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up").

### Restrictions

- Weekly and Daily clear information is not available in the API. No accurate, automatic solution can be provided for the time being.    
- All Weekly Clear, Weekly CM, and Daily Clear tracking only work by manual interaction. You must interact with their corresponding markers in order for tracking to occur.    
- All tracking works as it does through the use of it's subcategories, most notably the "Incomplete" and "Complete" subcategories. You are more than welcome to manually toggle them as you wish, and even toggle off a boss if you don't plan on tracking it's specific CM / Clear. The "Incomplete" and "Complete" categories will reset every week back to "Incomplete".

## Weekly Clears

To the right of the area that you'd normally interact with to open Strike Missions (on the painted glass window), are several markers, using a similar format to the current Raid Tracking. All markers are [grayscale](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Strikes/Track/B1g.png "/markers/Assets/Strikes/Track/B1g.png") (or "incomplete") by default, and will become [colorized](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Strikes/Track/B1c.png "/markers/Assets/Strikes/Track/B1c.png") when you either manually interact with a "Cleared" marker within each instance, or manually toggle their respective subcategories.    
All markers that you must manually interact with, if Lua Scripts are enabled, will disappear on Combat start, and reappear when you exit combat / death.    
Once you interact with a marker in an instance (or manually toggle it to 'Complete' and toggle off 'Incomplete'), the markers will not show up again until weekly reset happens, where all the subcategory states will revert back to their "Incomplete" state.    
Each individual Strike Mission (or the whole feature) can be toggled off in the category menu.

## Weekly CM's

Manual Weekly CM Tracking uses the same method and style that Raid Tracking uses, with the same functionality and features that Weekly Clears uses.    
This feature is independent of Weekly Clears, and you can mix and match as you please. For example, you can disable Weekly Clears for AH, XJJ, KO, and OLC, and disable Weekly CM's for HT. Doing so will still display all 5 markers in Arborstone, while limiting the markers you need to interact with while in each instance.    
Additionally, when interacting with a CM marker in an instance, it will *also* toggle it's respective Weekly Clear marker, so you'd only need to interact with one marker instead of two.    
Each individual Strike Mission (or the whole feature) can be toggled off in the category menu.

## Locations

- **Aetherblade Hideout:** To the left of Mai Trin when entering the instance; past her little hideout.
- **Xunlai Jade Junkyard:** On the top right corner of the final area (PoV of a static minimap)
- **Kaineng Overlook:** On Minister Li's platform, to the left and right of the zipline.
- **Harvest Temple:** To the left and right of where you spawn into the instance.
- **Old Lion's Court:** To the right of where you spawn into the instance, around the challenge mote.

## Dailies

With Lua Scripts enabled, markers will appear above the Weekly Clear markers, displaying what the Current Daily is, and what the Next Daily will be at the next daily reset. Underneath each marker will have it's respective day/night requirement, so you can plan ahead to get the most out of your self / group.    
For the Current Daily, it has it's own manual tracking. By default it is grayscale (or Incomplete), and upon interacting with the "Cleared" marker within the instance (or toggling it yourself in the category menu), it will become a colorized marker, denoting it's "Completed" status. This will reset at each daily reset.    
If you choose to forfeit both forms of Weekly Tracking, all daily markers will move down to take their place, and move back up if you decide to re-enable either form of Weekly Tracking.