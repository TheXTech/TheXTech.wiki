**compat.ini** is the per-episode and per-level INI file that allows you to disable or enable certain bug-fixes in a purpose to utilize the buggy logic of the old game. Supported since X-Tech version 1.3.4. You can put one file at the episode root directory to apply the setup for entire episode, or put this file at the specific level file to tune the compatibility between levels individually. Parameters defined at the level-wide file has the highest priority over episode-wide: the same parameter at level-wide file will replace the value defined at the episode-wide file.

# `[compatibility]` section
Each file should contain the `[compatibility]` section. There are next parameters supported:

## fix-platform-acceleration
Boolean, Default `true`. This option enables the fix the glitch that makes free-falling platforms and grinders distort their speed while player transforms between different states.

## fix-pokey-collapse
Boolean, Default `true`. This option enables the fix of the case when Pokey collapses while passing slopes.

## fix-player-filter-bounce
Boolean, Default `true`. This option enables the fix of the case when player gets pushed down through the floor after they stomped an NPC while contacted any player filter blocks.

## fix-player-downward-clip
Boolean, Default `true`. This option enables the fix of the case when playable character gets "burried" into the floor while standing on the moving layer blocks that goes through another group of blocks.

## fix-npc-downward-clip
Boolean, Default `true`. This option enables the fix of the case when NPC gets "burried" into the floor while standing on the moving layer blocks that goes through another group of blocks.

## fix-npc55-kick-ice-blocks
Boolean, Default `false`. This option allows to NPC-55 (Legacy variant of the Blue Beech Koopa) to kick ice blocks.

## fix-climb-invisible-fences
Boolean, Default `true`. This option prevents the unexpected ability to climb any fence BGO while they on a hidden layer.

## fix-climb-bgo-speed-adding
Boolean, Default `true`. This option enables the fix of the glitch caused an unexpected speed-adding at idling climbable BGOs after player had to stand any other moving layer.

## enable-climb-bgo-layer-move
Boolean, Default `true`. This option allows player to move together with a climbable BGO at the moving layer as vine NPC does.


# Example of the file:
```ini
[compatibility]
fix-platform-acceleration = true
fix-pokey-collapse = true
fix-player-filter-bounce = true 
fix-player-downward-clip = true
fix-npc-downward-clip = true
fix-npc55-kick-ice-blocks = false
fix-climb-invisible-fences = true
fix-climb-bgo-speed-adding = true
enable-climb-bgo-layer-move = true
```
