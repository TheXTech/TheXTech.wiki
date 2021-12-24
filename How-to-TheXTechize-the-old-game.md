What there are **packed games**? There are several episodes such as "Sarasaland Adventures", "Super Talking Time Brothers", "Yoshi's Archipelago", etc. that get shipped with the modified game assets and have their own SMBX game executable, modded in most cases. You can't simply take the episode from it as it will don't work properly, mainly because every packed game provides the major replacement of global SMBX assets including music and sounds that was been impossible to replace until modern engines allowed that.

This manual will help you to convert the packed game into TheXTech-compatible format. While TheXTech allows you to play old episodes in as-is form without conversion, packed games do require you to convert entire default GFX assets (everything inside the "graphics" sub-directory) into the PNG format. All important hardcoded image resources will be automatically extracted and converted into a compatible format too.

1. Download [the conversion kit](https://wohlsoft.ru/TheXTech/_downloads/thextech-convert-kit.zip) archive and mix the content with the packed game's root
2. Make sure the old game executable is named "smbx.exe" (or "asmbxt.exe" and "a2mbxt.exe"), otherwise, you will be not able to convert hardcoded resources into the compatible format. If the executable has a different name, please rename it into "smbx.exe" by yourself.
3. Depending on your system, run the conversion script in the terminal (or command line):
   * On Windows, you need to run the `gfx-convert-win.cmd` script.
   * On Linux, you need to run the `bash gfx-convert-lin.sh` script.
4. The script will ask you, do remove all old GIFs while the conversion process or keep them? Press the Y key to remove all old GIFs after conversion, or N to keep. Once the conversion process will finish, you will see the message in the terminal that tells about finishing the conversion process.
5. Find the "plain runtime" section at the [downloads page](https://wohlsoft.ru/forum/viewtopic.php?f=5&t=3677) and take the version compatible with your platform. Take the executable file (`thextech` at Linux archives, or `thextech.exe` and all DLL files at Windows archives) and put it at the packed game directory. OR, pack the entire directory into the archive and upload it into your Android devices, then unpack it on the device itself. You can use the Andriod version of TheXTech to run the game (select the directory from the Settings menu at the launcher).
6. Try to launch the "thextech" application, the game should work now.
7. Optionally, edit the "[gameinfo.ini](gameinfo.ini)" file and change the game title and character names for consistency.

## Notes
* TheXTech unlike the original SMBX doesn't have any truly hardcoded GFX assets, all previously hardcoded GFX are now located at the `graphics/ui` directory.
