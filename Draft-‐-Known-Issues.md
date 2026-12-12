This is a draft for the "Known issues" paragraph of releases. It gets changed during the development workflow, and snapshot of this page gets posted with every stable release.

# Known issues

* Audio may be choppy on Old 3DS.
* Texture load stutter is present on Wii.
* The screen may slightly judder during section resizes on 3DS and Wii.
* On 3DS, background texture may start to flashing. (https://github.com/TheXTech/TheXTech/issues/816) (Possibly solved, the primary reason of this is an out of memory).
* On 3DS the crash happens on attempt to quit by the home menu. (https://github.com/TheXTech/TheXTech/issues/738)
* On Windows 10 when running OpenGL with some ~2006 Intel iGPU on laptop, game would crash (possibly fixed).
* On Windows XP SP0 that uses **S3 Savage 4** video card is impossible to dynamically switch video modes: the game just crashes (blame video drivers by theme selves as they were always very bad, according to [random talk of people from the 2000s](https://www.kv.by/forum/forum1000000590.htm) (in Russian) ).
* On Linux/Wayland, Window icon can't be changed while running game. (https://github.com/TheXTech/TheXTech/issues/939)
* On Linux/Wayland, Mouse cursor doesn't gets unlocked from window on toggling windowed mode after fullscreen. (https://github.com/TheXTech/TheXTech/issues/937)
* Editor doesn't supports large fonts (I.e. Chinese, Korean, etc). (https://github.com/TheXTech/TheXTech/issues/884)
* At Web version (Emscripten-built) the framerate may go incorrectly. (https://github.com/TheXTech/TheXTech/issues/851)
* On some hardware, randomly and rare, alpha-channel might me messed up when using OpenGL render backend. (https://github.com/TheXTech/TheXTech/issues/743)
* The LunaDLL's timer gets overlapped with the medals tracker. (https://github.com/TheXTech/TheXTech/issues/1102)
* On iOS devices (iPhone 6S and newer that has the Taptic Engine equipped), when the tactile vibration is activated while playing using touch screen, the device might start to infinitely buzz at any random moment. To escape this problem it's need to switch from the game app to any other or to the main screen using home button or the home bar (depending on the device model) and wait when vibration will stop, and then, return to the game. (https://github.com/TheXTech/TheXTech/issues/1189)

## Notes
There are some items are resolved at the development branch, but still presented at the stable branch. So, don't forget to remove items are fixed at the development branch (`main`) when taking a new stable branch from over current development one.

## Fixed at devel
- The screen may slightly judder during section resizes on 3DS and Wii.
* On old 3DS the out-of-memory crash might happen with the stable version of the game. The solution is not yet backported from the devel branch.
* On Wii, the crash may happen if remove the classic controller profile and try to hit any button on it. (https://github.com/TheXTech/TheXTech/issues/1082)
* On 3DS, when playing external episodes packed as ROMFS, might have some resources such as custom music didn't properly loaded. (It was a different kind of the bug!).

