# Raid Tracking

aaaaaaaahhhhhhhhhhhhhh it's not done oh no pls don't look

> ### Contents
> 1. [Summary]()
> 1. [Progression]()    
> 1. [Instances]()    
> 3.1. [Full Clear instances]()    
> 1. [Chests]()    
> 1. [Weekly CM's]()    
> 1. [Troubleshooting]()    

## Summary

Raid Tracking is a combination of Progression, Chest, and Weekly CM tracking, with additional Instance clarification for what you can open.    

### API Requirement

For Progression and Instance tracking, you will need to give Blish HUD an [API key](https://account.arena.net/applications) with the **account**, **characters**, and **progression** permissions enabled.    
- `account` is forced upon creating any API key, but is also necessary to know which account you're on if you, for example, raid on multiple accounts.    
- `characters` is a permission enforced by Blish HUD.    
- `progression` is required to access the [`/v2/account/raids`](https://api.guildwars2.com/v2/account/raids?access_token=) endpoint. Simply add your API key to the end of the link to see your information.

### Restrictions

- Only Progression and Instance tracking adapts to your API key; Chests and Weekly CM's do not.    
- The [achievement](https://wiki.guildwars2.com/wiki/Terror_Toppler%27s_Treasure) for Weekly CM's is not properly tracked in the API. No automatic solution can be provided for the time being.    
- Chest and Weekly CM tracking only work by manual interaction. You must interact with a chest (with an invisible marker on top of it), and Weekly CM markers in order for tracking to occur.    
    - Because of the manual requirement for Chest and Weekly CM tracking, progress will not change if you swap accounts.    
- Weekly CM tracking only works as it does through the use of it's 6 subcategories. These subcategories enforce 0-5 CM's from displaying to you, and is a big part of how tracking resets; avoid interacting with these subcategories unless you know what you're doing.    
- The API updates about every 5 minutes; please give the markers some time to automatically update.

## Progression

When you enter Lion's Arch Aerodome, you will see grayscale and/or colorized encounter markers next to each raid's entrance.    
- [Grayscale markers](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1g.png) with a dark gray border display what you *haven't* completed for the week.    
- [Colorized markers](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1c.png) with a green border display what you *have* completed for the week.    

These markers will automatically update from grayscale to colorized based on your API information.    

## Instances

In addition to grayscale and colorized markers, some grayscale markers have a blue border around them. This signifies which encounter you can currently open for others. The blue border markers automatically update and adapt to your raid progression with your API key.

### Full Clears

Part of knowing what you can open to others also includes Fully Cleared instances. With the feature enabled, an additional marker to the right side of each raid's entrance will be displayed. These markers will be [grayscale](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCg.png) until every raid encounter of the specific wing is completed, where it will then turn into a [colorized](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCc.png) marker with a blue border around it.

## Chests

In most raids, there are small, additional chests that you can loot. With the feature enabled, when you loot a chest, it's respective small chest icon in Lion's Arch Aerodome will update from <img src="https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/ChestC.png" width="15" height="15" alt="Closed Chest icon"/> to <img src="https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/ChestO.png" width="15" height="15" alt="Opened Chest icon"/>. These icons can be found at the top left and right of each raid's entrance.    
While in a raid instance, there are minimap and map chest icons. When hovered over, it tells you which chest it corresponds to in LAA, and the markers will disappear when the respective chest is looted.

## Weekly CM's









