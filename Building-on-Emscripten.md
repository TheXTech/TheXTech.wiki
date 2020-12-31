Emscripten building in most similar to build on Linux, with one note: you must prepare a separate folder with game assets, include one or more episodes.

Before beginning work, install of Emscripten toolchain is required (this manual suggested: https://emscripten.org/docs/getting_started/downloads.html).

## Prepare assets folder which will be packed
To make your game working, you need to prepare an assets folder which will be embedded in your final build.
- First off, create a directory in any convenient place.
- Download one of two archives with compatible assets:
  * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-smbx13-assets-full.7z)
  * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-adventure-of-demo-assets-full.7z)
- After unpacking an archive, make "worlds" and "battle" folders and put your episode(s) and battle levels you want to include with your build of a game. Modify the content of stuff you would customize, etc.
- Be sure no junk and old game saves left in your episodes. Examples of junk files where "Thumbs.db" and siblings, "Desktop.ini", ".DS_Store" on macOS, etc.

## Building the stuff
The build of this on Linux or macOS suggested. Windows didn't test but should be possible.

- Open a terminal in the root of Emscripten toolchain, and execute next command:
```bash
source ./emsdk_env.sh
```

- Make a new build directory (where build-cache will be generated) in any convenient place.

- Run CMake configure through `emcmake` wrapper:
```bash
emcmake cmake \
    -G Ninja \
    -S "/path/to/sources/thextech/" \
    -B "/path/to/build-thextech-emscripten" \
    -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DENABLE_ANTICHEAT_TRAP=ON \
    -DENABLE_LOGGING=OFF \
    -DTHEXTECH_GAME_NAME_TITLE="Super Mario Bros. X - Web Edition" \
    -DTHEXTECH_CREDITS_URL="www.SuperMarioBrosX.org" \
    -DTHEXTECH_CREDITS_TITLE="Super Mario Bros. X" \
    -DPGE_PRELOAD_ENVIRONMENT="/path/to/your/assets/directory"
```

- Run building
```bash
emmake cmake --build "/path/to/build-thextech-emscripten" --target all
```

- Once build will complete, in your build directory you will find the built project in the `output/bin` folder:
  - thextech.html - a working template of a page with a playable game.
  - thextech.data - a pack of assets.
  - thextech.js - a built game.
  - thextech.wasm - WebAssembly data.

- Don't try to open the HTML file directly in a browser: the browser may blocking of local file system requests and prevent a game run. Instead, run some tiny web server with a document root in the `output/bin` folder, for example, via python:
```bash
python3 -m http.server
```
And then, you can open in your browser the `http://127.0.0.1:8000/thextech.html` and try a game in action.