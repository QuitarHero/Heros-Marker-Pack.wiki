# Raid Tracking

> ### Contents
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#summary)    
> 1.1. [API Requirements](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#api-requirements)    
> 1.2. [Restrictions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#restrictions)    
> 2. [Progression](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#progression)    
> 3. [Instances](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#instances)    
> 3.1. [Full Clears](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#full-clears)    
> 4. [Chests](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#chests)    
> 5. [Weekly CM's](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#weekly-cms)    
> 5.1. [Locations](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#locations)    
> 6. [Sorting and Appraisal](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking#sorting-and-appraisal)

## Summary

Raid Tracking is a combination of Progression, Chest, and Weekly CM tracking, with additional Instance clarification for what you can open.    

### API Requirements

For Progression and Instance tracking, you will need to give Blish HUD an [API key](https://account.arena.net/applications "https://account.arena.net/applications") with the **account**, **characters**, and **progression** permissions enabled.    
- `account` is forced upon creating any API key, but is also necessary to know which account you're on if you, for example, raid on multiple accounts.    
- `characters` is a permission enforced by Blish HUD.    
- `progression` is required to access the [`/v2/account/raids`](https://api.guildwars2.com/v2/account/raids?access_token= "https://api.guildwars2.com/v2/account/raids?access_token=") endpoint. Simply add your API key to the end of the link to see your information.

### Restrictions

- Only Progression and Instance tracking adapts to your API key; Chests and Weekly CM's do not.    
- Weekly CM's are not tracked in the API. No automatic solution can be provided for the time being.
- Chest and Weekly CM tracking only work by manual interaction. You must interact with a chest (with an invisible marker on top of it), and Weekly CM markers in order for tracking to occur.    
    - Because of the manual requirement for Chest and Weekly CM tracking, progress will not change if you swap accounts.    
- Weekly CM tracking only works as it does through the use of it's subcategories, most notably the "Incomplete" and "Complete" subcategories. You are more than welcome to manually toggle them as you wish, and even toggle off a boss if you don't plan on doing Weekly CM's of said boss. The "Incomplete" and "Complete" categories will reset every week back to "Incomplete".    
- The API updates about every 5 minutes; please give the markers some time to automatically update.

## Progression

When you enter Lion's Arch Aerodome, you will see grayscale and/or colorized encounter markers next to each raid's entrance.    
- [Grayscale markers](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1g.png "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1g.png") with a dark gray border display what you *haven't* completed for the week.    
- [Colorized markers](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1c.png "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1B1c.png") with a green border display what you *have* completed for the week.    

These markers will automatically update from grayscale to colorized based on your API information.    

## Instances

In addition to grayscale and colorized markers, some grayscale markers have a blue border around them. This signifies which encounter you can currently open for others. The blue border markers automatically update and adapt to your raid progression with your API key.

### Full Clears

Part of knowing what you can open to others also includes Fully Cleared instances. With the feature enabled, an additional marker to the right side of each raid's entrance will be displayed. These markers will be [grayscale](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCg.png "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCg.png") until every raid encounter of the specific wing is completed, where it will then turn into a [colorized](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCc.png "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/W1FCc.png") marker with a blue border around it.

## Chests

In most raids, there are small, additional chests that you can loot. With the feature enabled, when you loot a chest, it's respective small chest icon in Lion's Arch Aerodome will update from <img src="https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/ChestC.png" width="15" height="15" alt="Closed Chest icon"/> to <img src="https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/ChestO.png" width="15" height="15" alt="Opened Chest icon"/>. These icons can be found at the top left and right of each raid's entrance.    
While in a raid instance, there are minimap and map chest icons. When hovered over, it tells you which chest it corresponds to in LAA, and the markers will disappear when the respective chest is looted.

## Weekly CM's

Weekly CM tracking is done by manually interacting with Weekly CM markers by each relevant encounter. When interacted with, it will disappear, and a [small, yellow-gold tag](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/CmTag.png "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/Data/Raids/Track/CmTag.png") will appear in Lion's Arch Aerodome, on top of the encounter's marker. Everything resets on weekly reset.

All Weekly CM markers disappear on combat start, and reappear when getting out of combat, or on death.

### Locations

- **Keep Construct**: On the right side of the door leading into Twisted Castle, slightly inside the arena.    
- **Cairn**: On the west-most side of the arena, in a spot where you'd naturally go to glide down to progress to Mursaat Overseer.    
- **Mursaat Overseer**: On a pile of rubble to the right of the initial stairs that lead to Samarog's Door.    
- **Samarog**: To the right of the entrance to Deimos, where you glide down to the arena.    
- **Deimos**: By the north statue. Remember that once Deimos is defeated, the four statues can no longer fear and do not have collision, so you can simply walk into them and interact with the marker.    
- **Soulless Horror**: On the left side of the entryway into the River of Souls, slightly inside the arena.    
- **Dhuum**: Behind Dhuum's throne.    
- **Conjured Amalgamate**: Located in two spots:
  - **First:** To the left of the jackal portal immediately after defeating Conjured Amalgamate.  
  - **Second:** Within the jackal portal hub, slightly to the right of the center jackal portal.  
- **Twin Largos**: On the left side of the post-fight platform that transitions from the Twin Largos arena to Qadim's pre-event.    
- **Qadim**: Almost opposite of Qadim's ley-rift.    
- **Cardinal Adina**: On a corner of the main platform.    
- **Cardinal Sabir**: On the corner of the top-most platform that faces the way out of the area.    
- **Qadim the Peerless**: In-between the two stairs leading up to Qadim the Peerless's arena; adjacent to the dancing pool.

## Sorting and Appraisal

With Lua Scripts enabled, on Mythwright Gambit's door, text will appear saying either "Ectoplasms" or "Megapets" depending on what the current weekly event is. This text changes when weekly reset happens.    
Additionally, inside the instance, there are arrows and text leading you where you need to go, depending on the current weekly event.    
Category toggles are available for Lion's Arch Aerodome's text, Sorting and Appraisal's Lobby text & arrows, and the following Small Portal's text & arrows.