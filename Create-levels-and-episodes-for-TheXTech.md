This engine has full compatibility with almost all old episodes developed for SMBX 1.3 with some minor exceptions (if the certain level or episode do rely on the bug of the old game, you can add the ["compat.ini" file](compat.ini---Tune-the-compatibility) at your level or episode to re-enable certain bugs which are required for level or episode to work normally). Also, you may switch the speed-run mode that will fell back into the enforced compatibility mode depending on the selected mode (mode 2 keeps these bug fixes have existed at SMBX2, and mode 3 enables all bugs of the SMBX 1.3 game). At the same time, the engine gives a lot of extra features, and you are not enforced to fully target SMBX 1.3 limits (see the paragraph below), all levels and episodes saved in the new format will work on TheXTech for all platforms it supports.

    You should give a note that your episode requires SMBX on TheXTech engine 
    for the work of your episode when you do publish it.

## Using classic development kit of SMBX 1.3
You can use the same tools as you used to develop episodes for the original SMBX 1.3 (include the classic built-in editor of the old game). The new engine doesn't include its own editor anymore, instead, you have two options to get the editor for this engine:
* Do use the vanilla Editor and have all limits as SMBX 1.3
* Do development in the modern Moondust Editor that will allow you to use brand-new features of the engine that were inaccessible from the old editor

## Getting modern development kit
You need to simply download the [standalone Moondust Devkit (former PGE Project Devkit)](https://wohlsoft.ru/projects/Moondust/#downloads) (You will need the **laboratory** version!) and take the [latest "TheXTech SDK" configuration package](https://github.com/Wohlstand/TheXTech-SDK). 

### How to enable the level testing
Once you will start the Moondust (PGE) Editor, to get the direct level testing work, you should:
* Open (or create a new) any level file
* Open the `Test -> TheXTech` menu, and choose the `Change path to TheXTech...` menu item. 
* You need to specify (or browse) the full path to the actual executable of the game and press the Ok button.
* Once you set this properly, you can press the F5 key to start the level testing now.
* While the level testing is going, you can use the "magic hand" feature to grab/put elements in the running game: select the element at the editor's toolbox, then switch into the running game's window, and put the element into the screen. You can toggle the eraser by pressing the middle mouse button or switch the selection mode by pressing the right mouse button.

## New features of TheXTech engine
Together with the full compatibility to episodes of the old format, TheXTech gives you a lot of new features you can use in your episodes.

You can save your level and world maps in modern LVLX and WLDX formats as they are natively supported by TheXTech include the numerous unique features that came from the Moondust and the SMBX-38A standards.

### General extras
* The engine does the full support for PNG graphics for level-wide and episode-wide customization.
* Supported for a lot of [music and sound formats](https://wohlsoft.ru/pgewiki/SDL_Mixer_X#Music_Formats).
* Customizable player hitbox calibration files (the same as for Moondust (PGE) Engine and SMBX2 being used) which you can create through the [Moondust Calibrator utility](https://wohlsoft.ru/pgewiki/Playable_character_Calibrator), included with Moondust Project toolchain.
* Support for level-wide and episode-wide "[sounds.ini](https://wohlsoft.ru/pgewiki/Sounds.ini_(Config_pack))" and "[music.ini](https://wohlsoft.ru/pgewiki/Music.ini_(Config_pack))" files to override the default music and SFX.

### Level extras
* Checkpoints can be used multiple times: the player will resume at the last taken point, all previously taken points will disappear with triggering of "dead" event per every taken checkpoint. The old behavior can be restored back using the "compat.ini" property per episode or per level.
#### Sections
* Vertical section wrap
* Support for more than 21 section
#### Background objects
* The full ability to use the Z-Layer and Z-Offset at background objects.
#### Warps
* The warp on entering the event.
* The custom "stars needed" message text.
* Two-way warps.
* Portal warps.
* Cannon pipes.
* "No interscene" flag (when the player enters, show the black screen instead of the player's portrait and their lives left)
* Ability to don't print the number of collected stars at the destination level when the player stands at the warp entrance.

### World map extras
* On world maps, there are more than 5 credit lines available.
* The ability to set up the custom music file provided.
* World maps have their own directory (by the same method as levels) that allows you to avoid the episode root directory being filled by the world map resources.
