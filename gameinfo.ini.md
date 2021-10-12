This is a special file used to declare the game settings per assets package: Define the game title, character names, specify behavior for intro and outro scenes, add more credits lines, and some other properties. This file should be placed at the assets root directory (among with intro.lvl(x) and outro.lvl(x)).

# `[game]`
General game properties.
- **title** - (string) The game title shown at the window title and at the credits.
- **disable-two-player** - (`false/true`) Block the ability to use two-player mode. Please use this for packed games developed for single-player only.
- **disable-battle-mode** - (`false/true`) Block the ability to use battle mode. Use this for packed games that doesn't ship any battle levels.

# `[characters]`
List of character names.
- **namex** - (string) The name of the character with "x" number. So, to rename Mario, specify `name1 = Demo`, to rename Peach, specify `name3 = Kood`, etc.

Example:
```ini
[characters]
name1 = "Demo"
name2 = "Iris"
name3 = "Kood"
name4 = "Raocow"
name5 = "Sheath"
```

# `[android]`
Android launcher specific settings.
- **logo** - (string) The relative path to the logo image shown at the launcher. (Example: `graphics/ui/MenuGFX2.png`)
- **background** - (string) The relative path to the background image shown at the launcher. (Example: `graphics/background2/background2-2.png`)
- **background-frames** - (integer) The number of animation frames on the background picture. Frames are going sequentially by vertical direction from up to down. The count of frames will split the full image into 4 pieces vertically. Every piece will be shown after the delay. Default 1 (i.e. no animation specified).
- **background-delay** - (integer) The millisecond delay between background animation frames. Default 125.

# `[intro]`
Intro scene behaviour customization.
- **enable-activity** - (`true/false`) Enable players activity on the intro scene. If disabled, no players will walk on the scene, the camera will stay fixed on the same position, visible NPC will work.
- **max-players-count** - (integer) Specify the number of playable characters that will walk on the intro scene. Default is 6. If set to 0, is the same as `enable-activity = false`
- **characters** - (comma-separated integer list) Specify which playable characters will play the scene. Default `1,2,3,4,5`. Example, to keep Mario and Peach only, specify `1,3`.

# `[outro]`
Outro (credits) scene behaviour customization.
- **enable-activity** - (`true/false`) Enable players activity on the outro scene. If disabled, no players will walk on the scene, the camera will stay fixed on the same position (where you will place your player start points), visible NPC will work.
- **max-players-count** - (integer) Specify the number of playable characters that will walk on the outro scene. Default is 5. If set to 0, is the same as `enable-activity = false`
- **characters** - (comma-separated integer list) Specify which playable characters will play the scene. Default `1,2,3,4,5`. Example, to keep Mario and Peach only, specify `1,3`.
- **states** - (comma-separated integer list) Specify which states playable characters will have.
- **mounts** - (comma-separated integer list) Specify which mounts playable characters will use.
- **auto-jump** - (`true/false`) Enable the automatical jump when players get the cliff while walking. It may glitch sometimes while enabled.
- **walk-direction** - (`left/idle/right`) Specify the walk direction for all characters.
- **initial-directions** - (comma-separated integer list) Specify which direction playable characters will have while standing idle: -1 left, 1 right, 0 random.

# `[credits]`
Tune the credits list.
- **font** - (integer) The built-in font type number used to print the text. Default 4.
- **homepage** - (string) The last line shown at the credits. Usually the home page is shown. Can be replaced with a phrase such of "Thanks for the game!", etc.
- **game-credit-x** - (string) The additional line of credits. The "x" is the counter of additional lines. You should start it with 1, and every new line, increase the value. Lines will continue until the next number will not be specified in the section.

Example:
```ini
[credits]
game-credit-1 = "Cool author one"
game-credit-2 = "A friend"
game-credit-3 = "The sister"
game-credit-4 = "The reader of this article"
```