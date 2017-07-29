# Welcome to the Graph-Ish Novel project's source code conventions
Please adhere to these conventions when making changes, as push/branch-pull requests will be denied unless they are adhered to. Something something consistency. Don't take it too hard, I appreciate any help, but I'm trying to at least have a modicum of professionalism.

## Naming Conventions
Rule -1: Under no circumstances is ǝsɐɔ‾ʇɐq acceptable

### Source File Names
File names, other than main.cpp for its reverent status, should be in UpperCamelCase.

#### Rules
0. No spaces, dashes, or underscores between words
1. The first letter of every word must be uppercase
2. All other letters must be lowercase
3. When using an acronym, treat is as one word and follow the above rules

#### Examples
* `Event.cpp`
* `GinManager.h`
* `HeyLookAnotherExample.cpp`

### Testing File Names
Your testing files won't necessarily be accepted, but if they are, they must start with `tst_(xyz)_`, have an identifier in UpperCamelCase (see above), and if part of a series, end with `_XXXX` matching its position in the series.

#### Rules
0. Only acceptable files are driver, other GIN object files, and images
1. Provide source and permission of use or open copyright for all images, *I will check them*. I may not have a mastery of copyright, but I know to be wary of it
2. For clarity's sake, all files used for testing must begin with `tst_`
3. Following that, the object must have the following snippet to match its type:
* `chr_` : character
* `drc_` : directory
* `drv_` : driver
* `evt_` : event
* `img_` : image
* `lct_` : location
* `mnu_` : menu
* `scn_` : scene
4. Following that, the file must be given an identifier in UpperCamelCase (see Source File Names) describing what it is. Directory files' identifiers must describe the test project it is associated with
5. If the object is part of a series, following that there must be `_XXXX`, replacing XXXX with the position in the series, with leading zeroes (0) until 4 digits
6. Driver files must end in `.gnd` or `.gind`, and all other files (excluding image files) must end in `.gnf` or `.ginf`

#### Examples
* `tst_chr_MainChar.gnf`
* `tst_drv_TestProject.gnd`
* `tst_scn_ReallyLongScene_0042.gnf`
* `tst_img_MainCharacterHappy.png`

### Variable, Function, and Class Member Names
Variable names must start with `m_` and be in lower_snake_case; class member variables must start with `m_`, all others must not. Function names must be in UpperCamelCase. All names must be descriptive.

#### Rules
Member Variables
0. All member variable names must start with `m_` to denote class membership

Variables
0. Words must be separated by underscores (_)
1. All letters must be lowercase
2. Variable names must be nouns. Complex nouns (ie. nouns with associated adjectives) also work
3. Names must be as descriptive as possible without going overboard
4. If making a variable based off of another variable, use the same name with a preceding or following type or use identifier

Functions
0. No spaces, dashes, or underscores between words
1. The first letter of every word must be uppercase
2. All other letters must be lowercase
3. When using an acronym, treat is as one word and follow the above rules
4. Function names must be verbs or commands (ie. verb followed by indirect object)

#### Examples
* `m_char_prefixes`
* `m_char_prefixes_regex`
* Run()
* LoadFile()