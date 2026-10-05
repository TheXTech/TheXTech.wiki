# Running games on tvOS
Running games on the Apple TV devices is a very special case: unlike other systems, tvOS doesn't offers the access to the permanent storage for user data at applications. Instead it only offers 500 KB for the setting storage and the cache directory that might be cleaned up by tvOS once it realise the storage is overflown. This case complicates the way of the content supplying. Some projects like [RetroArch](https://docs.libretro.com/guides/install-ios/#installation) has the built-in Web server to allow users supply their content to the application's cache directory. In the case of TheXTech, you need to bundle all the necessary content (games and custom episodes) into the package itself and install it to the device. This way at least will guarantee that content won't be erased by random wish of the tvOS.

## Before to start
- You are required to have a computer (PC or Mac) in order to prepare the content and install the application.
- **Download and install the compatible IPA for tvOS of the game engine itself**, you will need to download the **Plain runtime** edition (the [stable](https://wohlsoft.ru/projects/TheXTech/#links), or the [in-development](https://github.com/TheXTech/TheXTech/wiki/Fresh-devel-builds#ios) version). The installation of the game engine itself is described at the [dedicated manual](Install-runtime-to-iOS-or-tvOS) since this describes installation of the content.
- **Download one of the [archives of the game assets package itself](Game-assets-packages)** on your computer.

# Preparing the game
As it was explained above, you will need to inject the content into the IPA before to sign and install it.
- Unpack the downloaded IPA file using any ZIP archiver (in some cases you need to rename the .ipa extension into the .zip). You will get the directory named "`Payload`" where the application's bundle named "`TheXTech.app`" inside.
- Inside the "`Payload/TheXTech.app/`", create the sub-directory and name it "`assets`".
- Unpack the downloaded Game archive and move the content into the "`Payload/TheXTech.app/assets`" directory and make sure the content is placed at its own sub-directory with any name. For example, if you downloaded the "Adventures of Demo" game, unpack the content of archive so all the files appears at the directory like "`Payload/TheXTech.app/assets/aod/`".
- Optionally, at the directory "`Payload/TheXTech.app/`" the directory named "`worlds`" and the sub-directory like "aod" (it should match the Game ID from the installed game pack) where you can put your custom episodes to play with the game.
- Pack the "`Payload`" directory using a ZIP archiver and rename the extension of the new created archive from the ".zip" into ".ipa".
- Sign and install the new-made IPA to your Apple TV using side-loading tools or install to the jailbroken device. You can read [the detailed manual here](Install-runtime-to-iOS-or-tvOS).

# Running the game
- Try to launch the TheXTech game from the start screen, the game should start work or report the missing assets. If that happen, please make sure you placed your content right, and repeat previous steps.
- Don't forget that Sideloaded applications at non-jailbroken devices require you to reinstall them every 7 days, that's a limitation of free developer Apple accounts.

# Notes
- To have the best experience you can **pair a game controller** with your Apple TV device if you don't want to play the "extra hardcore mode" using just the Siri Remote with few buttons available for the assignment.
- If you want, you can produce multiple different bundles for different games and content, however, you will need to assign them the different application ID and edit the Info.plist inside the bundle to give it a different launcher name to not confuse between "clones".