> ### Contents    
> 1. [Summary](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#summary)    
> 1. [Features](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#features)    
> 1. [Installation](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#installation)    
>   a. [Automatic](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#automatic)    
>   b. [Manual - Release](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#manual---release)    
>   c. [Manual - Github Actions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#manual---github-actions)    
> 1. [Set Up](https://github.com/QuitarHero/Heros-Marker-Pack/wiki#set-up)    

<!-- ==================== SUMMARY ==================== -->
## Summary

This marker pack is a combination of Markers, Trails, and Scripts to aide players in Endgame PvE content by providing markers for commanders, additional ways to view information Guild Wars 2 provides (such as when you're in melee range), encounter tracking, QoL aides to minimize downtime, and much more.    

This pack is designed solely for [Blish HUD](https://blishhud.com/ "https://blishhud.com/"), and while may work with [Gw2Taco](https://www.gw2taco.com/ "https://www.gw2taco.com/"), you will not be able to take advantage of a significant feature set of the pack. Please make sure that Blish HUD's [Smart Categories](https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus "https://blishhud.com/docs/markers/overview/managingmarkers#simplified-menus") feature enabled for the best experience.

<!-- ==================== FEATURES ==================== -->
## Features
This marker pack covers instanced content, such as Fractals of the Mists, Raids, Strike Missions, and Dungeons (Ascalonian Catacombs), providing various types of [features](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Features "Features"). Links to content pages are below:  

- [Fractals of the Mists](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Fractals)    
- [Raids](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raids)    
- [Raid Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Raid-Tracking)    
- [Strike Missions](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Strikes)    
- [IBS Strike Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/IBS-Strike-Tracking)    
- [EoD Strike Tracking](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/EoD-Strike-Tracking)    
- [Harvest Temple Simulation](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Harvest-Temple-Simulation)    
- [Dungeons](https://github.com/QuitarHero/Heros-Marker-Pack/wiki/Dungeons)

<!-- ==================== INSTALLATION ==================== -->
## Installation

If you are a visual learner, or aren't technically inclined, you may be interested in the [Setting up Blish HUD](https://www.youtube.com/watch?v=iLYYumF2SCY "https://www.youtube.com/watch?v=iLYYumF2SCY&ab_channel=BlishHUD") video guide.

### Automatic

1. Launch Blish HUD while in-game.    
2. Enable the Pathing Module.    
3. Click the Pathing Module icon (castle) at the top left of your screen.    
4. Click on: "Download Marker Packs."    
5. Scroll through the list until you find: "Hero's Marker Pack."    
6. Download.    

Whenever I put out another release, Blish HUD will automatically update my pack for you.    

### Manual - Release

1. Exit Blish HUD.    
2. Download the latest [release](https://github.com/QuitarHero/Heros-Marker-Pack/releases "https://github.com/QuitarHero/Heros-Marker-Pack/releases/latest").    
3. Place / Overwrite the `.zip` at: `/Documents/Guild Wars 2/addons/blishhud/markers`. *By default, there is no need to extract the `.zip`. It works as intended in it's `.zip` format.*    
4. Relaunch / Restart Blish HUD.    

### Manual - Github Actions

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
## Set Up

This pack is different to most others in that it centralizes around combat environments. Since Markers and Trails are intrusive by nature - and to avoid adding too much to the game's visual clutter - I do my utmost to design all features to behave according to the default Pathing Module settings. Editing any setting may result in unexpected fading behavior, markers that shouldn't be present on the minimap / world map, markers that don't align properly, etc.    
The following are some settings to consider:    

1. **Enable Lua Scripts**    
Lua Scripts are small, repeatable actions that allow for features that are otherwise impossible to achieve, such as some markers dynamically changing colors, following your character's position in-game, changing marker textures in real-time, picking up markers, etc. While optional, it is highly recommended you enable Lua Scripts. To check if you have them enabled, do the following:    
    **1.)** Open up the Pathing Module's settings.    
    **2.)** Go to the third tab (looks like a notepad).    
    **3.)** At the top there is a checkbox for, "Enable Lua Scripts."    
    
2. **Disable 'Fade Trails Around Character'**    
Many encounters have trails that are designed to be visible while your character is on top of them.    

3. **Disable 'Fade Markers and Trails while in Combat'**    
Many markers and trails are designed to be present in combat and out-of-combat. With Lua Scripts enabled, the pack removes markers and trails that should not be present while in combat.    

4. **Reset Marker Scale**    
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