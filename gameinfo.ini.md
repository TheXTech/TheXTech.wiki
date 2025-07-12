This is a special file used to declare the game settings per assets package: Define the game title, character names, specify behavior for intro and outro scenes, add more credits lines, and some other properties. This file should be placed at the assets root directory (alongside intro.lvl(x) and outro.lvl(x)).

# `[game]`
General game properties.
- **title** - (string) The game title is shown at the window title and at the credits.
- **disable-two-player** - (`false/true`) Block the ability to use multiplayer mode. Please use this for packed games developed for single-player only.
- **disable-battle-mode** - (`false/true`) Block the ability to use battle mode. Also disables battle levels creation in the latest dev build. Use this for packed games that don't ship any battle levels.
- **id** - (string) Game Asset Pack ID (1.3.7+). **This field is required for installations with multiple asset packs.**
- **version** - (string) Version under same ID of Game Asset Pack (1.3.7+)
- **feature-level-supported** - Target TheXTech version (1.3.7.x+)

# `[fails-counter]`
__(since TheXTech 1.3.6)__
The counter of playable character deaths and display the counter at the left-top of the screen. There are title ("FAILS" by default), the number of deaths on a current level, and number of deaths at the episode on a current game save.
- **enabled** - (`false/true`) Enable the deaths to counter globally for all episodes (including these are don't enable it). Default **true** in 1.3.6.x except for 1.3.6, and **false** for other versions.
- **title** - (string) Set the title shown at the death counter ("FAILS" shown by default; Varies by language JSON file since 1.3.6.1). This will be overridden by `assets_xx.json` for each translated language.

# `[luna-script]`
__(since TheXTech 1.3.6)__
The built-in implementation of LunaDLL Autocode scripting system which works on TheXTech at all supported platforms.
- **enable-engine** - (`true/false`) Enable the LunaScript engine globally for all episodes. When you disable it, episodes will be unable to use the LunaScript engine. Enabled by default. **It's NOT advised to use it for creation, NOR enable it for sandbox game asset packs! So, for sandbox game asset, you should set this to "false".**

# `[characters]`
List of character names.
- **nameX** - (string) The character names, with "X" being replaced by the corresponding number. So, to rename Mario, specify `name1 = Demo`, to rename Peach, specify `name3 = Kood`, etc.

Example:
```ini
[characters]
name1 = "Demo"
name2 = "Iris"
name3 = "Kood"
name4 = "Raocow"
name5 = "Sheath"
```

The file `assets_xx.json` of the name overwrites the above parameters due to multilingual system.

# `[android]`
Android launcher specific settings. Also used for the in-game asset pack selection screen since TheXTech v1.3.7.
- **logo** - (string) The relative path to the logo image is shown at the launcher. (Example: `graphics/ui/MenuGFX2.png`)
- **background** - (string) The relative path to the background image shown at the launcher. (Example: `graphics/background2/background2-2.png`)
- **background-frames** - (integer) The number of animation frames on the background picture. Frames are going sequentially by vertical direction from up to down. The count of frames will split the full image into 4 pieces vertically. Every piece will be shown after the delay. Default 1 (i.e. no animation specified).
- **background-delay** - (integer) The millisecond delay between background animation frames. Default 125.

# `[credits]`
Tune the credits list.
- **font** - (integer) The built-in font type number used to print the text. Default 5 since 1.3.6.4, and 4 before 1.3.6.3.
- **homepage** - (string) The last line is shown at the credits. Usually the home page is shown. Can be replaced with a phrase such as "Thanks for playing our game!", etc.
- **game-credits-file** - (string) A text file that contains additional lines of credits. Added since 1.3.7.

Example:
```ini
[credits]
font = 5
homepage = "Thank you for playing this game!"
game-credits-file = "game-credits.txt"
```

# `[cheats-global-aliases]`
__(since TheXTech 1.3.6)__
Adds additional aliases to existing cheats globally (for both levels and worlds). Every key in this section should contain the original name of the cheat code and the value as the alias name. Both original and alias cheat codes will work.

Example:
```ini
[cheats-global-aliases]
donthurtme = iddqd
```

# `[cheats-global-renames]`
__(since TheXTech 1.3.6)__
Renames existing cheat codes globally (for both levels and worlds). Every key in this section should contain the original name of the cheat code and the value as a new name of the cheat. The original name of the cheat code will not work.

Example:
```ini
[cheats-global-renames]
needahammersuit = idkfa
```

# `[cheats-world-aliases]`
__(since TheXTech 1.3.6)__
Adds additional aliases to existing cheats at the world map only. Every key in this section should contain the original name of the cheat code and the value of the alias name. Both original and alias cheat codes will work.

Example:
```ini
[cheats-world-aliases]
illparkwhereiwant = iridetractor
```

See [list of available cheats](Cheat-codes) that can have aliases.

# `[cheats-world-renames]`
__(since TheXTech 1.3.6)__
Renames existing cheat codes on the world map only. Every key in this section should contain the original name of the cheat code and the value as a new name of the cheat. The original name of the cheat code will not work.

Example:
```ini
[cheats-world-renames]
illparkwhereiwant = pickupbyufo
```

See [list of available cheats](Cheat-codes) that can be renamed.


# `[cheats-level-aliases]`
__(since TheXTech 1.3.6)__
Adds additional aliases to existing cheats at the levels only. Every key in this section should contain the original name of the cheat code and the value of the alias name. Both original and alias cheat codes will work.

Example:
```ini
[cheats-level-aliases]
donttypethis = destroytheworld
```

See [list of available cheats](Cheat-codes) that can have aliases.

# `[cheats-level-renames]`
__(since TheXTech 1.3.6)__
Renames existing cheat codes on levels only. Every key in this section should contain the original name of the cheat code and the value as a new name of the cheat. The original name of the cheat code will not work.

Example:
```ini
[cheats-level-renames]
needashell = whereismystone
```

See [list of available cheats](Cheat-codes) that can be renamed.

# Deprecated since 1.3.7

## Will be removed for packed (`.xta`) asset packs

### `[intro]`
Intro scene behaviour customization. See [[here|compat.ini---Tune-the-compatibility#activity-setup-section]].

- **enable-activity** - (`true/false`) Enables player activity on the intro scene. If disabled, no players will walk on the scene, the camera will stay fixed on the same position, visible NPCs will work.
- **max-players-count** - (integer) Specify the number of playable characters that will walk on the intro scene. The default is 6. If set to 0, it's equal to `enable-activity = false`
- **characters** - (comma-separated integer list) Specify which playable characters are seen. Default `1,2,3,4,5`. To keep Mario and Peach only, specify `1,3`.

### `[outro]`
Outro (credits) scene behaviour customization. See [[here|compat.ini---Tune-the-compatibility#activity-setup-section]].

- **enable-activity** - (`true/false`) Enables player activity on the outro scene. If disabled, no players will walk on the scene, the camera will stay fixed in the same position (where you will place your player start points), and visible NPCs will work.
- **max-players-count** - (integer) Specify the number of playable characters that will walk on the outro scene. Default is 5. If set to 0, it's equal to `enable-activity = false`
- **characters** - (comma-separated integer list) Specify which playable characters are seen. Default `1,2,3,4,5`. Example, to keep Mario and Peach only, specify `1,3`.
- **states** - (comma-separated integer list) Specify which states playable characters will have.
- **mounts** - (comma-separated integer list) Specify which mounts playable characters will use.
- **auto-jump** - (`true/false`) Enable the automatic jump when players pass by a cliff. It may glitch sometimes while enabled.
- **walk-direction** - (`left/idle/right`) Specify the walk direction for all characters.
- **initial-directions** - (comma-separated integer list) Specify which direction playable characters will have while set to idle: -1 left, 1 right, 0 random.

## Backward Compatibility

### `[credits]`

- **game-credit-X** - (string) Additional credits lines. The "X" is the counter of additional lines. You should start it with 1, and for every new line, increase the value. Lines will continue until the next number will not be specified in the section.
   - **Note: These fields have no effect if the "game-credits-file" field specified and the linked file contains valid credits lines.**

Example for prior-1.3.7:
```ini
[credits]
font = 5
homepage = "Thank you for playing this game!"
game-credit-1 = "Cool author one"
game-credit-2 = "A friend"
game-credit-3 = "The sister"
game-credit-4 = "The reader of this article"
```
