`./NightPatch.sh : Patch macOS.`

I introduce a few NightPatch options.

`./NightPatch.sh [option]`

`-revert` : Revert using backup.

`-revert combo` : Revert using macOS Combo uptate. (works without backup.)

`-skipCheckSHA` : Skip checking SHA1 verification.

`-customBuild` : Set fake system build.

`-verbose` : verbose mode.

example)

`$ ./NightPatch.sh -revert combo -skipCheckSHA`

`$ ./NightPatch.sh -skipCheckSHA -customBuild -verbose`
`