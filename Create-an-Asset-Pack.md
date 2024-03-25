# [This page is working in progress]

Asset Packs are Graphics, Musics, sound, or anything-related media files for TheXTech.

# Notes

- This page might need to be rewritten after Lua script system support (For future Stable 1.8).
- New gameplay features should being to Asset Pack instead of the core engine, but it's unknown that is it doable with Lua Script System or not, therefore it's not advised to make conjectruals. For more issues about Lua, see [Here](https://github.com/TheXTech/TheXTech/issues/472).

# Read Before Creating

- TheXTech is a SMBX64-hybrid engine, see their respective documentation for more info. It's also a project that used by researching of Moondust Project.
- For non-SMBX64 (unique) asset packs, you can mark some of the objects as "Unused".
- Due to TheXTech feature limitation, it's impossible to create a unique asset pack with complete gameplay features right now. Since Moondust Engine is in WIP stage, you are required to use other engines instead for non-SMBX64 custom objects, but they're level/episode specific.
- You can use dummy slots as well, but it's better to use them after Lua script system support in the future.
- End of Line Characters should be LF in .ini files. CRLF can be used as well.

# Structure

## Game Asset Settings

- .nomedia - Prevent to detect media files in the game asset. Without this file, on Android, the gallery will be flooded by in-game graphics.
- editor.ini - Game Editor Settings / Arrangements
- [[gameinfo.ini]] - Game Asset Settings
- Intro/Title Level ["introset" folder that contains many different levels inside (level will be selected randomly), or one intro.lvl(x) at the game root]
- Outro/Credits Level [outro.lvl(x)]
- thextech.ini - A special file that need to be forced portable. It should contain next text:
```ini
[Main]
force-portable = true
```
- music.ini - Asset-global Music List
- sounds.ini - Pre-load Asset-global Sound Effect List. This affects load time and RAM, so more Asset-global SFX should be handled via Lua script system in the future.

## graphics

### Level
- Backgrounds (a.k.a. BGP) (background2) - Total 58
- Background Objects (a.k.a. Decoration) (background) - Total 200
- Blocks (block) - Total 700
- Effects (effect) - Total 148
- NPC's (Includes Enemies, Objects and NPC's) (npc) - Total 300

### World Map
- Terrain Tiles (tile) - Total 400
- Sceneries (scene) - Total 100
- Path Tiles (path) - Total 100
- Level Tiles (level) - Total 100

### Characters
- Number 1 (mario)
- Number 2 (luigi)
- Number 3 (peach)
- Number 4 (toad)
- Number 5 (link)
- Mount (yoshi)
- Map (player)

Supports player caliboration files since 1.3.3. You cannot customize the animation or change grab position, so please think carefully with custom characters. Any character that require custom animations cannot be used.

### Graphical User Interface
- User Interface (ui)
- Touch Screen Icons (touchscreen)

## fonts
Font files (Bitmap and TTF) and it's config.

## languages
Language files. Original strings should be translated by using Weblate platform, but you can also change partial strings (Includes general strings) to fit the current asset.

## music
There're 56 musics SMBX64 Standard. More game musics can be added.

## sound
Asset-global Sound Effects, can either be pre-loaded or not.<br>There're currently 103 (Totally 104) sound effects to be pre-loaded in TheXTech engine. New sound effects maybe able to put in after Lua system support.

## worlds
Episodes that need to put in this folder.

## battle
Levels that exclusive to 2-Player Battle Game.

# Level Objects

## Backgrounds
They're total of 58 backgrounds. Backgrounds #40,#49,#50,#51,#52 and #56 scrolls different speed at the certain Y position.

- Animated Backgrounds: #18, #30, #42, #55
- Slow Animated Backgrounds: #29, #58
- Double Row Backgrounds: #1, #3, #22 (Attach with Background #2); #35, #37 (Attach with Background #36); 
- Dual-layer Backgrounds: #9 (Layer 1, slow speed), #10 (Layer 2, constant vertical scroll)
- Vertical Loop: #5, #25

Animated Backgrounds are 4 frames in SMBX64 Standard.

**Note: Max width is 2048 for low-end device.**

## Background Objects
They're total of 200 background objects.

### Animated BGO's
- BGO #26 (Has Splash Effect, 1x2, 8 frames)
- BGO #65 (Has Splash Effect, 1x3, 4 frames)
- BGO #168 (Has Splash Effect, 2x1, 8 frames)
- BGO #82 (Has Splash Effect, 4 frames, Slow)
- BGO's #158, #187-190 (4 frames, fast)
- BGO's #159 (Has Splash Effect, 8 frames, fast)
- BGO #36 (2x3, 4 frames, very fast)
- BGO #18-20 (Slowly animated, they're 4x1, 3x1 and 2x1 respectively)
- BGO #36 (2x3, rapidly animated)
- BGO #68 (3x2, rapidly animated, foreground)
- BGO #66, #134-138, #170-172 (4 frames)
- BGO #173 (2 frames)

### One-frame BGO that has Splash Effect
- BGO #166

## Blocks
They're total of 700 blocks.
### Lava / Burning
- Block #30 (4 frames)
- Block #371 (8 frames)
- Block #404 (4 frames)
- Block #405
- Block #406
- Block #420
- Block #459-487 (4 frames, 472-487 are slopes)

### Special Blocks
- Block #4 (4 frames, breakable; Transforms to NPC #10 by Timed Switch)
- Block #5 (4 frames)
- Block #60 (Breakable, spawns Effect #21; Transforms to Block #192 after hit with item inside; Transforms to NPC #88 by Timed Switch)
- Block #88 (4 frames, transforms to Block #89 after hit with item inside)
- Block #89 (4 frames; Transforms to NPC #33 by Timed Switch)
- Block #90 (spawns Effect #82 for a period after hit without items; Transforms to Block #89 after hit with item inside)
- Block #188 (Same as Block #60 but spawns Effect #51 instead)
- Block #193 (4 frames; Transforms to Block #192 after hit)
- Block #526 (Spawns Effect #107)

Unless stated, According SMBX64 Standard, all blocks with item inside will transform to Block #2 after hit.

### Bumpable Blocks
- Block #159
- Block #281
- Block #615 (2x1)

### Solid Top
- Block #8
- Block #69
- Block #121
- Block #122
- Block #123
- Block #168
- Block #289
- Block #290
- Block #372-375
- Block #379-382 (4 Frames, slow)
- Block #389, #391 and #392 (4 Frames)
- Block #446-448
- Block #506, #572 (2x2)
- Block #507, #508 (2x1)

## Effects
- Player Death: 3,5,129,130, and 134 (Bidirection)

## NPC's
- NPC's 293-300 are currently unusable.

# Map Objects

## Terrain Tiles
Most terrain tiles are 32x32 size (1x1), however there're some exceptions:

- Terrain #14 and #241: Animated
- Terrain #27: Animated, 4x4
- Terrain #8, #12, and #325: 2x2
- Terrain #9 and #13: 3x3

## Sceneries
WIP

## Path Tiles
WIP

## Level Tiles
WIP