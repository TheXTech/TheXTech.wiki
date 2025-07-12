The executable of the TheXTech engine has support for command-line arguments to get a bit more control over the game:

```bash
   thextech  [-abefghikmpsx] [--bg-input] [--capabilities] [--export-lang]
             [--lang-no-blank] [--lang-update] [--no-frameskip]
             [--show-controls] [--speed-run-semitransparent] [--verbose]
             [--version] [--vsync] [-1 <c1;s2;m0;t0;r10;h2>] [-2
             <c1;s2;m0;t0;r10;h2>] [-c <string or directory path>] [-l
             <file path>] [-n <number 1 or 2>] [-r <render type>] [-u
             <directory path>] [-w <start warp index>] [--compat-level
             <modern, classic, vanilla>] [--game-dirname <directory name>]
             [--lang <en, ru, zh-cn, etc.>] [--lang-output <path to
             directory>] [--save-slot <number from 1 to 3>]
             [--show-battery-status <0, 1, 2, 3, or 4>]
             [--speed-run-blink-mode <opaque, always, never>]
             [--speed-run-mode <0, 1, 2, or 3>] [levelpath ...]
```

# General
* `--,  --ignore_rest` - Ignores the rest of the labelled arguments following this flag.
* `--version` - Displays version information and exits.
* `-h,  --help` - Displays usage information and exits.

