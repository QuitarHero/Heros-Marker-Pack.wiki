> ### Contents
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking#summary)  
> 1.1. [Requirements](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking#requirements)  
> 1.2. [Restrictions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking#restrictions)  
> 2. [Daily Clears](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking#daily-clears)  
> 3. [Dailies](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking#dailies)  

## Summary

Icebrood Saga Strike Tracking tracks your daily clears, with informative markers telling you what the current and next daily priority will be.  

### Requirements

Lua Scripts are required for displaying what the current and next daily priority will be. If you don't know how to enable Lua Scripts, please check out the home page's [set-up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up "https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up").  

### Restrictions

- Daily Clear information is not available in the API. No accurate, automatic solution can be provided for the time being.  
- Daily Clear tracking only works through manual interaction. You must loot the chests on encounter completion in order for tracking to occur.  
- All tracking works as it does through the use of it's subcategories, most notably the, "Incomplete" and "Complete" subcategories. You're more than welcome to manually toggle them as you wish, and even toggle off a specific strike if you don't want it tracked. The "Incomplete" and "Complete" categories will reset every day at daily reset back to "Incomplete".
- Icebrood Construct is assumed to be completed when entering it's arena, since the encounter's chests are affected by Auto-Loot.  
- In all other IBS Strikes outside of Icebrood Construct, the small chest's invisible marker does not disappear on combat start, meaning if you resurrect a downed player within the small chest's area, it will consider the encounter completed. These invisible markers don't disappear on combat start due to the fact that getting out of combat on some encounters may take longer than the time it takes to loot all 3 chests.  

## Daily Clears

To the right of the portal to open up strike mission instances are several markers, using a similar format to the current Raid Tracking. All markers are [grayscale](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Strikes/Track/B1g.png "/markers/Assets/Strikes/Track/B1g.png") (or "incomplete") by default, and will become [colorized](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Strikes/Track/B1c.png "/markers/Assets/Strikes/Track/B1c.png") when you interact with any of the reward chests within completed strike mission instances.  
Each individual Strike Mission (or the whole feature) can be toggled off in the category menu.  

## Dailies

With Lua Scripts enabled, markers will appear in the middle of the Daily Clear markers, displaying what the Current Daily Priority is, and what the Next Daily Priority will be at the next daily reset.  
For the Current Daily, it has it's own manual tracking. By default it is grayscale (or Incomplete) and upon looting any chest after clearing the strike mission (or toggling it yourself in the category menu), it will become a colorized marker (or "Complete"). This will reset at each daily reset.  