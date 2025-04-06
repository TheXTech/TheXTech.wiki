This is a draft for the "Known issues" paragraph of releases. It gets changed during the development workflow, and snapshot of this page gets posted with every stable release.

# Known issues

* Audio may be choppy on Old 3DS.
* Texture load stutter is present on Wii.
* The screen may slightly judder during section resizes on 3DS and Wii.
* Closing the game using the Home button or Power button occasionally causes crashes on 3DS.
* The viewport is sometimes incorrect on Vita.
* On Windows 10 when running OpenGL with some ~2006 Intel iGPU on laptop, game would crash (possibly fixed).
* On Windows XP SP0 that uses **S3 Savage 4** video card is impossible to dynamically switch video modes: the game just crashes (blame video drivers by theme selves as they were always very bad, accordign to [random talk of people from the 2000s](https://www.kv.by/forum/forum1000000590.htm) (in Russian) ).

## Notes
There are some items are resolved at the development branch, but still presented at the stable branch. So, don't forget to remove items are fixed at the development branch (`main`) when taking a new stable branch from over current development one.

## Fixed at devel
- The screen may slightly judder during section resizes on 3DS and Wii.
