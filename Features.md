<!-- ==================== TOP-LEVEL FEATURES ==================== -->
## Categories
Categories are the core of the [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing "Pathing Module")'s UI structure, allowing the user to have control over what's shown based on how the marker pack developer set-up their category structure. Most marker pack developers have a top-level category that differentiates their features from other developers - such as this pack using: "Hero's Pack" - to aid users in knowing where a specific feature comes from. Additionally, most marker pack developers develop around the Pathing Module's [Smart Categories](https://old.blishhud.com/docs/markers/overview/managingmarkers#simplified-menus "Smart Categories") feature, which makes only the specific map's categories and features display to the end-user.

## Markers
A Marker is a [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing "Pathing Module") entity that exists within the game. Usually having a texture, markers can perform a variety of functions depending on how the marker is configured, such as displaying if an achievement is incomplete, where something is in the world, text reminders and notifications, and more. More information about the functions a marker can perform can be found [here](https://old.blishhud.com/docs/markers/ "Marker Docs").

## Trails
A Trail is a [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing "Pathing Module") entity that exists within the game. Usually in the form of a textured line, trails can display information differently to what a single or set of markers can accomplish, such as a guiding line to follow somewhere, or a visible boundary around an area. More information about the functions a trail can perform can be found [here](https://old.blishhud.com/docs/markers/ "Marker Docs").

## Scripts
Scripts are [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing "Pathing Module") Lua Scripts that allow Markers and Trails to perform functions not otherwise possible by default. They are initialized via a top-level script file, called [`pack.lua`](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/pack.lua "pack.lua"), and this marker pack's scripts can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/markers/scripts "/markers/scripts").

<!-- ==================== MARKER PACK FEATURES ==================== -->
## Marker Pack Features

Below is a list of common features that this marker pack provides.

### AOE Markers
AOE markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") in varying shapes and sizes - usually rotated and placed on the ground - displaying the size and shape of specific mechanics and AoE's. These markers aim to help players learn, strategize, and mark effectively by knowing where specific attacks and mechanics will hit and their actual size.

### Boundary
A Boundary is a [Trail](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#trails "Trail") around an enemy or an area that displays a border that when passed, will begin the specified encounter. This is a feature to help minimize downtime and early starts to an encounter when a player moves too close to an encounter's threat range, starting the encounter. Most boundaries are toggled on by default, are denoted by a red line on the ground, and usually have a [script](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#scripts "Script") associated with them, making them disappear when the player is in combat.

### Directions
Directional markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") around an encounter's arena to help aide players in orienting themselves for relevant mechanics, attacks, and locations. They are displayed as the main letter(s) for a direction, such as 'N' for North, 'E' for East, and 'SW' for South-West. Directional markers are usually rotated to face into the arena, and only show from their relevant side (so they can only be seen within 180 degrees; or are culled).

### Dot Markers
Dot markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") within an encounter's arena to either help squad commanders place commander markers at precise locations, or to aide in player positioning for relevant skips and mechanics. Some dot markers may have a [border](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/General/dot-border.png "/markers/Assets/General/dot-border.png") around them to aid in visual clarity. Usually not described in categories as dot markers, they are prevalent throughout [Raid]() and [Strike]() encounters.

### Max Melee
Max Melee is a [Trail](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#trails "Trail") around an enemy that displays how far a player can be from an enemy and still be able to hit them. This feature helps optimize player positioning while in combat, usually in the form of ensuring that the correct players perform their mechanical jobs. Guild Wars 2 provides this information by default, denoted by a horizontal red line above a skill that displays when an enemy is targetted and the player is within range; this feature provides an additional method to visualize that information. Most max melee trails are toggled on by default and are denoted by a red circle on the ground.

### Numerical Markers
Numerical markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") at relevant locations within an encounter's arena to help aide players in knowing where specific locations are while in combat, and their order-of-operations. They're displayed as numbers, so '1' for One, '2' for Two, and '4' for Four. An example of numerical markers would be Slothasor's [Mushroom Numbers](), displaying where each of it's 4 mushrooms are via '1/2/3/4'.

### Script Markers
Script markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") that only work when Lua Scripts are enabled. They perform functions and provide features not otherwise possible with the base marker attributes. An example of script markers would be [Twin Largos Aide]().  

### Skip Markers
Skip markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") within specific sections of an instance to aide players in knowing where and how-to perform various skips to optimize the completion of a section of an instance. Mostly in [Fractals]() and display profession-specific information based on the player's current profession, they serve to remind players and provide a basic method of guidance in the completion of various skips. An example of skip markers would be Uncategorized's [Harpy Skip]() markers.

### Slaying Markers
Slaying markers are informational [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") around an encounter's arena to remind players what the best power enhancements and sigils are for an encounter. These markers include specifying Slaying Potions; such as a [Potion of Slaying Scarlet Armies](https://wiki.guildwars2.com/wiki/Powerful_Potion_of_Slaying_Scarlet%27s_Armies "Potion of Slaying Scarlet's Armies"), Slaying Sigils; such as a [Superior Sigil of Demon Slaying](https://wiki.guildwars2.com/wiki/Superior_Sigil_of_Demon_Slaying "Superior Sigil of Demon Slaying"), and [Night Sigils](https://wiki.guildwars2.com/wiki/Superior_Sigil_of_the_Night "Superior Sigil of the Night"). An example of a slaying marker can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Fracs/Slaying/Vo2.png "Volcanic Fractal's 2nd Slaying Marker").

### Text Markers
Text markers are [Markers](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features#markers "Markers") that aide in either describing the functions of other markers that would be difficult to communicate otherwise, or provide an alternate means of having information presented to the player. An example of text markers would be Lion's Arch Aerodome's [Wing Label]() markers.