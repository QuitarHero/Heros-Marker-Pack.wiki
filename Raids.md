## Contents
> 0. [**General**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#general)
> 1. [**Spirit Vale**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#spirit-vale)    
> a. [Vale Guardian](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#vale-guardian)    
> b. [Spirit Woods](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#spirit-woods)    
> c. [Gorseval](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#gorseval)    
> d. [Sabetha](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#sabetha)
> 2. [**Salvation Pass**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#salvation-pass)    
> a. [Slothasor](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#slothasor)    
> b. [Bandit Trio](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#bandit-trio)    
> c. [Matthias](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#matthias)
> 3. [**Stronghold of the Faithful**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#stronghold-of-the-faithful)    
> a. [Keep Construct](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#keep-construct)    
> b. [Twisted Castle](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#twisted-castle)    
> c. [Xera](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#xera)
> 4. [**Bastion of the Penitent**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#bastion-of-the-penitent)    
> a. [Cairn](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#cairn)      
> b. [Samarog](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#samarog)    
> 5. [**Hall of Chains**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#hall-of-chains)    
> a. [Soulless Horror](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#soulless-horror)    
> b. [Statues](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#statues)    
> c. [Dhuum](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#dhuum)
> 6. [**Mythwright Gambit**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#mythwright-gambit)    
> a. [Conjured Amalgamate](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#conjured-amalgamate)    
> b. [Twin Largos](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#twin-largos)    
> c. [Qadim](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#qadim)
> 7. [**The Key of Ahdashim**](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#the-key-of-ahdashim)    
> a. [Cardinal Sabir](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#cardinal-sabir)    
> b. [Cardinal Adina](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#cardinal-adina)    
> c. [Qadim the Peerless](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids#qadim-the-peerless)

## General:

<details>
<summary><b>Future Features</b></summary>
- Something I've been wanting to do is a <b>Boss Tracker</b> for your weekly kills, and how it'd work is as such: Boss pictures would be above each door with either a ✔️ or a ❌ on the picture showing whether you've killed it or not, with a potential feature of a border around the instance of the boss you have. If you've full cleared a wing, a ⭐ would show up above the wing with each boss's picture having a ✔️ .
    <details>
    <summary>Limitation</summary>
    <i>In short, Blish doesn't have anywhere near the amount of support that'd be needed to make something like this happen. It requires advanced behaviors (i.e. cross-marker compatibility) in conjunction with API attributes.</i>
    </details>
- I also want to do a <b>CM Tracker</b> for each applicable encounter, with a ⭐ (or something like it) on a different corner of a boss's picture (above explanation) so you can easily see what you've done.
    <details>
    <summary>Limitation</summary>
    <i>This needs the same requirements as the Boss Tracker before it can be done.</i>
    </details>
- <b>Wing Names</b> above each wing's door in the Aerodome is a little feature I'd like to have.
    <details>
    <summary>Limitation</summary>
    <i>What makes this feature not comfortable for me to add to the pack is the lack of title `fade` and `rotate` support.</i>
    </details>
- A <b>Chest Tracker</b> in the Aerodome so you can see what chests you've opened in W1-6.
    <details>
    <summary>Limitation</summary>
    <i>This requires cross-marker communication & compatibility; advanced behaviors.</i>
    </details>
</details>

## Spirit Vale

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
<br>
- <b>Speed Mushroom</b> support is awaiting an improved Blish <code>behavior="4"</code> that shows you how much time remains before the mushroom resets.
<br>
- There are more <b>Trigger Lines</b> I'd like to implement, but what exists tend to be what's relevant.
</details>

### Vale Guardian:

✔️ A **Boundary** surrounds Vale Guardian to show how close you can get to the boss before you aggro him.

### Spirit Woods

✔️ I've discovered a way to **skip** sections of **Spirit Woods** and make other sections of it faster.

<details>
<summary><b>Profession Support</b></summary>
<img src="https://wiki.guildwars2.com/images/a/a9/Mirage_tango_icon_200px.png" width="15" height="15"> Mirage - <a href="https://wiki.guildwars2.com/wiki/Mirage_Thrust">Mirage Thrust</a> + <a href="https://wiki.guildwars2.com/wiki/Portal_Entre">Portal</a>
<br>
<img src="https://wiki.guildwars2.com/images/6/61/Daredevil_tango_icon_48px.png" width="15" height="15"> Daredevil - <a href="https://wiki.guildwars2.com/wiki/Vault">Vault</a> + <a href="https://wiki.guildwars2.com/wiki/Shadow_Portal">Shadow Portal</a>
<br>
<i>Other classes have the ability to perform this skip, but they don't have portals, so it'd solely be used to run ahead to the last wall.</i>
</details>

✔️ **Trigger Lines** (or trails) show you how far up you can go before you need to teleport past the capture point activation zone. These trails will only show for Thief and Mesmer (since they're the only classes with portals).

### Gorseval:

✔️ A **Boundary** is displayed (only when you get close to it) to show how far up to the boss you can be before you begin the fight.

✔️ The four **Spirit Spawns** are marked to support zerg/entangle strat, double split, and quad split.

### Sabetha:

✔️ A **Boundary** is displayed on the bridge (only when you get close to it) to show how far up to the boss you can be before you begin the fight.

✔️ **Directional Markers** are at each cannon platform to help orient players as to which cannon they need to go to next.

❔ **Timers** are only supported by Taco. The timer displays which cannon(eer) is next with a 30s countdown. This timer is forced.

## Salvation Pass:

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
<br>
- <b>Poison Mushroom</b> markers for each and every individual green mushroom in Slothasor's arena. The purpose of this is to clearly communicate what mushrooms an eater must eat. It would be flexible for <i>any</i> strategy any group can have.
</details>

### Slothasor:

✔️ All four **Mushroom** spawns are marked.

❔ **Timers** are only supported by Taco. The timer displays mushroom and slubling spawns. This timer is optional (meaning you need to run over a point to start it) and begins when you run over the first mushroom.

### Bandit Trio:

✔️ **Boss, Beehive, and Oil** stack spots are marked.

### Matthias:

✔️ A **boundary** surrounds Matthias (only when you get close to it) showing how close to the boss you can be before you begin the fight.

✔️ All four **Wells** are marked with Arrow/Circle/Heart/Square to help orient people to the next well.

❔ **Timers** are only supported by Taco. This timer displays the first four Sacrifice timings and all Corruption (well) timings. This timer is optional (meaning you need to run over a point to start it) and begins when you run over the Bloodstone Shard on the ground (middle of room).

## Stronghold of the Faithful:

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
<br>
- A <b>Timer</b> for tanking Xera effectively in phase 2? <i>Unsure whether I want to implement this. It'd be an optional timer.</i>
</details>

### Keep Construct:

✔️ A boundary surrounds KC (only when you get close to it) to show how close to the boss you can be before you begin the fight.

✔️ All three **Green Circles** are marked for you to accurately place real squad markers.

✔️ All five **Rifts** are marked. While not useful for most groups, it's good to know they exist if you want to theorycraft ways to help make multi-orb pushing faster.

✔️ One of five **spots** available has been marked for a easy way to **1-orb** KC, or make multi-orb KC faster.

### Twisted Castle

✔️ A trail showcasing where you should be for the **1st Button Skip** is provided.    

<details>
<summary><b>Profession Support</b></summary>
<img src="https://wiki.guildwars2.com/images/5/55/Elementalist_tango_icon_48px.png" width="15" height="15"> Elementalist - <a href="https://wiki.guildwars2.com/wiki/Fiery_Whirl">Fiery Greatsword</a> or <a href="https://wiki.guildwars2.com/wiki/Ride_the_Lightning">Ride the Lightning</a>
<br>
<img src="https://wiki.guildwars2.com/images/d/dd/Engineer_tango_icon_48px.png" width="15" height="15"> Engineer - <a href="https://wiki.guildwars2.com/wiki/Rocket_Boots">Rocket Boots</a>
<br>
<img src="https://wiki.guildwars2.com/images/5/53/Guardian_tango_icon_48px.png" width="15" height="15"> Guardian - <a href="https://wiki.guildwars2.com/wiki/Leap_of_Faith">Leap of Faith</a>
<br>
<img src="https://wiki.guildwars2.com/images/a/a9/Mirage_tango_icon_200px.png" width="15" height="15"> Mirage - <a href="https://wiki.guildwars2.com/wiki/Mirage_Thrust">Mirage Thrust</a>
<br>
<img src="https://wiki.guildwars2.com/images/3/39/Reaper_tango_icon_48px.png" width="15" height="15"> Reaper - <a href="https://wiki.guildwars2.com/wiki/Death%27s_Charge">Death's Charge</a>
<br>
<img src="https://wiki.guildwars2.com/images/b/b5/Ranger_tango_icon_48px.png" width="15" height="15"> Ranger - <a href="https://wiki.guildwars2.com/wiki/Swoop">Swoop</a> or <a href="https://wiki.guildwars2.com/wiki/Monarch%27s_Leap">Monarch's Leap</a>
<br>
<img src="https://wiki.guildwars2.com/images/9/91/Druid_tango_icon_48px.png" width="15" height="15"> Druid - <a href="https://wiki.guildwars2.com/wiki/Ancestral_Grace">Ancestral Grace</a>
<br>
<img src="https://wiki.guildwars2.com/images/6/61/Daredevil_tango_icon_48px.png" width="15" height="15"> Daredevil - <a href="https://wiki.guildwars2.com/wiki/Unhindered_Combatant">Unhindered Combatant</a> (dodge jump)
<br>
<img src="https://wiki.guildwars2.com/images/2/28/Warrior_tango_icon_48px.png" width="15" height="15"> Warrior - <a href="https://wiki.guildwars2.com/wiki/Savage_Leap">Savage Leap</a>
</details>

✔️ All five required **Buttons** have been marked so you may yell at your group when someone forgets a button and know which one it is.

✔️ The **doors** have been **numbered** to show where in the typical TC cheese each button lies, as well as which button wasn't hit to activate the last two doors to do the final run and complete TC.

### Xera:

✔️ **Tanking Markers** are provided to show where the tank must go for phase 2. These tanking markers assume you can meet the DPS check to stay in middle in phase 1 (else you just go to marker #3).

## Bastion of the Penitent:

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
<br>
- So something I've put some work into in my spare time are the <b>locations of cairn greens</b> for all four phases. Right now I have all of phase 1 noted down, but the format that I'm doing it in is poor. <i>I'm waiting for a Blish behavior / feature that allows markers to have the equivalent of Taco's ranged circles around them.</i>
<br>
- A <b>Dispel Timer:</b> for regular and CM mode for Mursaat Overseer. <i>Right now it's currently implemented in Taco, but I'm just not a fan of how you activate it, and I'm just waiting for Blish support to tackle this again.</i>
<br>
- A <b>CM Timer:</b> for Blues for MO CM. <i>I'm not sold on whether this would actually be useful, so I haven't put in the time to re-implement it.</i>
<br>
- A <b>Regular Timer</b> for Samarog. <i>While I have it completely done and implemented for Taco, I don't have a good spot to put it, and I'd prefer to have Blish support before I tackle it again.</i>
<br>
- A <b>CM Timer</b> for Samarog. <i>While I have it completely done, I don't have a good spot to put it, and I'd prefer to have Blish support before I tackle it again.</i>
<br>
- Markers for <b>Samarog CM's Spears</b> and the order that they spawn in. <i>This needs support for markers with ranged circles around them, else they'd look terrible.</i>
<br>
- An <b>Unnatural Signet Timer</b> for Deimos. <i>I currently have one implemented in Taco, but I don't like the implementation, so I haven't bothered to tackle it again until Blish support comes for Timers.</i>
</details>

✔️ Markers showing the Rubble Piles to open **Samarog's Door** are provided (if you don't have a thief available to easily open the door).

### Cairn:

✔️ Simple markers are provided to show where **Agony** people go when they get it. The markers assume you do a Kiting strategy.

❔ **Timers** are only supported by Taco. This timer shows approximately when Agony is applied to the furthest player away. This timer is optional, and begins when you run over the 'start timer' marker (a bit off stack).

### Samarog:

✔️ A **Boundary** is displayed around the typical stack spot to show how close to the boss you can be before you begin the fight.

## Hall of Chains:

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
</details>

### Soulless Horror:

✔️ **Directional Markers** are provided to help orient players as to where the walls come from.

### Statues:

✔️ Eight **Directional Markers** are provided to mark however you want to help call out greens people need to get for Broken King.

✔️ Three **Orb Spawn** Markers are provided, marking where the light orbs spawn for the throwers.

### Dhuum:

✔️ **Greens** are categorized by which green you're doing (you'll have to manually select which one you're doing in the marker category), and are numbered 1/2/3/4/5/6/7 respectively. When pressing "F" near the marker, it will dissapear until you either reload the instance or reload markers.    
*Improved support for greens will come in the future when Blish provides the necessary behaviors and timer functionality.*

✔️ A **Death AoE** rotates where you collect orbs so you know how close to the center you can get before you die.

❔ **Timers** are only supported by Taco. This timer displays Green, Soul Split, and Dip timings. This timer is optional, and begins when you run over the fourth reaper that spawns (or g1's second green). A timer for groups that start on the left side is provided, and disabled by default; uncomment it in `locationaltimers.xml` for left side support; this timer starts on the sixth reaper that spawns (or g3's second green).

## Mythwright Gambit:

<details>
<summary><b>Future Features</b></summary>
- Full <b>Chest</b> support is awaiting at <i>minimum</i> a Blish behavior that resets at weekly reset.
<br>
- I've been playing around with a <b>Twin Largos Timer</b> for each platform/boss, but I need to do more research before I consider any implementation.
<br>
- Qadim <b>Portal Locations</b> for roleplay phase.
</details>

### Conjured Amalgamate:

✔️ A **Boundary** is displayed on the platform showing how close you can get to the boss before the fight begins.

✔️ Markers for **Sword** and **Shield** sides of the platform are provided to help orient players for their respective collections.

### Twin Largos:

✔️ **Directional Markers** are provided that move down with Kenut's platform to help orient players as to which boss they need to go to once Kenut reaches 50%.

### Qadim:

✔️ **Directional Markers** are provided to help players orient themselves as to which Pyre they need to go to for phases 1/2.

✔️ Optimal **Lamp Paths** are displayed within the lamp to direct players through the lamp.

## The Key of Ahdashim:

### Cardinal Sabir:

✔️ A **Boundary** is displayed to show how close you can get to the boss before you begin the fight.

### Cardinal Adina:

✔️ **Directional Markers** are provided to help orient players as to which side of the platform they need to be on for all hand phases.

✔️ **Pillar Markers** provide a way to place pillars in a static location (close to boss) that works for each phase.

### Qadim the Peerless

✔️ **Pylon Markers** show in which order the Pylons will be destroyed.

✔️ The **Fire Markers** provide optimal fire placement spots that makes Anomalies easy to deal with for the entire fight, including sub-20%.