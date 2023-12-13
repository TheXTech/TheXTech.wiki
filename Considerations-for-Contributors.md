We're glad you're interested in the project! Well-implemented PRs that improve TheXTech's compatibility with SMBX64 or add/improve our ports are always welcome. We are also very interested in PRs that add quality-of-life features to base SMBX64 content.

# Project Roadmap

A broad overview of the goals for the project in the next few versions:

* [Multiple resolution system to play game at non-800x600 resolutions](https://github.com/Wohlstand/TheXTech/pull/328)
* In-game configuration system
* Shared-screen and split-screen >2P multiplayer
* Initial Lua scripting and GLSL ES shader API
* NetPlay (aka Online Play) system

Please see the Issues that developers have endorsed for a fine-grained list of the development tasks and targets we are currently considering.

## An important note

TheXTech is based on the SMBX64 standard, and it also aims for limited compatibility with the other SMBX branches. Therefore, it's a **SMBX64-Hybrid Engine**; So issues or PRs whose purpose is to make the base TheXTech engine imitate any non-SMBX games, will be rejected as **out-of-scope**, and such discussions will be categorized as "TheXTech Game Asset Pack" topic. It may be possible for [[user-made asset packs|Create-an-Asset-Pack]] to do similar things once LUA script system is available.

# TheXTech content standard
We are in the process of developing a content standard for TheXTech, including new engine features such as multistars, more flexible warps, and world map sections. We are also developing a scripting layer including TheXTech-specific Lua and GLSL ES APIs.

We are being very careful in how we create the TheXTech standard, and we are generally hesitant to accept PRs that add new content to the standard. We intend to maintain indefinite compatibility with all content created for TheXTech 1.3.7+, and this makes it difficult to remove or refactor features once added.

# Ports and limitations

We maintain ports for a wide variety of systems, and you should take care when developing new features to ensure that the appropriate ports of the game will continue to run with our minimum system requirements (16 MB of RAM and 200 MHz CPU).

If you are interested in contributing new ports to any such systems, please see [[Porting]].