This is a small step-by-step note to remind you on how to proceed with the stable release of a new version of TheXTech

# Before start
## 1. Fix known bugs if possible
Ensure all [native bugs](https://github.com/TheXTech/TheXTech/issues?q=is%3Aopen+is%3Aissue+label%3A%22native+bug%22+) (not counting vanilla) were fixed and related issues were closed. Otherwise, if it's impossible to fix them in the nearest time, document them as "[known issues](Draft-‐-Known-Issues)" at the release notes. Also, make sure the "Known releases" paragraph is clear and contains only actual problems on the moment of preparation to the release.

## 2. Keep mainstream assets packs up to date
Make sure all important resources were provided to mainstream assets packages and into the TheXTech conversion kit for packet cames.

## 3. Actualize translations
Remind all translators to actualize their translations as fast as they can.

## 4. Ensure all CI builds are valid and work
Make sure that automated builders do not fail and they can produce valid assemblies for the rest of the supported platforms and they work.

# Release
## Synchronise documentations
- Ensure command-line arguments were all documented
- Ensure new options for compat.ini and gameinfo.ini are documented
- Ensure CMake options are all documented
- Ensure "how to make episodes" and "converting packed games" manuals are up to date
- Ensure README.md is up to date

## Change version number at "version.cmake"
Get rid of the "-dev" suffix and set the proper version number of the release and wait until CI builds every package.

**Note:** If releasing a hotfix without updating Android binaries to [avoid autobuild's hopeless attempt to fetch the build that doesn't exists](https://github.com/TheXTech/TheXTech/issues/1193) make sure that Github release tag contains a suffix like `-wii-hotfix`, or something also.

## Ensure the content of "changelog.txt" is valid
Verify that "changelog.txt" contains valid version number in the list, and fix if needed.

After everything, update the changelog for Android at the `fastlane/metadata/android/` sub-directory by adding of new release posts.

## Manually trigger special release CI workflows
- Trigger the [F-Droid CI](https://github.com/TheXTech/TheXTech/actions/workflows/android-fdroid-ci.yml) task.
- Trigger the [Windows CI](https://github.com/TheXTech/TheXTech/actions/workflows/windows-ci.yml) task to perform the release code signing.

## Run the script to download all CI-built packages
Use the special script `download-all-dev.sh` to download all packages required to make a release. Before, modify the script and set the version number equal to the destination release number.

## Upload packages
Upload these packages to the WohlSoft server and the GitHub release draft. Remove old versions from WohlSoft (move them into [archive.wohlnet.ru](https://archive.wohlsoft.ru/TheXTech-old-releases/)).

Run the `./publish_emscripten.sh` script to update all public stable Web instances.

## ONCE: Update homepage
Since the next release will be first signed by SignPath, it's required to add the "Signed with SignPath" banner at every Windows binary download at the [official homepage](https://wohlsoft.ru/projects/TheXTech/) as it's required. And update templates of GitHub Release posts to include the note about SignPath signing for Windows binaries.

## Update forum posts to point to new versions and changelog
Update all links at the forum to make sure they are linked to the latest release. Include an updated changelog.

## Write a brief description for the new version and post it
- Make a brief description of the update
- Post it with the release page on GitHub
- Post it at the WohlSoft news
- Post it on forum topics:
  - [WohlSoft forum](https://wohlsoft.ru/forum/viewforum.php?f=125) (Set announcement priority to 14)
  - [Chinese SMBX World](https://smbx.world/d/44-thextech-danger-here-is-english)
  - ~~[SMBX Forum](https://www.smbxgame.com/forums/viewtopic.php?f=69&t=25352)~~ No longer needed
  - ~~[Talkhaus](https://talkhaus.raocow.com/viewtopic.php?f=54&t=19188)~~ No longer needed
  - Ping to Rosie's PM that new release is out.
  - Ping YiDao (now 斬風千雪 in QQ) to clarify AUR packages.

## Take a break
The release has been created, so, it's time to take a break with a cup of tea.
