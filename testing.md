> ### Contents
> 1. [Summary]()  
> 1.1. [Requirements]()  
> 1.2. [Restrictions]()  
> 1. [Getting Started]()



## Summary

The Harvest Temple Challenge Mode Simulation is a collection of Lua Scripts that aims to emulate the full encounter, to aid players in alleviating pressure from later phases, practice mechanical movement, provide Mordremoth wave jumping practice, and provides a simple means of gamifying the simulation.  

### Requirements

Lua Scripts are required in order for the simulation to function. If you don't know how to enable Lua Scripts, please check out the home page's [set-up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up "https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up").  

### Restrictions

- Does not include the following features:  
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







## Features

### General

#### Player States
**Category:** `Hero's Sim Pack => Features => Player States`  
• `Infirmity` Displays the [Infirmity](https://wiki.guildwars2.com/wiki/Infirmity "https://wiki.guildwars2.com/wiki/Infirmity") debuff for 30 seconds.  
• `Debilitated` Displays the [Debilitated](https://wiki.guildwars2.com/wiki/Debilitated "https://wiki.guildwars2.com/wiki/Debilitated") debuff for 30 seconds.  
• `Influence of the Void` Displays the [Influence of the Void](https://wiki.guildwars2.com/wiki/Influence_of_the_Void "https://wiki.guildwars2.com/wiki/Influence_of_the_Void") debuff for 180 seconds.  
• `Slow` Displays the [Slow](https://wiki.guildwars2.com/wiki/Slow "https://wiki.guildwars2.com/wiki/Slow") condition for 5 seconds.  
• `Downed` Displays a Downed marker at your current location where you would be guaranteed to go down from a mechanic or attack. The simulation will stop at the precise moment in time you got downed, allowing you to review how you went down. The simulation will then prompt you to reset it at your convenience.  
• `Death` Displays a Death marker at your current location where you would be guaranteed to die from a mechanic or attack. The simulation will stop at the precise moment in time you died, allowing you to review how you died. The simulation will then prompt you to reset it at your convenience.  
**Code:** [HT-General.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L124-L199 "/markers/scripts/Simulation/HT-General.lua#L124-199")  
**Description:** Displays various types of [player states](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L124-L199 "/markers/scripts/Simulation/HT-General.lua#L124-L199"), usually in the form of a marker that follows you around for a set duration after getting hit by a mechanic or attack.  

#### Expanding Orbs
**Category:** `Hero's Sim Pack => Features => General => Expanding Orb`  
• `First` Displays the center/one of Purification Phases' expanding orbs.  
• `Second` Displays one of Purification Phases' expanding orbs.  
• `Third` Displays one of Purification Phases' expanding orbs.  
• `Fourth` Displays one of Purification Phases' expanding orbs.  
**Code:** [HT-General.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L201-L271 "/markers/scripts/Simulation/HT-General.lua#L201-271")  
**Description:** Displays the various types of expanding orbs throughout the encounter that serve as the encounter's inferred enrage timer. Getting hit by it's AOE will apply the [Influence of the Void](https://wiki.guildwars2.com/wiki/Influence_of_the_Void "https://wiki.guildwars2.com/wiki/Influence_of_the_Void") debuff.  
• Their AOE's are 25-sided polygons that are precisely [sized](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L16-L17 "/markers/scripts/Simulation/HT-General.lua#L16-L17") and expand at specific <u><span title="3039.86956521739ms">timings</span></u> *(including the funky behavior of expanding out and fading the previous AOE's simultaneously)* to replicate it's actual behavior.  

#### Share the Void
**Category:** `Hero's Sim Pack => Features => General => Share the Void`  
**Code:** [HT-General.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L370-L411 "/markers/scripts/Simulation/HT-General.lua#L370-L411")  
**Description:** Displays every dragon's Share the Void sets. These markers fade-in, have an inner-shrinking AOE, fade-out after they expire, and all last for <u>6556ms</u>.  

#### Targetted Expulsion (Spread)
**Category:** `Hero's Sim Pack => Features => General => Spreads`  
**Code:** [HT-General.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L338-L368 "/markers/scripts/Simulation/HT-General.lua#L338-368")  
**Description:** Displays [Targetted Expulsion](https://wiki.guildwars2.com/wiki/Targeted_Expulsion "https://wiki.guildwars2.com/wiki/Targeted_Expulsion") AOE's on the player. These markers fade-in, follow the player around, have an inner-expanding AOE, fade-out after they expire, and all last for <u>5000ms</u>.  

#### Void Pools
**Category:** `Hero's Sim Pack => Features => General => Void Pools`  
**Code:** [HT-General.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L273-L336 "/markers/scripts/Simulation/HT-General.lua#L273-L336")  
**Description:** Displays Void Pool AOE's on the player.  
• These markers have a quick initial expansion, follow the player, have an inner-expanding AOE, fade-out after they expire, last for <u>7000ms</u>, and are placed at your current position when void pools are to be placed. They also have intentionally off-putting [placement behavior](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-General.lua#L314-L318 "/markers/scripts/Simulation/HT-General#L314-318") to accomodate revenant [hammer 3](https://wiki.guildwars2.com/wiki/Phase_Smash "https://wiki.guildwars2.com/wiki/Phase_Smash") throwing.  
• All void pools last 4 minutes, and disappear on phase transition for the first 5 dragons. Starting at Soo-Won P1, void pools do *not* reset, but persist throughout Purification 4 and Soo-Won P2.  

---

### Dragon Attacks

#### Jormag's Void Pool Breath
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Jormag => Void Pool Breath`  
**Code:** [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L108-L182 "/markers/scripts/Simulation/HT-D1.lua#L108-L182")
**Description:** Displays both parts of Jormag's Void Pool Breath. Getting hit by the 2nd half of Jormag's Void Pool Breath (when the markers go in a CCW circle) will apply the <u>Debilitated</u> debuff.

#### Jormag's Grasp
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Jormag => Grasp`  
**Code:** [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L184-L248 "/markers/scripts/Simulation/HT-D1.lua#L184-L248")  
**Description:** Displays all 10 AOE's that are part of Jormag's Grasp attack.  
• Targets the player, creates AOE's around the player in a circle formation *(6 AOE's make a full rotation)*, and moves a random direction after <u>1.5s</u> for <u>1s.</u>  

#### Jormag's Spread Breath
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Jormag => Spread Breath`  
**Code:** [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L250-L293 "/markers/scripts/Simulation/HT-D1.lua#L250-L293")  
**Description:** Displays the first half of Jormag's Spread Breath.  

#### Jormag's Frost Meteor (Slippery Attack)
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Jormag => Frost Meteor`  
**Code:** [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L295-L363 "/markers/scripts/Simulation/HT-D1.lua#L295-L363")  
**Description:** Displays Jormag's Frost Meteor attack.  
• A projectile shoots out where Jormag's head would be while also displaying a quick large-attack indicator, and upon hitting the center, creates a fairly hard-to-see blue AOE that expands out of the center, lasting for a total of <u>9800ms</u>.  

#### Primordus's Jaws of Destruction (Chomp)
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Primordus => Jaws of Destruction`  
**Code:** [HT-D2.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D2.lua#L40-L70 "/markers/scripts/Simulation/HT-D2.lua#L40-L70")  
**Description:** Displays Primordus's Jaws of Destruction attack. Shows the <u>7000ms</u> attack indicator, and the <u>5000ms</u> lingering red AOE. Failure to get out in time, or getting hit by the red AOE while it's active will result in death.  

#### Primordus's Lava Slam (Chin Boop)
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Primordus => Lava Slam`  
**Description:** Displays Primordus's Lava Slam. Getting hit by this attack will result in your "death".  

#### Kralkatorrik's Beams (Sides & Center)
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Kralkatorrik`  
**Description:** Displays Kralkatorrik's Side and Center Beams. Getting hit by a beam will result in you going "down".  






All features below are under the, `Hero's Sim Pack => Features => Dragon Attacks` category.  

| Mechanic | Category | Code | Description |
| ------ | -------- | ---- | ----------- |
| Jormag's Void Pool Breath | `Jormag => Void Pool Breath` | [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L108-L182 "/markers/scripts/Simulation/HT-D1.lua#L108-L182") | Displays both parts of Jormag's Void Pool Breath. Getting hit by the 2nd half of Jormag's Void Pool Breath (when the markers go in a CCW circle) will apply the <u>Debilitated</u> debuff. |
| Jormag's Grasp | `Jormag => Grasp` | [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L184-L248 "/markers/scripts/Simulation/HT-D1.lua#L184-L248") | Displays all 10 AOE's that are part of Jormag's Grasp attack.<br>• Targets the player, creates AOE's around the player in a circle formation *(6 AOE's make a full rotation)*, and moves a random direction after <u>1.5s</u> for <u>1s.</u> |
| Jormag's Spread Breath | `Jormag => Spread Breath` | [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L250-L293 "/markers/scripts/Simulation/HT-D1.lua#L250-L293") | Displays the first half of Jormag's Spread Breath. |
| Jormag's Frost Meteor | `Jormag => Frost Meteor` | [HT-D1.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D1.lua#L295-L363 "/markers/scripts/Simulation/HT-D1.lua#L295-L363") | Displays Jormag's Frost Meteor attack.<br>• A projectile shoots out where Jormag's head would be while also displaying a quick large-attack indicator, and upon hitting the center, creates a fairly hard-to-see blue AOE that expands out of the center, lasting for a total of <u>9800ms</u>. |
| Primordus's Jaws of Destruction | `Primordus => Jaws of Destruction` | [HT-D2.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D2.lua#L40-L70 "/markers/scripts/Simulation/HT-D2.lua#L40-L70") | Displays Primordus's Jaws of Destruction attack. Shows the <u>7000ms</u> attack indicator, and the <u>5000ms</u> lingering red AOE. Failure to get out in time, or getting hit by the red AOE while it's active will result in death. |
| Primordus's Lava Slam | `Primordus => Lava Slam` | [HT-D2.lua](https://github.com/QuitarHero/Heros-Marker-Pack/blob/8a3c03ef8029e771dea04f5859eadd2cc0dca87c/markers/scripts/Simulation/HT-D2.lua#L72-L114 "/markers/scripts/Simulation/HT-D2.lua#L72-L114") | Displays Primordus's Lava Slam. Getting hit by this attack will result in death. |









#### Kralkatorrik's Crystal Barrage
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Kralkatorrik => Crystal Barrage`  
• `AoE Indicators` Displays the ground indicators where Crystal Barrages lands.  
• `Projectiles` Displays the projectiles that come from where Kralk's head would be.  
**Description:** Displays Kralkatorrik's Crystal Barrages.  

#### Mordremoth's Poison Scream
**Category:** `Hero's Sim Pack => Features => Dragon Attacks => Mordremoth => Poison Scream`  
