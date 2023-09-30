> ### Contents    
> 1. [Description](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#description)    
> 1. [Installation](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#installation)    
>   a. [Manual](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#manual)    
>   b. [Automatic](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#automatic)    
> 1. [Set Up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up)    
> 1. [Definitions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#definitions)    
> 1. [Features](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#features)

<!-- ==================== DESCRIPTION ==================================================================== -->
<h2>Description</h2>

This marker pack is a combination of Markers, Trails, and Scripts, aiding individuals learning some of the intricacies of instanced encounters and their profession(s), while providing some QoL for experienced players. This pack is designed solely for [Blish HUD](https://github.com/blish-hud "https://github.com/blish-hud"), and while may work on [Gw2Taco](https://www.gw2taco.com/ "https://www.gw2taco.com/"), you will not be able to take advantage of a significant feature set of the pack. Please make sure that Blish HUD's [Smart Categories](https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus "https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus") feature is enabled, else you will have a long column of categories that is entirely unhelpful.

<!-- ==================== INSTALLATION ==================================================================== -->
<h2>Installation</h2>

If you are a visual learner, or aren't technically inclined, you may be interested in the [Setting up Blish HUD](https://www.youtube.com/watch?v=iLYYumF2SCY "https://www.youtube.com/watch?v=iLYYumF2SCY&ab_channel=BlishHUD") video guide.

<h3>Manual</h3>

1. Download the latest [release](https://github.com/QuitarHero/Heros-Marker-Pack/releases "https://github.com/QuitarHero/Heros-Marker-Pack/releases").    
2. Place the `.zip` in `/Documents/Guild Wars 2/addons/blishhud/markers`.    
By default, there is no need to extract the `.zip`; it works as intended in it's `.zip` format. If you'd like to edit or change any part of a Marker or Trail, you can extract the `.zip` in the `/markers` directory.    
3. Press the "Reload Markers" option in the Pathing icon in-game, or restart Blish HUD.

<h3>Automatic</h3>

1. With the Pathing Module enabled, right click on the Pathing Module icon (castle) at the top left of your screen.    
2. Click on, "Download Marker Packs".    
3. Scroll until you find my pack, then download it.    
Done. If you have the, "Keep Updated" checkbox enabled, this pack will automatically update when releases happen.

<!-- ==================== SET-UP ==================================================================== -->

<h2>Set Up</h2>

This pack is different than most in that it centralizes around combat environments. As such, I do my utmost to design all features to behave accordingly with the default Pathing Module settings. Editing any settings may result in unexpected fading behavior, markers that shouldn't be present on the minimap and world map, markers that don't align properly, etc.    
There are three exceptions to this, which are as follows:    
1. <b>Enable Lua Scripts</b>    
Lua Scripts are small, repeatable actions that allow for features that are otherwise impossible to achieve. This feature is *disabled* by default in the Pathing Module, and can be enabled by opening up the Pathing Module's settings, going to the third tab (looks like a notepad), and "Enable Lua Scripts". You can ignore the Script Console.    
2. <b>Disable "Fade Trails Around Character"</b>    
This mostly applies to Boundaries. This setting gets in the way of the trail clarity for how close you can get without starting the encounter. While optional, it is highly recommended.    
3. <b>Disable "Fade Markers and Trails While in Combat"</b>    
Many markers and trails are designed to be present in combat, and this setting prevents those markers from appearing. Lua Scripts in this pack fades out what should and shouldn't be seen in combat.    
4. <b>Reset Marker Scale</b>    
If you use other marker packs and have edited the, "Marker Scale" option in the Pathing Module Settings, setting it back to default is highly recommended. Here's how you can reliably do so:    
**1.)** Go to `/Documents/Guild Wars 2/addons/blishhud` and open the `settings.json` file in any text editor.    
**2.)** Do `Ctrl` + `F` and search for, "PackMarkerScale".    
**3.)** There should be a float "Value" here. The default value is `1.0`. Set it back to it's defaults so it looks something like what's below:    
**4.)** Save, and Restart Blish HUD.    
```json
{
  "T": "System.Single, mscorlib",
  "Key": "PackMarkerScale",
  "Value": 1.0
},
```


<!-- ==================== DEFINITIONS ==================================================================== -->
<h2>Definitions</h2>

Various types of Markers and Trails serve different purposes and will be referenced as such in the feature links below:

- <b>Markers</b> are icons that exist within the game-space, providing precise, locational, or otherwise general information.    
- <b>Trails</b> are textured lines existing within the game-space, providing a different kind of precise or locational information.    
- <b>Scripts</b> are Markers and/or trails that use Lua Scripts (code that is run via conditions) based on the map you're in. Scripts provide enhanced features that aren't otherwise possible with the current `.xml` format. The main script file can be found here: [`pack.lua`](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/pack.lua "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/Blish%20HUD/pack.lua"), with all other scripts found in the [`/scripts`](https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/Blish%20HUD/scripts "https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/Blish%20HUD/scripts") directory.
---    
- <b>Bouncing Markers</b> are icons that bounce when you're close to them.    
- <b>Boundaries</b> are trails around an arena displaying the edge of the initial threat range (to avoid beginning the encounter early).    
- <b>Directional Markers</b> are icons around the edges of the encounter denoting where relevant directions (N/S/E/W, etc.) are.    
- <b>Notification Markers</b> is an informational prompt that shows up on the screen when you enter it's effective radius.    
- <b>Profession Markers</b> are icons that only show for a specific profession or elite specialization.    
- <b>Slaying Markers</b> are informative icons in Fractals detailing the best Slaying Sigil(s) and Enhancements to use for the relevant encounter.    
- <b>Toggled off by default</b> are Markers and/or Trails that are not shown to you initially. This applies to those that serve niche purposes, and are otherwise intrusive and irrelevant.    

<!-- ==================== FEATURES ==================================================================== -->
<h2>Features</h2>

This pack covers instanced content, such as Fractals of the Mists, Raids, Strike Missions, and Dungeons (Ascalonian Catacombs). Links to their feature pages are below:

- [Fractals of the Mists](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Fractals)    
- [Raids](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids)    
- [Raid Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking)    
- [Strike Missions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Strikes)    
- [EoD Strike Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking)    
- [Dungeons](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Dungeons)