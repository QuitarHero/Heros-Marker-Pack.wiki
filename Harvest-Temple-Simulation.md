> ### Contents
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#summary)  
> a. [Requirements](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#requirements)  
> b. [Restrictions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#restrictions)  
> 1. [Getting Started](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#getting-started)  
> 1. [Notable Features](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#notable-features)  
> a. [Player States](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#player-states)  
> b. [Void Pools](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#void-pools)  
> c. [Mordremoth's Wave](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#mordremoths-shock-wave-practice)  
> d. [Dragon Orbs](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#dragon-orbs)  
> e. [Zhaitan's Reach](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#zhaitans-reach-wurms)  
> f. [Expanding Orbs](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#expanding-orbs)  
> 1. [Others / Trivia](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation#others--trivia)  

## Summary

The Harvest Temple Challenge Mode Simulation is a collection of Lua Scripts that aims to emulate the full encounter, to aid players in alleviating pressure from later phases, practice mechanical movement, provide Mordremoth wave jumping practice, and provides a simple means of gamifying the simulation.  

### Requirements

Lua Scripts are required in order for the simulation to function. If you don't know how to enable Lua Scripts, please check out the home page's [set-up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up "https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up").  

### Restrictions

Does not include the following features:  
  - Jormag's Spread Breath part 2.  
  - An animated and mobile Heart during Purification Phases.  
  - Void Melters, Stormseers, Destroyers, Brandbombers, Snipers, Saltspray Dragon, Soo-Won's Void Enemies, Void Goliath, and The Obliterator.  
  - Swarms of Mordremoth in Purification 2.  
  - Heart Projectiles in Purification 3.  
  - Void Projectiles in Purification 4.  
  - Magic Hail projectiles (that come from the sky after certain mechanics complete).  
  - Other players.  
  - Good graphics.  
  - Proper unintended behavior when phasing at bugged timings.  

## Getting Started

When entering the Harvest Temple Strike Mission, in the category dropdown there will be a top-level category called: `Hero's Sim Pack`. Within this category will be 3 major subcategories: `Toggle Main Simulation`, `Toggle Mordy Wave Practice`, and `Features`. Toggling either of the first two subcategories will enable their scripts, and will begin to function once Blish HUD's 'Interact Key' has been pressed. The "Features" subcategory lists all of what the simulation provides, and visibility of mechanics, attacks, and player states can be toggled from here.  

## Notable Features

### Player States

When being hit by certain mechanics and attacks, you will get Debilitated, Infirmity, Slow and/or Influence of the Void applied to you for their respective durations (30s, 30s, 5s, 150s), persisting through phase transitions.  
Additionally, you will die or go down when hit by certain attacks (such as Soo-Won's Claw Slap and Primordus's Jaws of Destruction). When this happens, the simulation will stop at the exact moment you became incapacitated, showing where exactly you failed. From here you can review what happened - as if time stopped - and when you're done, "Interact" and the simulation will reset to the beginning.

### Void Pools

When Void Pools would happen during the encounter, a large AoE will spawn on you, following you where-ever you go, and be placed at your position after 7 seconds - just like what would actually happen in the real encounter. There is a built-in, small, jerky delay when it's about to spawn to help replicate how it actually spawns in, and for revenant hammer throwing.  
All Void Pools persist for 4 minutes, and outside of Soo-Won, will disappear on phase transition. For Soo-Won, void pools will persist when transitioning from SWp1 into Pur4 into SWp2.  
As a reminder, when practicing Void Pool movement and positioning, your normal out-of-combat speed is almost identical to your in-combat speed with swiftness (294 vs 279.3, [wiki](https://wiki.guildwars2.com/wiki/Movement_Speed#Base_speed "https://wiki.guildwars2.com/wiki/Movement_Speed#Base_speed")).

### Mordremoth's Shock Wave (+Practice)

Mordremoth's Shock Waves happen as they normally do during Mordy's phase, and apply Infirmity and Debilitated when hit (they do not give a fail-state when hit). The wave looks wireframe-ey, and aims to be more difficult-to-see like Mordremoth's wave actually is.  
It's hitbox is approximated through my own experience, video review, and plenty of research in Normal and Challenge modes. These are my findings, which are implemented as such for the simulation's wave:  
- The wave does not care about if you "jump" over the wave - as if the wave has height. Instead, it only cares if you are on the ground within a certain distance behind the wave.  
- Generally speaking, jumping while standing still is risky and is prone to still hit you. Moving towards the center - even if it's just a little bit - will greatly aide in wave jumping success.  
- There is occasional weird behavior when jumping while standing still. Sometimes, your jump action will be "eaten," causing you to not jump and get hit by the wave. As such, it is heavily advised to move while jumping.  

Additionally, there is a Mordremoth Practice Wave mode that can be toggled on. Once toggled on and you "Interact," Shock Waves will spawn with the same pattern as they normally do, with ~5 seconds inbetween wave sets.  
When you get hit by a wave, the practice will stop - just like if you got hit by a downing/killing attack in the normal simulation - allowing you to see where you failed to jump over the wave and where the wave was. "Interacting" again will reset the practice mode, and start spawning waves again. Toggle the feature off in the category menu to stop the practice mode.  
As you jump and land, a green and orange marker (respectively) will spawn, showing you where you began and ended your jump, providing a visual aide in developing reliable jumping movements and patterns. This feature can be toggled off with the `Features => Misc => Mordy Wave Player Jump Positions` category.  
As a reminder, the hitbox is approximated and not exact (as there's currently no means of getting a 100% reliable hitbox), so use this practice mode to develop jumping strategies and not so much min/maxing how far you need to move/jump to avoid the wave.  

> [!NOTE]
> Please do not have both the main simulation and the practice mode enabled at the same time. They are not compatible and will result in unintended behavior.

### Dragon Orbs

At the start of Purification 3, 5 Dragon Orbs will spawn (with randomized dragon colors) and circle around the arena as they normally do. Getting hit by a dragon orb will apply Slow to you for 5 seconds (this is mostly to let you know you touched a dragon orb). They will persist into SWp1, spawn Soo-Won's orb, and despawn when transitioning into Purification 4. At SWp2 they will all respawn and circle around the arena again until failure/completion of the phase.  
To get reliable SWp1 dragon orb positions, you must stay in Purification 3 for as long as it'd normally take for your group, since where they are for SWp1's mechanics is dependent on how long Purification 3 takes.  
On the technical side, all dragon orbs have a ramp-up period, where the curve they take is different to the actual radius they rotate with for the rest of their lifetime. Additionally, dragon orbs spawn in 1 second faster in SWp2 than at Pur3. Numbers and details can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-P3.lua#L6-L37 "/markers/scripts/Simulation/HT-P3.lua#L6-L37").  

### Zhaitan's Reach (Wurms)

During Zhaitan, 3 Zhaitan's Reach will spawn in semi-random positions, perform their Slam / Thrash / Thrash / Slam rotation, then die, respawning after each Share the Void ends.  
Currently getting hit by them does nothing, but their AoE's and attack speeds are accurate to help alleviate the pressure of reacting to them while going out for void pools / spread.  
To go into their details, after analyzing ~40 HTcm logs, they seem to have a rough area they spawn in ([pic](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/others/Research%20Reference/zhaitan%20wurm%20spawn%20pic.png "/others/Research Reference/zhaitan wurm spawn pic.png")). Triangulating the furthest out spawns in each section results in [these](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D5.lua#L54 "/markers/scripts/Simulation/HT-D5.lua#L54") rough spawn positions, with a [radius](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D5.lua#L80 "/markers/scripts/Simulation/HT-D5.lua#L80, 13.4 * 39.3701") of ~530. They all have slightly delayed spawns, but generally spawn in the order of: Close, Mid, Far, and spawn within a span of ~1.5 seconds. Additional research can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/others/Research%20Reference "https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/others/Research%20Reference").

### Expanding Orbs

Expanding orbs are the Center/Purification orbs that work as the encounter's enrage timer, and are implemented accurately in all phases. When they expand enough to cover the entire arena ([90](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-Main.lua#L12 "/markers/scripts/Simulation/HT-Main.lua#L12") seconds in purification phases and [126](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-Main.lua#L12 "/markers/scripts/Simulation/HT-Main.lua#L12") seconds during dragonvoid phases), the encounter will automatically reset to the beginning (as that's considered a failure state).  
From my research, expanding orbs are 25-sided polygons that expand every [3039](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-General.lua#L22 "/markers/scripts/Simulation/HT-General.lua#L22") milliseconds, have a [500](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-General.lua#L23 "/markers/scripts/Simulation/HT-General.lua#L23") millisecond fade in/out period, have specific [sizes](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-General.lua#L16-L17 "/markers/scripts/Simulation/HT-General.lua#L16-L17") they expand to, and slowly get [darker](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-General.lua#L266 "/markers/scripts/Simulation/HT-General.lua#L266") over time.  
When you touch any expanding orb, it will apply Influence of the Void on you for 150 seconds. They also do not persist for ~6 seconds when transitioning phases.  

## Others / Trivia

### Polygonal AoE's

Most circle AoE's in Guild Wars 2 are not actually circles, but multi-sided polygons. The simulation uses circles instead as they're far easier on the eye, and I'm not 100% sure they're actually 25-sided polygons; it's just what fits best when researching expanding orbs.  

### Projectile Accuracy

When projectiles land on terrain - most easily seen when it also creates an AoE - it will do it's utmost to hit at the center, but rarely do so; instead creating an AoE *slightly* closer to you/the enemy. For example, for Zhaitan's Putrid Deluge (spit), Zhaitan shoots out 20-22 projectiles. The orange AoE indicator on the ground is *not* where the projectile will actually hit and create it's red AoE, but instead it will be slightly closer to Zhaitan, becoming more and more inaccurate the further the AoE is from Zhaitan. It's the reason why a player could be standing "outside" of the AoE before it lands, but still gets hit by it if they're close to the orange indicator.  
Due to this, I do my utmost to provide AoE indicators that are accurate after they land, and Zhaitan's Putrid Deluge accounts for this. A feature that does *not* account for this is Mordremoth's Poison Scream (spit), as there is no information in `.zevtc` files that displays their time-of-impact, only when the indicators initially spawn. Lots of video review was done to approximate their [impact times](https://github.com/QuitarHero/Heros-Marker-Pack/blob/5c542172a9727e055d780b56524d4cf11e0b9ba9/markers/scripts/Simulation/HT-D4.lua#L24-L25 "/markers/scripts/Simulation/HT-D4.lua#L24-L25").  

### Hitboxes

There are 3 types of hitboxes in Harvest Temple:  
**1.)** The Red Circle Hitbox. This is the normal hitbox that's present whenever the Dragonvoid is fought. It functions identically to other gadget bosses (such as Soo-Won in Dragon's End and the Fire Elemental world boss in Metrica Province). Some projectiles get eaten when trying to shoot outwards from within the hitbox, and AoE's have a larger area to hit the Dragonvoid due to the hitbox's large size.  
**2.)** The Target Indicator. While not *actually* a hitbox, it's the main interactable you use in order to attack and navigate around the Dragonvoid.  
**3.)** The "Actual" Hitbox.  
**3.1.)** When looking at where the Dragonvoid spawns, slightly to the left, if you were to attack with a melee weapon, you would see that you're able to complete auto-attack chains. That's because that's the position all 6 dragons actually spawn at; *not* at the Target Indicator. While generally not relevant, it creates a plethora of smaller, optimization issues when spending a lot of time on the encounter, such as traps not activating, projectiles getting eaten, mines automatically being activated, targetting issues, etc.  
**3.2.)** When spending a lot of time on the encounter - such as progressing through Harvest Temple challenge mode - this hitbox needs to be accounted for to ensure consistent behavior. For example, when stealthing at the beginning of Kralkatorrik, if a trap, mine, or necro mark hasn't been triggered, it will reveal that player, causing a failed stealth, which makes Kralkatorrik more difficult to complete. The cause of this is the trap, mine, or necro mark was not placed close enough to the actual hitbox in order to automatically activate.  
**3.3.)** When shooting projectiles at the Dragonvoid - such as from the typical Primordus stacking spot - some projectiles will not connect. That's because the actual hitbox (which is shaped as a curved '+') stands in the way between the player and the target indicator, and when projectiles hit the actual hitbox, it's as if they hit an invulnerable enemy, or terrain, and disappear.  
**3.4.)** Another example is when using Revenant's [Greatsword 5](https://wiki.guildwars2.com/wiki/Eternity%27s_Requiem "https://wiki.guildwars2.com/wiki/Eternity%27s_Requiem") skill, there are 5 guaranteed impacts which attack the targetted enemy, and 9 random impacts within a radius around the player. If at any point during the cast time of GS5 the player is too close to the actual hitbox, all 5 guaranteed impacts will hit the actual hitbox instead, resulting in all 5 of them being eaten and not doing any damage. This means that the revenant player has 2 options on how to deal with GS5; the first is to accept that all 5 guaranteed impacts will be eaten, and stand roughly at the Target Indicator to have all 9 random impacts hit the Dragonvoid; the second is to stand to the right of the Dragonvoid (towards the edge of the Red Circle Hitbox) and use GS5 to get the guaranteed 5 impacts on the Target Indicator, and hope you get good luck on the other 9 random impacts. Since the actual hitbox always exists - even before the encounter begins - you can see this behavior in action when using GS5.