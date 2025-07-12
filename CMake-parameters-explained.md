The Game gives you a flexible set of options you can use to produce various variants of the game builds for your purposes.

To apply every option from the command line, you need to use the `-D...` prefix, for example, `-DCMAKE_BUILD_TYPE=Debug` to set the `CMAKE_BUILD_TYPE` option with the `Debug` value.

# General options
* `CMAKE_BUILD_TYPE` - Specify the type of build:
  * `Debug` - Disable all optimizations and enable debug symbols. Use this build while hacking, debugging, and developing.
  * `Release` - The standard release which enables the rest of the optimizations and disables debug symbols.
  * `RelWithDebInfo` - The release which enables the rest of the optimizations, but keeps debug symbols enabled.
  * `MinSizeRel` - The release that enables the rest of the optimizations to produce the binary as small as possible. This is the default configuration for official releases of the game.

  Note: When using the Visual Studio or Xcode [generator](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html), this option has no major effect. Therefore, you should also specify the `--config <build type>` option while you run the CMake with the `--build .` argument to run the actual build.

* `CMAKE_INTERPROCEDURAL_OPTIMIZATION` - Specify whether you want a build using interprocedural optimzation (IPO) / link-time optimization (LTO). If this flag is set, the build will take substantially longer but the built game will likely be smaller and faster.

* `CMAKE_INSTALL_PREFIX` - Specify the path where to install the final build of the game. The default value depends on the platform. While the development process, you don't need to install the game, you can use it from the output directory directly.

# Platform specific options
* `PORTMASTER` (`ON/OFF`, `OFF` by default) - While building on Linux and UNIX-like operating systems, set this flag if your build targets to the PortMaster platform: specific integration will be enabled and the fullscreen-only mode will be enabled.
* `THEXTECH_CUSTOM_AUDIO_LIBRARY` (`ON/OFF`, `OFF` by default) - 3DS-only option that allows to enable the custom audio engine instead of the MixerX for some testing purposes.
* `THEXTECH_NO_BUILD_DATE` (`ON/OFF`, `OFF` by default) - Disables the embedding the date and time of the build to maintain the reproducibility.

# Debug options
* `ENABLE_ADDRESS_SANITIZER` - Enable the address sanitiser of the GCC compiler to detect possible memory leaks or memory access violations on runtime. Disabled by default.
* `ENABLE_LOGGING` - Enable the writing of log files during the game working. You may disable it if you don't want to write any log files. Enabled by default.
* `THEXTECH_CLI_BUILD` (`ON/OFF`, `OFF` by default) - Build the game as a terminal application for unit tests and recordings validness verification.
* `THEXTECH_NO_SDL_BUILD` (`ON/OFF`, `OFF` by default) - Build the game with disabled SDL2 usage, allowed at some platforms or when building with the CLI enabled.
* `THEXTECH_ENABLE_WIP_FEATURES` (`ON/OFF`, `OFF` by default) - Enable some very experimental and unfinished features presented in the code of the game.

