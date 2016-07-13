**Week of July 11**
***

- Make homepage
- Work on animation
- Add styles of hair
- fix caption overlap bug
- Work on drawing different shapes / perfecting shapes
- Eyebrows
- Mouth
- Ears
- Cheeks
- Nose
- Create glyphs for : and ;
- Save image with caption text / work on module for saving to filesystem
- Resolve screencap issue
- Reorganize assets

**Next**
***
- generate original text

**Bugs**
***
- Save image page should render exactly what was on cartoon.html (not recalculate tilt or change points of SVG path)
- Punctuation bug ("Hon" doesn't include "Hon,")
- Caps bug ("hon" doesn't include "Hon")
- Caption overlap bug
- Eyes sometimes appear a little too far to the right (need to adjust the translation of both eyes)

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
* Clicking 'dog' or 'other' should take you directly to input page
* Start generating different / original images
* figure out how to properly structure js files (main method?? Split up into multiple files?)
* Maximum caption length bug
* fix bug where eyes are sometimes below face
* file of SVG paths to choose from? (Clean up paths? Make into objects? Json objects?)
* Move logic to utilities.py
* Clean up functions for different face shapes and create function to call them randomly
* Hair
* Fix eyes, pupils
* Eyelashes