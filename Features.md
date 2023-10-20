


<!-- ==================== TOP-LEVEL FEATURES ==================== -->
<h2>Categories</h2>

Categories are the core of the [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing)'s UI structure, allowing the user to have control over what's shown based on how the marker pack developer set-up their category structure. Most marker pack developers have a top-level category that differentiates their features from other developers - such as this pack using: "Hero's Pack" - to aid users in knowing where a specific feature comes from. Additionally, most marker pack developers develop around the Pathing Module's [Smart Categories](https://old.blishhud.com/docs/markers/overview/managingmarkers#simplified-menus) feature, which makes only the specific map's categories and features display to the end-user.

<h2>Markers</h2>

A Marker is a [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing) entity that exists within the game. Usually having a texture, markers can perform a variety of functions depending on how the marker is configured, such as displaying if an achievement is incomplete, where something is in the world, text reminders and notifications, and more. More information about the functions a marker can perform can be found [here](https://old.blishhud.com/docs/markers/).

<h2>Trails</h2>

A Trail is a [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing) entity that exists within the game. Usually in the form of a textured line, trails can display information differently to what a single or set of markers can accomplish, such as a guiding line to follow somewhere, or a visible boundary around an area. More information about the functions a trail can perform can be found [here](https://old.blishhud.com/docs/markers/).

<h2>Scripts</h2>

Scripts are [Pathing Module](https://blishhud.com/modules/?module=bh.community.pathing) Lua Scripts that allow Markers and Trails to perform functions not otherwise possible by default. They are initialized via a top-level script file, called [`pack.lua`](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/pack.lua), and this marker pack's scripts can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/markers/scripts).

<!-- ==================== MARKER PACK FEATURES ==================== -->
<h2>Marker Pack Features</h2>

Below is a list of common features that this marker pack provides.

<h3>Boundary</h3>

A Boundary is a [Trail]() around an enemy or an area that displays a border that when passed, will begin the specified encounter. This is a feature to help minimize downtime and early starts to an encounter when a player moves too close to an encounter's threat range, starting the encounter. Most boundaries are toggled on by default, are denoted by a red line on the ground, and usually have a [script]() associated with them, making them disappear when the player is in combat.

<h3>Max Melee</h3>

Max Melee is a [Trail]() around an enemy that displays how far a player can be from an enemy and still be able to hit them. This feature helps optimize player positioning while in combat, usually in the form of ensuring that the correct players perform their mechanical jobs. Guild Wars 2 provides this information by default, denoted by a horizontal red line above a skill that displays when an enemy is targetted and the player is within range; this feature provides an additional method to visualize that information. Most max melee trails are toggled on by default and are denoted by a red circle on the ground.

<h3>Directions</h3>

Directional markers are [Markers]() around an encounter's arena to help aide players in orienting themselves for relevant mechanics, attacks, and locations. They are displayed as the main letter(s) for a direction, such as 'N' for North, 'E' for East, and 'SW' for South-West. Directional markers are usually rotated to face into the arena, and only show from their relevant side (so they can only be seen within 180 degrees; or are culled).

<h3>Numerical Markers</h3>

Numerical markers are [Markers]() at relevant locations within an encounter's arena to help aide players in knowing where specific locations are while in combat, and their order-of-operations. They're displayed as numbers, so '1' for One, '2' for Two, and '4' for Four. An example of numerical markers would be Slothasor's [Mushroom Numbers](), displaying where each of it's 4 mushrooms are via '1/2/3/4'.

<h3>Text Markers</h3>

Text markers are [Markers]() that aide in either describing the functions of other markers that would be difficult to communicate otherwise, or provide an alternate means of having information presented to the player. An example of text markers would be Lion's Arch Aerodome's [Wing Label]() markers.

<h3>Slaying Markers</h3>

Slaying markers are informational [Markers]() around an encounter's arena to remind players what the best power enhancements and sigils are for an encounter. These markers include specifying Slaying Potions; such as a [Potion of Slaying Scarlet Armies](), Slaying Sigils; such as a [Superior Sigil of Demon Slaying](), and [Night Sigils](). An example of a slaying marker can be found [here](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/Fracs/Slaying/Vo2.png).

<h3>Dot Markers</h3>

Dot markers are [Markers]() within an encounter's arena to either help squad commanders place commander markers at precise locations, or to aide in player positioning for relevant skips and mechanics. Some dot markers may have a [border](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/Assets/General/dot-border.png) around them to aid in visual clarity. Usually not described in categories as dot markers, they are prevalent throughout [Raid]() and [Strike]() encounters.

<h3>Skip Markers</h3>

Skip markers are [Markers]() within specific sections of an instance to aide players in knowing where and how-to perform various skips to optimize the completion of a section of an instance. Mostly in [Fractals]() and display profession-specific information based on the player's current profession, they serve to remind players and provide a basic method of guidance in the completion of various skips. An example of skip markers would be Uncategorized's [Harpy Skip]() markers.