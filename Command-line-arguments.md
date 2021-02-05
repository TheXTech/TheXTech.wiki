An executable of TheXTech engine has a support for command line arguments to get a bit more control over the game:

```bash
thextech  [-i] [-k] [-x] [-m] [-a] [-g] [-b] [-p] [-s] [-f] 
          [-2 <c1;s2;m0;t0 : c - character, s - state, m - mount, t - mount type>] 
          [-1 <c1;s2;m0;t0 : c - character, s - state, m - mount, t - mount type>] 
          [-n <number 1 or 2>] 
          [-l <file path>] [-r <render type>] [--] [--version] [-h]
          <path to file>
```

## Setup
* `-m,  --show-fps` - Show FPS counter on the screen.
* `-x,  --max-fps` - Run FPS as fast as possible (when vertical synchronisation is active, this option has no effect).
* `-s,  --no-sound` - Disable sound and play game in a silence.
* `-f,  --frameskip` - Enable frame skipping mode.
* `-p,  --never-pause` - Keep game always active even window have no focus (useful for debugging and testing).
* `-r <render type>,  --render <render type>` Render mode:
  * `sw` - Software (used as a fallback when hardware doesn't works)
  * `hw` - Hardware (working by default)
  * `vsync` - Hardware with vsync

## Speed-Running mode
It's a special feature that was added since The X-Tech version 1.3.4. It enables the playthrough stopwatch that shows how long was passed since the level and episode start.
* `--speed-run-mode <mode>` - Enable the Speed-Running mode:
  * Mode `0` - Disable the Speed-Running, default behavior.
  * Mode `1` - Enable the X-Tech native mode, the stopwatch will be shown, no special limits will be enabled. Can be used for The X-Tech exclusive episodes (those episodes that were designed for The X-Tech engine originally and intended to work on The X-Tech).
  * Mode `2` - Enable the X-Tech limited mode, same as 1, also, **disables** the [last warp hub resume](https://github.com/Wohlstand/TheXTech/wiki/compat.ini---Tune-the-compatibility#enable-last-warp-hub-resume) feature that allows the player to resume the hub-based episode game at the last entered level door. **Required for SMBX episodes speed-runs**, [see details here](https://www.speedrun.com/smbx/thread/ui9sx/1).
  * Mode `3` - Enable the strict vanilla SMBX 1.3 mode, the stopwatch will be shown and **all gameplay bugfixes will be disabled** to reproduce the buggy behavior of the original game. Can be used for the fair playthrough of the game has to feel all the original game's bugs.
* `--speed-run-semitransparent` - Make the stopwatch be shown in a semi-transparent form.

## Level testing
* <s>`-l <file path>, --leveltest <file path>` - Start a level test of a given level file.</s> OBSOLETE OPTION: now you able to specify the file path without -l or --leveltest argument.
* `-a,  --grab-all` - Enable ability to grab everything while level testing.
* `-g,  --god-mode` - Enable god mode in level testing.
* `-k,  --magic-hand` - Enable magic hand functionality while level test running (allows you to pick-up, place, and remove elements from a scene while playing a level test).
* `-n <number 1 or 2>,  --num-players <number 1 or 2>` - Count of players.
* `-b,  --battle` - Test level in battle mode.
* `-1 <setup>, --player1 <setup>` - Setup of playable character for player 1 with a given setup string in following format:
  * `c1;s2;m0;t0` - a semicolon separated arguments
    * cX - character (where X - is a digit from 1 to 5)
    * sX - state (where X - is a digit from 1 to 7)
    * mX - mount (where X - is a digit from 0 to 3)
    * tX - mount type (where X - is a digit from 0 to 10)
* `-2 <setup>, --player2 <setup>` - Setup of playable character for player 2 with a given setup string (same as for player1).
* `<path to file>` - Path to level file to run the test.

## Special
* `-i,  --interprocessing` - Run level testing in the interprocessing mode. After using this option, game starts in a level test mode and will start the waiting for a raw level file data to run it. A PGE Engine compatible [[IPC protocol]] is used to communicate.