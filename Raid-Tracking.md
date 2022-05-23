# Raid Tracking

> ### Contents
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#summary)    
> 1.1. [API Requirements](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#api-requirements)    
> 1.2. [Restrictions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#restrictions)    
> 1. [Progression](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#progression)    
> 1. [Instances](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#instances)    
> 3.1. [Full Clears](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#full-clears)    
> 1. [Chests](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#chests)    
> 1. [Weekly CM's](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#weekly-cms)    
> 5.1. [Locations](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#locations)    
> 5.2. [Troubleshooting](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#troubleshooting) 

## Summary

Raid Tracking is a combination of Progression, Chest, and Weekly CM tracking, with additional Instance clarification for what you can open.    

### API Requirements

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

Weekly CM tracking is done by manually interacting with Weekly CM markers by each relevant encounter. When interacted with, it will disappear, and a [small, yellow-gold tag](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/CmTag.png) will appear in Lion's Arch Aerodome, on top of the encounter's marker. Once 5 markers have been interacted with, the other 8 will disappear for the rest of the week. Everything resets on weekly reset.

Generally speaking every marker should be easy enough to find, and were designed to not be intrusive to the combat encounter, convenient to interact with, and to provide as little downtime to your group's clears as possible.

### Locations

- **Keep Construct**: Once beaten, on the right side of the door leading into Twisted Castle.    
- **Cairn**: On the west-most side of the arena, in a spot where you'd naturally go to glide down to progress to Mursaat Overseer.    
- **Mursaat Overseer**: On a pile of rubble to the right of the initial stairs that lead to Samarog's Door.    
- **Samarog**: To the right of the entrance to Deimos, where you glide down to the arena.    
- **Deimos**: By the north statue. It is rotated and placed in such a way to minimize visual distraction while being easy to avoid accidentally interacting with it. Remember that once Deimos is defeated, the four statues no longer fear, and do not have collision, so you can simply walk into them and interact with the marker.    
- **Soulless Horror**: On the left side of the entryway into the River of Souls, on an outward arena spike.    
- **Dhuum**: Behind Dhuum's throne.    
- **Conjured Amalgamate**: In the middle-back of the main platform. The marker has a small boundary denoting the area to interact with it. While slightly inconvenient, it's in a spot of the arena where players don't usually go to, while still being friendly for groups that skyscale to the ley-rift to skip dialogue post-fight.    
- **Twin Largos**: On the left side of the post-fight platform that transitions from the Twin Largos arena to Qadim's pre-event.    
- **Qadim**: Almost opposite of Qadim's ley-rift.    
- **Cardinal Adina**: To the right of the Challenge Mote, by a dead tree.    
- **Cardinal Sabir**: To the left of the first few wisps that die while ascending to Sabir's starting platform.    
- **Qadim the Peerless**: Symmetrically left of the Challenge Mote at the bottom of the stairs.

### Troubleshooting

If you accidentally interact with a marker you didn't want to, simply forgot, or don't want to deal with the in-raid markers, there is a troubleshooting section in Lion's Arch Aerodome. These set of markers can be found behind the bank; go up the wooden ramp to the left of the bank, and proceed up the second wooden ramp; the markers are against the back wall. Interact with any grayscale marker of the encounter you want tracked, and interact with any colorized marker to reset its progress. Once five markers have been interacted with, all the grayscale markers will disappear until a colorized one is interacted with, in which case the grayscale ones will reappear.    
If there's ever a problem that you can't solve with these markers, feel free to hop by my [discord](https://discord.gg/rCEuzGz) and we'll get things sorted out.