This tutorial is based on [Pike's blog](https://pikeralpha.wordpress.com/2017/01/30/4398/).

Requires NightPatch Version 107 or later.

This tutorial requires bsdiff. So before doing this, you have to install bsdiff. Install [brew](https://brew.sh) and `$ brew install bsdiff`.

First, clone NightPatch-master.

`$ git clone https://github.com/pookjw/NightPatch`

`$ cd NightPatch`

Try this command.

`$ ./NightPatch.sh -make`

Then you can see CoreBrightness-patch on your Desktop. Open it with Hex Editor like [iHex (App Store)](https://itunes.apple.com/us/app/ihex-hex-editor/id909566003?mt=12) App.

If you opened it, find this value. (Hit cmd+F to find value quickly.)

0**9**00 0000 0**d**00 0000 0**6**00 0000 0**5**00 0000

0**6**00 0000 0**8**00 0000

Change 9, d, 6, 5, 6, 8 to 1, 1, 1, 1, 1, 1 like this.

0**1**00 0000 0**1**00 0000 0**1**00 0000 0**1**00 0000

0**1**00 0000 0**1**00 0000

Save modified file. Enter `done!`.

Done. Patch files were created on `patch/[BUILD].patch`, `sha/sha-[BUILD]_original.txt` and `sha/sha-[BUILD]_patched.txt`.

To patch, enter `$ ./NightPatch.sh` command.