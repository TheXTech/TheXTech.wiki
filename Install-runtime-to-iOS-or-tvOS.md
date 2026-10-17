# Installing TheXTech Runtime to the iOS/tvOS
Unlike the rest of other platforms, installing on these is not trivial, and therefore this manual has been written to explain all the details. This requires you to use one of multiple available ways that offer different requirements. For the most of cases you are required to have a computer (PC or Mac) to perform the installation, or apply the Jailbreak on your device.

## Install methods
- Jailbreaking and installing using supported IPA installers.
- Building TheXTech runtime using Xcode from the source code as described [here for iOS](Building-for-iOS) and [here for tvOS](Building-for-tvOS).
- Using a third-party tool such as [AltStore](https://altstore.io/) that can install a built application by performing many of the same actions that Xcode does.
- Use Xcode with a developer account to load the IPA file directly, employing a signing tool like [iOS App Signer](https://www.iosappsigner.com/).
- If you run the Linux distribution on your computer, you can use the [Legacy iOS Kit](https://github.com/LukeZGD/Legacy-iOS-Kit) to perform application sideloading to your device.

## Downloading
There are three different IPA variants available for the iOS/iPadOS, and they has the difference on CPU architecture and on the supported iOS version:
- **IPA for iOS 12+ arm64** is targeted to modern devices, it will work on iPhine 5S and newer devices, iPad 5+, iPad Air, iPad Pro, and iPad Touch 6 and 7 since they have the ARM64 architecture.
- **IPA for iOS 9+ armv7** is targeted to old devices with iOS 9+ and the 32-bit CPU architecture such as iPhone 4S, iPhone 5 (but not iPhone 5S), iPad 2 and 3, and iPad Mini 1, etc.
- **IPA for iOS 9+ armv7s** is targeted to transitional devices which were been released during the transition from the 32-bit arm to the arm64. There are known devices which support this architecture are iPhone 5, iPhone 5c, and all three variants of the iPad 4.

The IPA for tvOS is only one since Apple TV only supports ARM64 architecture and the oldest Apple TV devices with the third-party applications support supports the latest tvOS version.

You can download stable versions [from the project page](https://wohlsoft.ru/projects/TheXTech/#links) or get one of in-development versions [from this page](https://github.com/TheXTech/TheXTech/wiki/Fresh-devel-builds).

## Installing
**IMPOIRTANT** _If you install the game to the Apple TV, you should first inject the content into IPA file before signing and installing the package, otherwise it's no other convenient way to supply the content is available for the tvOS. If you did that before while following another manual, then you can continue._

### Method 1: iOS App Signer
- Download and launch iOS App Signer, and add the downloaded `.ipa` file.
- Use an existing Apple Development certificate or sign up for a free or paid developer account.
- Ensure your device is registered. Refer to [link](https://developer.apple.com/help/account/register-devices/register-a-single-device) for details.
- Create a provisioning profile for your device. Follow these [instructions](https://developer.apple.com/help/account/manage-profiles/create-a-development-provisioning-profile).
- Use reverse-domain formatting, e.g., ru.myname.thextech (replace 'myname' with your name).
- Click start and save the new `.ipa` file.
- Open Xcode, go to `Window -> Devices and Simulators`, and select your device.
- In the right pane under 'INSTALLED APPS,' either drag and drop the new `.ipa` file or click '+' to navigate to the file.

### Method 2: AltStore
- Install and launch AltServer.
- Hold Option (macOS) or Left Shift (Windows) when clicking the AltServer icon to reveal new "Sideload .ipa…" menu option.
- Select the device you want to install TheXTech on (must be on the same Wi-Fi network as AltServer).
- Enter the email and password for your Apple ID.

### Method 3: Legacy iOS Kit on Linux
- Clone the [Legacy iOS kit](https://github.com/LukeZGD/Legacy-iOS-Kit/)'s repository if you did not that before. Otherwise, make sure you pulled the latest state.
- Plug your iPhone/iPad to your computer using data cable.
- Open terminal at the Legacy iOS Kit's repository, and run the `./restore.sh` command. You may be asked by SUDO password to let it initialise the connection with the device.
- Once you will see the menu, select the "Sideload IPA" menu item using UP and DOWN keys and hit ENTER.
- If you did not configured yet the account, please select the "Manage Plumesign Accounts" menu item.
  - Use the "Add Account" and follow instructions to add a new Apple account profile.
  - Use the "Select Account" to choose one of configured accounts if you have multiple of them.
- If you have the account configured, select the "Select IPA" item at the Sideload IPA menu, the file picker dialogue will show up, and you need to select the downloaded IPA file that you want to install on your device.
- Once IPA file is selected, use the "Install IPA using Plumesign" method.
  - During installation it might pop up a question on your device to trust or not. Hit "Trust" to allow applications installation from your computer. Hit "Enter" at the terminal to continue after confirmation on the device.
- After installation completed, it will show the full log of the installation, and if no errors shown, then you should find the launch icon on your device's main screen. If you see errors in the terminal and no launch icon appear, it's possible one of issues like the iOS device was not connected to the Internet for the needs of the profile verification, or other problem.
- Once you done, please quit using "Back" and then "Exit" menu item to correctly finalise the connection to the device.
- If you used the free Apple Developer account, you will need to reinstall the application every 7 days once provisioning profile gets expired.


# References
The RetroArch's manual is used to borrow some fragments for this article, the original is here: https://docs.libretro.com/guides/install-ios/#installation