# Libraries options
* `USE_SYSTEM_LIBS` - Do find the rest of the dependent libraries from the system prefix. (To get this work, you need to install SDL2 by your package manager or build it separately; and also, you will need to separately build and install the [libFreeImageLite](https://github.com/WohlSoft/libFreeImage) and [SDL MixerX](https://github.com/WohlSoft/SDL-Mixer-X) libraries).
* `USE_SYSTEM_SDL2` - Do use the SDL2 library from the system, but do the local build of libFreeImageLite and MixerX libraries.
* `USE_STATIC_LIBC` - Do static link of libc and libstdc++ (or libc++abi at BSD systems) to prevent the manual install of libraries separately. Other dependent libraries will also be statically linked. Do use this flag to produce portable builds.
* `PGE_USE_LOCAL_SDL2` - Use the vendored copy of SDL2 from the AudioCodecs repository. Enabled by default.

* `USE_SHARED_FREEIMAGE` - Do build the local libFreeImageLite as a shared library. By default, this library is built as a static library that links with the game build.
* `USE_FREEIMAGE_SYSTEM_LIBS` - Require libFreeImageLite to use libPNG and libJPEG libraries from the system environment. Otherwise, those libraries getting built in a place. Use this option on deploying to embedded systems to guarantee all required PNG/JPEG side optimizations for ARM/MIPS/PowerPC/Intel are properly enabled.
* `FREEIMAGE_PIC` - Enable or disable the position independent code compilation mode for the vendored FreeImage library.
* `USE_PNG_HARDWARE_OPTIMIZATIONS` - Disable or enable hardware optimisations for the vendored libPNG library.

* `PGE_SHARED_SDLMIXER` - Do build the local MixerX as a shared library. The default ON at Windows, Linux, x-BSD, and Haiku.

# Engine feature options
* `RANGE_ARR_USE_HEAP` - Make use of the heap instead of static arrays to store the internal data such as item arrays (blocks, BGO, NPC, etc.). This option should slightly reduce the size of the final binary. Keep a note that this would slow down the whole performance.
* `RANGE_ARR_UNSAFE_MODE` - Disable the rest of safety checks at the range array class implementation to increase the performance. Disabled by default. Keep a note that this may lead to a possible SIGSEGV failure when an invalid index got been passed.
* `ENABLE_ANTICHEAT_TRAP` - Makes `redigitiscool` cheat code a trap that will remove the game save and will immediately stop the game with a message box. Disabled by default. Use this option if you really won't make players cheat.
* `ENABLE_OLD_CREDITS` - Enforce original Redigit's credits as they were in the original SMBX 1.3 game. Disabled by default.
* `THEXTECH_ENABLE_AUDIO_FX` - Enable the real-time audio effects system. Enabled by default.
* `THEXTECH_ENABLE_LUNA_AUTOCODE` - Enable the LunaScript sub-system, the LunaDLL Autocode implementation. Enabled by default.
* `THEXTECH_ENABLE_DISCORD_RPC` - Enable the Discord RPC support. Enabled by default. **Available only on Windows x86 and x86_64, on macOS x86_64 and ARM64, and on Linux x86_64.**
* `THEXTECH_FORCE_FULLSCREEN`  (`ON/OFF`, `OFF` by default, `ON` enforced on some platforms) - Allow the game to work with full-screen mode only (no windowed mode will be allowed).
* `THEXTECH_ENABLE_EDITOR` (`ON/OFF`, `ON` by default) - Enable the build with the Editor enabled.
* `THEXTECH_ENABLE_TTF_SUPPORT` (`ON/OFF`, `ON` by default, `OFF` on DSi) - Enable the support for vector fonts powered by FreeType library.

# Graphics options
* `THEXTECH_USE_ANGLE_TRANSLATOR` (`ON/OFF`, `OFF` by default, `ON` on some platforms) - Use the Angle Translator library for OpenGL shaders.
* `THEXTECH_BUILD_GL_DESKTOP_MODERN`  (`ON/OFF`, `ON` by default everywhere, `OFF` on some platforms) - Enable the support for the modern Desktop OpenGL 3.x and newer render backend.
* `THEXTECH_BUILD_GL_DESKTOP_LEGACY`  (`ON/OFF`, `ON` by default everywhere, `OFF` on some platforms) - Enable the support for the legacy Desktop OpenGL 1.x/2.x render backend.
* `THEXTECH_BUILD_GL_ES_MODERN`  (`ON/OFF`, `ON` by default everywhere, `OFF` on some platforms) - Enable the support for the modern OpenGL ES 2.x+ render backend.
* `THEXTECH_BUILD_GL_ES_LEGACY`  (`ON/OFF`, `ON` by default everywhere, `OFF` on some platforms) - Enable the support for the legacy OpenGL ES 1.x+ render backend.

# Engine meta options
* <s>`THEXTECH_GAME_NAME_TITLE` - Custom game title that is shown in the title bar of the window.</s> REMOVED: Define `title=` in the `[game]` section of the **gameinfo.ini** file instead!
* `THEXTECH_CREDITS_URL` - Custom URL that is shown on the outro screen.
* `THEXTECH_CREDITS_TITLE` - Custom game title that is shown on the outro screen.

# Engine deployment options
* `THEXTECH_PACKAGE_NAME` - The name of the archive package resulted by using the "cpack" utility.
* `THEXTECH_EXECUTABLE_NAME` - The name of the executable file built.
* `THEXTECH_PRELOAD_ENVIRONMENT` - **macOS and Emscripten only** - The absolute path to the assets root to pack with the bundle or the WebAssembly build.
* `THEXTECH_BUNDLE_NAME` - **macOS only** - The name of the built bundle.
* `THEXTECH_ICON_NAME` - **macOS only** - The icon filename packed into the bundle.
* `THEXTECH_CUSTOM_ICON_PATH` - **macOS only** - The absolute path to the ICNS file to include as the bundle icon.
* `THEXTECH_DIRECTORY_PREFIX`: prefix used for the user/system directories. For instance:
  - `/usr/share/games/<THEXTECH_DIRECTORY_PREFIX>/` is searched for system-wide asset packs on the Unix build,
  - `/3ds/<THEXTECH_DIRECTORY_PREFIX>/` is the user directory on 3DS, and
  - `C:\Users\%USERNAME%\AppData\Roaming\<THEXTECH_DIRECTORY_PREFIX\` is the user directory on Windows Vista+.

  This is not needed for asset pack isolation, and should only be modified if you are forking TheXTech.

  **This replaces options `THEXTECH_FIXED_ASSETS_PATH`, `THEXTECH_USER_DIR_NAME`, and `THEXTECH_CUSTOM_USERDATA_DIR_NAME` from versions before v1.3.7.**
