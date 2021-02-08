**compat.ini** is the per-episode and per-level INI file that allows you to disable or enable certain bug-fixes in a purpose to utilize the buggy logic of the old game. Supported since X-Tech version 1.3.4. You can put one file at the episode root directory to apply the setup for the entire episode, or put this file at the specific level file to tune the compatibility between levels individually. Parameters defined at the level-wide file have the highest priority over episode-wide: the same parameter at the level-wide file will replace the value defined at the episode-wide file.

# `[compatibility]` section
Each file should contain the `[compatibility]` section. There are the next parameters supported:

## enable-last-warp-hub-resume
Boolean, default `true`. Allows the player to resume the last entered level warp when loading the saved game of the HUB-based episode. If you disable this feature, the player will start the main hub level from its entrance.

<details>
  <summary>Demo result when `true`</summary>
![tt](https://wohlsoft.ru/TheXTech/images/compat/enable-last-warp-hub-resume-true.gif)
</details>
<details>
  <summary>Demo result when `false`</summary>
![tt](https://wohlsoft.ru/TheXTech/images/compat/enable-last-warp-hub-resume-false.gif)
</details>

## fix-platform-acceleration
Boolean, default `true`. This option enables the fix of the glitch that makes free-falling platforms and grinders distort their speed while the player transforms between different states.

## fix-pokey-collapse
Boolean, default `true`. This option enables the fix of the case when Pokey collapses while passing slopes.

## fix-player-filter-bounce
Boolean, default `true`. This option enables the fix of the case when a player gets clip or die when bouncing off an NPC while overlapping a player filter block.

## fix-player-downward-clip
Boolean, default `true`. This option enables the fix of the case when the playable character gets "buried" into the floor while standing on the moving layer blocks that go through another group of blocks.

## fix-npc-downward-clip
Boolean, default `true`. This option enables the fix of the case when NPC gets "buried" into the floor while standing on the moving layer blocks that go through another group of blocks.

## fix-npc55-kick-ice-blocks
Boolean, Default `false`. This option allows NPC-55 (Legacy variant of the Blue Beech Koopa) to kick ice blocks.

## fix-climb-invisible-fences
Boolean, default `true`. This option prevents the unexpected ability to climb any fence BGO while they on a hidden layer.

## fix-climb-bgo-speed-adding
Boolean, default `true`. This option enables the fix of the glitch caused an unexpected speed-adding at idling climbable BGOs after the player had to stand any other moving layer.

## enable-climb-bgo-layer-move
Boolean, default `true`. This option allows players to move together with a climbable BGO at the moving layer as vine NPC does.

## fix-player-clip-wall-at-npc
Boolean, default `true`. This option allows players to jump at standing on NPC and being pushed into the wall and get not be clipped into it. Resolves the old conveyor bug (also affecting by other NPCs too) that causes players to clip into the wall.

## fix-skull-raft
Boolean, default `true`. This option makes a skull raft being not squished during the work, and also, makes it to don't work like a conveyor.

## fix-peach-escape-shell-surf
Boolean, default `true`. This option allows Peach to escape the running shell-surf by the alt-jump key. Without this fix, Peach can only escape the shell-surf with a tanooki suit power-up by turning into the statue.

# Example of the file:
```ini
[compatibility]
enable-last-warp-hub-resume = true
fix-platform-acceleration = true
fix-pokey-collapse = true
fix-player-filter-bounce = true 
fix-player-downward-clip = true
fix-npc-downward-clip = true
fix-npc55-kick-ice-blocks = false
fix-climb-invisible-fences = true
fix-climb-bgo-speed-adding = true
enable-climb-bgo-layer-move = true
fix-player-clip-wall-at-npc = true
fix-skull-raft = true
fix-peach-escape-shell-surf = true
```
