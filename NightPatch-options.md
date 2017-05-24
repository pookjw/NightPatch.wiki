`./NightPatch.sh` : Patch macOS.

I introduce a few NightPatch options.

`./NightPatch.sh [option]`

`-help` : Show this message.

`-patch` : Enable Night Shift on your macOS.

`-revert` : Revert macOS using backup.

`-revert combo` : Revert macOS using macOS Combo uptate. (works without backup)

`-make` : Create patch file.

`-skipCheckSHA` : Skip checking SHA1 verification.

`-skipCheckSystem` : Skip checking system (macOS version, SIP).

`-customBuild` : Set fake system build.

`-verbose` : verbose mode.

example)

`$ ./NightPatch.sh -patch -skipCheckSHA -verbose`

`$ ./NightPatch.sh -revert combo`

`$ ./NightPatch.sh -make -verbose`