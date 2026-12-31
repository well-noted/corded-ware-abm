# Changelog

## Citation update

- Version 1.0.0 passed CoMSES Net peer review. The citation now gives its DOI, 10.25937/ha6f-hm05.

## 1.0.0, revision 1 (tag `v1.0.0-rev1`)

- Fixed: the first-year death rate (0.15) never applied, because a person's age is raised before the death check, so newborns died at 0.05. It now applies. Every result was rerun; numbers changed, and no claim changed from pass to fail or from fail to pass.

- Added `ODD.md`, a full model description following the ODD protocol.

- Every procedure and variable in the code is now commented.

- The Info tab now states the death rates' first-year value, the effect of low renown on children's survival, who can contest whom, and which score the wealth plot uses.

- Corrected data license notes and removed references to files that are not in this repository.

## 1.0.0 (tag `v1.0.0`)

- First public release of Corded Ware households, graves and patrilines.
