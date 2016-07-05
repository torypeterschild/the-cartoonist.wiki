**Week of July 5**
***

- Clicking 'dog' or 'other' should take you directly to input page
- Start generating different / original images
- Allow user to switch image after caption is generated?
- Resolve screencap issue
- Make animation infinite
- figure out how to properly structure js files (main method?? Split up into multiple files?)
- complete hair
- fix bug where eyes are sometimes below face
- fix caption overlap bug
- fix caption length bug
- add other shapes?
- animate hair?
- square face?
- file of SVG paths to choose from? (Clean up paths? Make into objects? Json objects?)
- get some more shapes from original cartoons, simplify paths, add noise
- make eyelashes curves sometimes
- Create glyphs for : and ;
- Save image with caption text
- Move logic to utilities.py
- Reorganize assets

**Next**
***
- generate original text

**Bugs**
***
- Maximum caption length bug
- Save image page should render exactly what was on cartoon.html (not recalculate tilt or change points of SVG path)
- Punctuation bug ("Hon" doesn't include "Hon,")
- Caps bug ("hon" doesn't include "Hon")
- Caption overlap bug
- Eyes appearing below face

**Done**
***

* Fix thicker letters in font
* Create template for view (remove svg from html file)
* Fix bug that searches for characters (instead of searching for whole words)
* Restructure files to meet Flask standards
* Render caption text on slant
* Deal with viewport of SVG so that extra white space is gone & caption looks good
* Print image and caption (render specific choices to template)
* Add randomness to caption tilt