## Setup
* `-m,  --show-fps` - Show FPS counter on the screen.
* `-x,  --max-fps` - Run FPS as fast as possible (when vertical synchronization is active, this option has no effect).
* `-s,  --no-sound` - Disable sound and play the game in silence.
* `-f,  --frameskip` - Enable frame skipping mode.
* `--no-frameskip` - Disable frame skipping mode, oppose to the `-f,  --frameskip` setting.
* `--bg-input` - Allow background input for joysticks
* `-p,  --never-pause` - Keep game always active even window have no focus (useful for debugging and testing).
* `-r <render type>,  --render <render type>` Render mode:
  * `sw` - Software render (used as a fallback when hardware doesn't works).
  * `hw` - Auto select the render (currently OpenGL for PC, and OpenGL ES for mobile). [Working by default]
  * `sdl` - Hardware accelerated SDL2 render.
  * `opengl`^1 - Hardware OpenGL 2.1+ render.
  * `opengles`^1 - Hardware accelerated OpenGL ES (mobile) 2.0+ render.
  * `opengl11`^1 - Hardware accelerated OpenGL 1.1~2.0 render (legacy).
  * `opengles11`^1 - Hardware accelerated OpenGL ES 1.1 (legacy).
* `--vsync` - Limit the framerate to the screen refresh rate. Therefore, game speed is 12/13 multiplier due to the framerate of SMBX64 is 65 FPS.
* `--show-battery-status` - Display the battery status indicator (if available)
  * `0` - Never show (Default)
  * `1` - Show on fullscreen only when the battery low
  * `2` - Show when battery low
  * `3` - Show always on fullscreen only
  * `4` - Always show
* `--show-controls` - Display the current controller state while the game process
* `--lang <en, ru, zh-cn, etc.>` - Run the game with the selected language by code.
* `-c <directory path>, --asset-pack <directory path>` Specify the different asset pack to play, by directory or by ID. If by ID, the engine will look for an asset pack with the specified ID in the `assets/` subdirectory of the system and user directories. (**Note:** The user directory will stay the same as without this option, the assets root gets never written.)
* `-u <directory path>,  --user-directory <directory path>` Specify the different writable user directory to store settings, gamesaves, logs, screenshots, etc.
* `--game-dirname <directory name>` - Specify the game directory name for default locations. This replaces `TheXTech` in the system assets and userdata paths.

^1: Maybe unavailable on some platforms.

## Gameplay
* `--compat-level` - Enforce the specific gameplay compatibility level
  * `modern` - TheXTech native, all features and fixes enabled (Default)
  * `classic` - Disables all features and bugfixes except of crticial updates. This value has an `smbx2` that was been here before TheXTech 1.3.7.
  * `vanilla` - Enforces the full compatibility with the SMBX 1.3 behaviour. This value has an `smbx13` that was been here before TheXTech 1.3.7.

**Note:** If speed-run mode is set, the compatibility level will be overridden by the speed-run mode.


## Speed-Running mode
It's a special feature that was added to The X-Tech 1.3.4. It enables the playthrough stopwatch that shows how long was passed since the level and episode started.
* `--speed-run-mode <mode>` - Enable the Speed-Running mode:
  * Mode `0` - Disable the Speed-Running, default behaviour.
  * Mode `1` - Enable the X-Tech native mode, the timer will be shown, no special limits will be enabled. Can be used for The X-Tech exclusive episodes (those episodes that were designed for The X-Tech engine originally and are intended to work on The X-Tech).
  * Mode `2` - Shows the timer and runs the game in Classic mode with all bugfixes and updated disabled except of critical, [see here for the details](https://www.speedrun.com/smbx/thread/ui9sx/3#e68r6).
  * Mode `3` - Simulates vanilla SMBX 1.3 physics, the timer will be shown and **all gameplay bugfixes will be disabled** to reproduce the original game's behavior.
* `--speed-run-semitransparent` - Make the stopwatch be shown in a semi-transparent form.
* `--speed-run-blink-mode <opaque, always, never>` - Choose the speed-run timer blinking effect for a level/episode completion.
  * `opaque` - Blink effect works when semi-transparent mode is not enabled.
  * `always` - Blink effect will work always.
  * `never` - Disable blink effect completely.


**Mode 2 or Mode 3 is required to speedrun SMBX Episodes.**


## Level testing
* `<path to file>` - Path to level file to run the level test.
* `-e,  --editor` - Open a level file in the editor.
* `-a,  --grab-all` - Enable ability to grab everything while level testing.
* `-g,  --god-mode` - Enable god mode in level testing.
* `-k,  --magic-hand` - Enable magic hand functionality while level test running (allows you to pick-up, place, and remove elements from a scene while playing a level test).
* `-n <number 1 or 2>,  --num-players <number 1 or 2>` - Count of players.
* `-w <start warp index>,  --start-warp <start warp index>` - Warp index to start level test at.
* `-b,  --battle` - Test level in battle mode.
* `-1 <setup>, --player1 "<setup>"` - Setup of playable character for player 1 with a given setup string in following format:
  * `"c1;s2;m0;t0;r10;h2"` - a semicolon separated arguments. **Note: The whole string must be quoted**.
    * cX (X = 1 to 5) - character
    * sX (X = 1 to 7) - state
    * mX (X = 0 to 3) - mount
    * tX (X = 0 to 10) - mount type
    * rX (x = 0 to 292) - the reserved NPC-ID of the bonus for characters 1 and 2.
    * hX (x = 1 or 3) - the health level for characters 3, 4, and 5 (Note: for the state 1 the health will always 1, for other sates the health will be 2 or 3).
* `-2 <setup>, --player2 "<setup>"` - Setup of playable character for player 2 with a given setup string (same as for `-1`/`--player1`).

## Episode testing
* `--save-slot <number from 1 to 3>` - Save slot to use for the world play. If selected save slot is 0, the game will never be saved.
* `<path to file>` - Path to world file to run the world test.

## Special
* `-i,  --interprocessing` - Run level testing in the interprocess mode. After using this option, the game starts in a level test mode and will start waiting for raw level file data to run it. A Moondust Engine compatible [[IPC protocol]] is used to communicate.

## Language tools
* `--export-lang` - Action to export the default language template and prints it into `stdout`.
* `--lang-update` - Action to perform an update of all language of assets package: missing lines will be added.
* `--lang-output <path to directory>` - Set the path to the languages directory that needs to be updated (Works in combination with `--lang-update` only).
* `--lang-no-blank` - Don't put blank lines into translation files (Works in combination with `--lang-update` only).

## Deprecated
* `-r/--render vsync` - **Use `--vsync` instead.** Hardware accelerated with the v-sync enabled.
* <s>`-l <file path>, --leveltest <file path>` - Start a level test on a given level file.</s> OBSOLETE OPTION: now you able to specify the file path without -l or --leveltest argument.
