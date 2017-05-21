`./NightPatch.sh : Patch macOS.`

I introduce a few NightPatch options.

`./NightPatch.sh [option]`

`-revert` : Revert using backup.

`-revert combo` : Revert using macOS Combo uptate. (works without backup)

`-skipCheckSHA` : Skip checking SHA1 verification.

`-customBuild` : Set fake system build.

`-verbose` : verbose mode.

`-make` : Create patch file.

example)

`$ ./NightPatch.sh -revert combo -customBuild`

`$ ./NightPatch.sh -skipCheckSHA -verbose`