# [This page is working in progress]
[[Moondust Wiki Mirror|https://wohlsoft.ru/pgewiki/TheXTech_Game_Asset_Pack_Guide]]

This tutorial guides you how to create a TheXTech Game Asset Pack from scratch.

Asset Packs are Graphics, Musics, Sound Effects, or anything-related object files (includes scripts in the future) for TheXTech.

# Notes

- This page might need to be rewritten after Lua script system support.
- This guide will be made for vanilla TheXTech, so there will be **compatible features** only. Since vanilla TheXTech will be a **low-level creation engine**, If you want advanced gameplay features (even with Lua Script System), you might need create a unique fork for that purpose. You will also have to research the codebase and learn C/C++ step-by-step for that purpose. (See "Advanced Way" section at below) For more issues about Lua, see [Here](https://github.com/TheXTech/TheXTech/issues/472). For the development milestone, see [here](https://github.com/TheXTech/TheXTech/milestones).
- TheXTech engine is currently intended for **playing past works** (e.g. Episodes and Levels that created with legacy SMBX 1.3). Despite this, you can still create sandbox game asset packs, but they can only be simple cosmetic changes of SMBX64 Legacy objects (e.g. Graphics, Music, SFX, etc.) at the present. You may want to try SMBX2 or SMBX-38A instead.
- GLSL is in progress, so it's not advised to use it.

# Read Before Creating

- TheXTech is a SMBX64-hybrid engine, see their [respective documentation](https://wohlsoft.ru/pgewiki/SMBX64) for more info. It's also a project that used by researching of Moondust Project.
- For non-SMBX64 (unique) asset packs, you can mark some of the objects as "Unused".
- Due to the feature limitation of current version of TheXTech, it's impossible to create a unique full-featured game asset pack. Since Moondust Engine is in WIP stage, you are required to use other engines instead for non-SMBX64 custom objects, but they're level/episode specific.
- You can use dummy slots as well, but it's better to use them after Lua script system support in the future.
- End of Line Characters should be LF in .ini files. CRLF can be used as well.
- It's NOT advised to enable LunaScript engine for sandbox game asset packs.
- PNG Files required. NOT masked GIF's.

# Structure

## Game Asset Settings

- .nomedia - Prevent to detect media files in the game asset in the Android System. Without it, the gallery will be flooded by in-game graphics, and the ringtone will be flooded by in-game music and sounds, etc.
- [[editor.ini|https://wohlsoft.ru/pgewiki/Editor.ini]] - Game Editor Settings / Arrangements
- [[gameinfo.ini]] - Game Asset Settings
- Intro/Title Level ["introset" folder that contains many different levels inside (level will be selected randomly), or one intro.lvl(x) at the game root]
- Outro/Credits Level [outro.lvl(x)]
- thextech.ini - A special file that need to be forced portable. It should contain next text:
```ini
[Main]
force-portable = true
```
- [music.ini](https://wohlsoft.ru/pgewiki/Music.ini_(Config_pack)) - Asset-global Music List. Can be added without limits.
- [sounds.ini](https://wohlsoft.ru/pgewiki/Sounds.ini_(Config_pack)) - Asset-global Sound Effect List. Unlike **music.ini**, this one affects load time and RAM; So adding more Asset-global sounds into this file is not advised, and that's why they should be handled via **Lua script system** in the future.

## graphics

### Level
- [[Backgrounds (a.k.a. BGP) (background2)|https://wohlsoft.ru/pgewiki/SMBX64_Backgrounds_list]] - Total 58
- [[Background Objects|https://wohlsoft.ru/pgewiki/SMBX64_Background_objects_list]] (a.k.a. Decoration) (background) - Total 200
- [[Blocks (block)|https://wohlsoft.ru/pgewiki/SMBX64_Blocks_list]] - Total 700
- Effects (effect) - Total 148
- [[NPC's (Includes Enemies, Objects and NPC's) (npc)|https://wohlsoft.ru/pgewiki/SMBX64_Non-Playable_Characters_list]] - Total 300

### World Map
- [[Terrain Tiles (tile)|https://wohlsoft.ru/pgewiki/Terrain_tiles_list_(SMBX64)]] - Total 400
- [[Sceneries (scene)|https://wohlsoft.ru/pgewiki/Sceneries_list_(SMBX64)]] - Total 100
- [[Path Tiles (path)|https://wohlsoft.ru/pgewiki/Paths_list_(SMBX64)]] - Total 100
- [[Level Tiles (level)|https://wohlsoft.ru/pgewiki/Level_entrances_list_(SMBX64)]] - Total 100

### Characters
[SMBX64 Playable Character List](https://wohlsoft.ru/pgewiki/SMBX64_Playable_characters)

- Number 1 (mario) - Effect #3 for death
- Number 2 (luigi) - Effect #5 for death
- Number 3 (peach) - Effect #129 for death
- Number 4 (toad) - Effect #130 for death
- Number 5 (link) - Effect #134 for death (Bidirectional)
- Horse Vehicle (yoshi) - 8 colours
- Map (player)

Supports player caliboration files since 1.3.3. You cannot customize the animation or change grab position (Top/Side), so please think carefully with custom characters. Any character that require custom animations cannot be used.

For more details, see [[here|Customise-a-playable-character]].

### Graphical User Interface
- [User Interface (ui)](https://wohlsoft.ru/pgewiki/Hardcoded_Image_List_of_SMBX_Engine)
- [On-screen Controls (touchscreen)](https://wohlsoft.ru/pgewiki/Touchscreen_Image_List)

See the [simple description](TheXTech-Objects-Description) of each object of TheXTech for more info.

## fonts
Font files (Bitmap and TTF) and it's config.
### Font Type
- 1: Status Bar (Number only)
- 2: World Map
- 3: Main Menu
- 4: Message and Pause Menu
- 5: UI

[Configuration](https://wohlsoft.ru/pgewiki/.font.ini_(Config_pack))

## languages
Language files, named as "assets_langcode.json" for asset-specific, and "thextech_langcode.json" for general strings. Original strings should be translated by using Weblate platform, but you can also change partial strings (Includes general strings) to fit the current asset.

## music
Music Files. There're 16 world map musics, 3 special musics, and 56 level musics in SMBX64 Standard.

**When set to legacy boss, music will change:**
- Changes to Music #6 for NPC #15;
- Changes to Music #15 for NPC #39;
- Changes to Music #21 for NPC #86.

**Default custom music slots:**
- World Map for TheXTech engine: 17
- Level: 24 (as in SMBX64 Standard)

More game musics can be added into the asset, without limits.

**NOTE:** Multiple Custom Musics in same section can be used by placing **music.ini** in your level folder.

[Configuration](https://wohlsoft.ru/pgewiki/Music.ini_(Config_pack))

## sound
Asset-global Sound Effects, can be either pre-loaded or not.<br>There're 104 (102 on Main SMBX Asset) sound effects to be pre-loaded in TheXTech engine. New sound effects maybe able to put in after **Lua script system support**.

[Configuration](https://wohlsoft.ru/pgewiki/Sounds.ini_(Config_pack))

## worlds
Worlds, commonly called "Episodes", which need to put in this folder. Can be 1-4 players.

**Note:** It's advised to create a demo episode to show how does the game asset pack works.

[[Explanation|Create-levels-and-episodes-for-TheXTech]]

## battle
Battle Levels should be put in this folder. These levels are exclusive to 2-4 Player Battle Game.

If disabling battle game, this folder is nonsense.

# Advanced Way
**Note: This section is a draft before Lua Script System Support.**

Since the Lua Script System isn't to be a "Total control" form unlike X2, and Moondust is in Alpha Stage, The only way is fork from original repository if you want unique gameplay features.

**Note: You will have to learn C/C++ Program Language step-by-step, in order to do this!**

## Fork

Create a fork from this repo.

## Research

Find the source code in the "src" folder, and add/change codes with your want. Maybe you want to create a guard of "compat" flag for retain SMBX64 Classic Playstyle!

## Building

If building error, please check the variable is declared by header files (or all related files).

## Testing

You're probably want to test for stability and online functionality.