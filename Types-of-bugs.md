# [This article is a draft]

The TheXTech project is known as a direct continuation of the original SMBX engine of version 1.3 which was being ported from the VB6 into C++. The result port is very accurate, so, among with physics behaviour and features, it inherits a large doze of original engine's bugs. And therefore, all reported bugs gets assigned to specific type:

* **Native bug** or just a **bug**: it's an own and unique bug of TheXTech which appears on TheXTech only and it does never appears on the original SMBX engine. These bugs has the highest priority and they should be fixed as fast as possible. Native bugs may have next types:
  * **Happens everywhere**: These bugs gets occured with no matter to enabled compatibility modes. Any crash bugs are here.
  * **Modern mode bugs**: These bugs do happen in the modern mode only and doesn't happen when one of compatibility modes enabled.
* **Vanilla bug**: it's a bug that got been inherited from the original SMBX engine and still gets reproduced in the TheXTech. Vanilla bugs do have next sub-categories:
  * "peculiarity" - a case that doesn't act as expected, but doesn't really hurt the player. The case you found is an example of this. We usually don't change these.
  * "bug" - a case that could hurt the player's situation. We usually fix these, but the fixes are not enabled in some play modes.
  * "critical bug" - a case that leads to an unfair death, a softlock, or an engine crash. We always fix these, and enable the fix in all modes except strict SMBX 1.3 compatibility mode.

To identify is the reported bug vanilla or native, you should use [this version of the VB6-SMBX](https://github.com/Wohlstand/smbx-experiments/releases) to verify the behaviour to ensure. It's a modified VB6-SMBX based on it's original source code and has been extended to simplify its usage during verification process. It also allows you to record GIF demos using the F11 key.