# Running game on 3DS
You can run a game using a hacked 3DS hardware, or an emulator (such as Citra) to play the 3DS version of the game.

# Running on hardware
- Download both 3DSX (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-3ds) version) and the **[game assets packages](Game-assets-packages)**.
- At root of your SD card, create the **3ds/thextech** directory.
- Depending on the type of assets (generic or romfs package with content optimized for 3DS), installation methods are different:
  - If it's a non-converted assets, unpack the content of **Assets** archive into the **3ds/thextech** directory.
  - If it's a romfs package, unpack the **.romfs** file from the Assets archive into the **3ds/thextech** directory and renane it into **assets.romfs** (Ensure that full path should be **3ds/thextech/assets.romfs**).
- Place the **3DSX** file into the 3ds directory at your SD card root.
- Try to run the game via the **Homebrew Launcher**.

**Note:** If you want to play another game, you should place a different game assets package into the same directory: currently 3DS port of TheXTech doesn't support ability to run different games like Android port has.

# Running on emulators
- Download both 3DSX (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-3ds) version) and the **[game assets packages](Game-assets-packages)**.
- At the directory linked as an SD card, create the **3ds/thextech** directory.
- Depending on the type of assets (generic or romfs package with content optimized for 3DS), installation methods are different:
  - If it's a non-converted assets, unpack the content of **Assets** archive into the **3ds/thextech** directory.
  - If it's a romfs package, unpack the **.romfs** file from the Assets archive into the **3ds/thextech** directory and renane it into **assets.romfs** (Ensure that full path should be **3ds/thextech/assets.romfs**).
- Place the **3DSX** file into any convenient directory.
- Try to open the **3DSX** file via the emulator.

**Note:** If you want to play another game, you should place a different game assets package into the same directory: currently 3DS port of TheXTech doesn't support ability to run different games like Android port has.

# Converting game assets into optimised form
In order to improve the general performance on 3DS, you are required to convert the game assets package (and custom episodes) into the optimized format that 3DS could load quickly. You can follow this manual on [how to convert the game assets package](Building-for-3DS#asset-conversion) into optimized format. You are required to download the TheXTech source code package as it contains necessary helper scripts for the process.
