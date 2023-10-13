> ### Contents    
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#summary)    
> 1. [Features](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#features)    
> 1. [Installation](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#installation)    
>   a. [Automatic](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#automatic)    
>   b. [Manual - Release](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#manual---release)    
>   c. [Manual - Github Actions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#manual---github-actions)    
> 1. [Set Up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#set-up)    
> 1. [Definitions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Home#definitions)    


<!-- ==================== SUMMARY ==================== -->
<h2>Summary</h2>

This marker pack is a combination of Markers, Trails, and Scripts to aide players in Endgame PvE content by providing markers for commanders, additional ways to view information Guild Wars 2 provides (such as when you're in melee range), encounter tracking, QoL aides to minimize downtime, and much more.    

This pack is designed solely for [Blish HUD](https://blishhud.com/ "https://blishhud.com/"), and while may work with [Gw2Taco](https://www.gw2taco.com/ "https://www.gw2taco.com/"), you will not be able to take advantage of a significant feature set of the pack. Please make sure that Blish HUD's [Smart Categories](https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus "https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus") feature enabled for the best experience.

<!-- ==================== FEATURES ==================== -->
<h2>Features</h2>
This marker pack covers instanced content, such as Fractals of the Mists, Raids, Strike Missions, and Dungeons (Ascalonian Catacombs). Links to their feature pages are below:    

- [Fractals of the Mists](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Fractals)    
- [Raids](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids)    
- [Raid Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking)    
- [Strike Missions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Strikes)    
- [EoD Strike Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking)    
- [Dungeons](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Dungeons)

<!-- ==================== INSTALLATION ==================== -->
<h2>Installation</h2>

If you are a visual learner, or aren't technically inclined, you may be interested in the [Setting up Blish HUD](https://www.youtube.com/watch?v=iLYYumF2SCY "https://www.youtube.com/watch?v=iLYYumF2SCY&ab_channel=BlishHUD") video guide.

<h3>Automatic</h3>

1. Launch Blish HUD while in-game.    
2. Enable the Pathing Module.    
3. Click the Pathing Module icon (castle) at the top left of your screen.    
4. Click on: "Download Marker Packs."    
5. Scroll through the list until you find: "Hero's Marker Pack."    
6. Download.    

Whenever I put out another release, Blish HUD will automatically update my pack for you.    

<h3>Manual - Release</h3>

1. Exit Blish HUD.    
2. Download the latest [release](https://github.com/QuitarHero/Heros-Marker-Pack/releases "https://github.com/QuitarHero/Heros-Marker-Pack/releases").    
3. Place / Overwrite the `.zip` at: `/Documents/Guild Wars 2/addons/blishhud/markers`. *By default, there is no need to extract the `.zip`. It works as intended in it's `.zip` format.*    
4. Relaunch / Restart Blish HUD.    

<h3>Manual - Github Actions</h3>

This is for if you want the latest update to the marker pack inbetween releases.    

1. Exit Blish HUD.    
2. Log into your Github account.    
3. Go to [Actions](https://github.com/QuitarHero/Heros-Marker-Pack/actions "https://github.com/QuitarHero/Heros-Marker-Pack/actions") here or in the main repository.    
4. Click on the top-most workflow.    
5. Click to download the latest, "Heros-Marker-Pack-Artifact."    
6. Extract the contents of the artifact. Inside it is: "Hero.Blish.Pack.zip`.    
7. Place / Overwrite the `.zip` at: `/Documents/Guild Wars 2/addons/blishhud/markers`.    
8. Relaunch / Restart Blish HUD.    

<!-- ==================== SET UP ==================== -->
<h2>Set Up</h2>

This pack is different to most others in that it centralizes around combat environments. Since Markers and Trails are intrusive by nature - and to avoid adding too much to the game's visual clutter - I do my utmost to design all features to behave according to the default Pathing Module settings. Editing any setting may result in unexpected fading behavior, markers that shouldn't be present on the minimap / world map, markers that don't align properly, etc.    
The following are some settings to consider:    

1. <b>Enable Lua Scripts</b>    
Lua Scripts are small, repeatable actions that allow for features that are otherwise impossible to achieve, such as some markers dynamically changing colors, following your character's position in-game, changing marker textures in real-time, picking up markers, etc. While optional, it is highly recommended you enable Lua Scripts. To check if you have them enabled, do the following:    
    **1.)** Open up the Pathing Module's settings.    
    **2.)** Go to the third tab (looks like a notepad).    
    **3.)** At the top there is a checkbox for, "Enable Lua Scripts."    
    
2. <b>Disable 'Fade Trails Around Character'</b>    
Many encounters have trails that are designed to be visible while your character is on top of them.    

3. <b>Disable 'Fade Markers and Trails while in Combat'</b>    
Many markers and trails are designed to be present in combat and out-of-combat. With Lua Scripts enabled, the pack removes markers and trails that should not be present while in combat.    

4. <b>Reset Marker Scale</b>    
If you use other marker packs and have edited the, 'Marker Scale' option in the Pathing Module settings, resetting this value back to it's default is highly recommended. Here's how you can do so:    
    **1.)** Go to, `/Documents/Guild Wars 2/addons/blishhud` and open the `settings.json` file in any text editor.    
    **2.)** Do `Ctrl` + `F` and search for: 'PackMarkerScale'.    
    **3.)** Once found, there should be a float 'Value'. The default value is: `1.0`. Change the number to this value. Below is what it should look like:    
    ```json
    {
      "T": "System.Single, mscorlib",
      "Key": "PackMarkerScale",
      "Value": 1.0
    },
    ```

<!-- ==================== DEFINITIONS ==================== -->
<h2>Definitions</h2>

Various Markers and Trails serve different purposes and will be referenced as such in the below feature links:

- <b>Markers</b> are icons that exist within the game-space, providing precise, locational, or otherwise general information.    
- <b>Trails</b> are textured lines existing within the game-space, providing precise or locational information that suit a line better than an icon.    
- <b>Scripts</b> are Markers and/or Trails that use Lua Scripts (code that is run based on it's run conditions). Scripts provide enhanced features that aren't otherwise possible without. The main script file can be found here: [`pack.lua`](https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/pack.lua "https://github.com/QuitarHero/Heros-Marker-Pack/blob/master/markers/pack.lua"), with all other scripts found in the [`/scripts`](https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/markers/scripts "https://github.com/QuitarHero/Heros-Marker-Pack/tree/master/markers/scripts") directory.    
---    
- <b>Bouncing Markers</b> are Markers that start bouncing when you enter their area of effect.    
- <b>Boundaries</b> are Trails around an arena that displays the threat range (to help avoid beginning an encounter prematurely).    
- <b>Directional Markers</b> are Markers - generally around the edges of an arena - denoting where relevant directions (N/S/E/W, etc.) are.    
- <b>Notification Markers</b> are informational prompts that show up on your screen when you enter it's area of effect.    
- <b>Profession Markers</b> are Markers that only show for specific professions / elite specializations.    
- <b>Slaying Markers</b> are Markers in relevant areas and encounters detailing the best Sigils and Enhancements to use.    
- <b>Toggled Off by Default</b> are Features that are not shown to you by default. This applies to features that serve niche or specific purposes, and are otherwise intrusive and irrelevant.    