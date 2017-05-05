This tutorial is based on [Pike's blog](https://pikeralpha.wordpress.com/2017/01/30/4398/).

This tutorial requires bsdiff. So before doing this, you have to install bsdiff. Install [brew](https://brew.sh) and `$ brew install bsdiff`.

First, clone NightPatch-master.

`$ git clone https://github.com/pookjw/NightPatch` 

And Copy your CoreBrightness file to Desktop by this command.

`$ cp /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness ~/Desktop/CoreBrightness-patch`

Then you can see CoreBrightness-patch on your Desktop. Open it with Hex Editor like [iHex (App Store)](https://itunes.apple.com/us/app/ihex-hex-editor/id909566003?mt=12) App.

If you opened it, find this value. (Hit cmd+F to find value quickly.)

0**9**00 0000 0**d**00 0000 0**6**00 0000 0**5**00 0000

0**6**00 0000 0**8**00 0000

Change 9, d, 6, 5, 6, 8 to 1, 1, 1, 1, 1, 1 like this.

0**1**00 0000 0**1**00 0000 0**1**00 0000 0**1**00 0000

0**1**00 0000 0**1**00 0000

And save file. Copy edited file to System.

`$ sudo mv ~/Desktop/CoreBrightness-patch /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

Codesign file.

`$ sudo codesign -f -s - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

`$ sudo codesign -f -s - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness-patch`

Create patch file on Desktop.

`$ bsdiff /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness-patch ~/Desktop/$(sw_vers -buildVersion).patch`

`$ sudo rm /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness-patch`

You can find new patch file on Desktop named BUILD.patch. If your macOS build is 16F71b, file name is 16F71b.patch. Move it to `NightPatch-master/patch` folder.

It’s time to record SHA1 value. NightPatch checks SHA1 value of CoreBrightness for preventing patch error. But this is optional because you can skip SHA1 verification process when you patch using `./NightPatch -skipCheckSHA` command.

Try this command.

`$ sudo codesign -f -s - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

`$ shasum /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

Then you can see SHA1. Save it as `NightPatch-master/sha/sha-BUILD_original.txt`.

example) If my macOS build is 16F71b, save as `NightPatch-master/sha/sha-16F71b_original.txt`

And patch CoreBrightness without SHA1 verification.

`$ ./NightPatch.sh -skipCheckSHA`

Record SHA1 of patched CoreBrightness.

`$ shasum /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

Save SHA1 to `NightPatch-master/sha/sha-BUILD_patch.txt`.

Revert CoreBrightness.

`$ ./NightPatch.sh -revert`

Done.