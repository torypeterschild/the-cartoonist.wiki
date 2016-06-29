### Next up

1. Clicking 'dog' or 'other' should take you directly to input page
2. Start generating different / original images
3. Allow user to switch image after caption is generated?
4. Resolve screencap issue
5. Make animation infinite

***

- Create glyphs for : and ;
- Save image with caption text
- Move logic to utilities.py

### Week 6
1. Work on image generation

### Week 7
1. Work on text generation

### bugs
***
- Maximum caption length bug
- Save image page should render exactly what was on cartoon.html (not recalculate tilt or change points of SVG path)
- Punctuation bug ("Hon" doesn't include "Hon,")
- Caps bug ("hon" doesn't include "Hon")

### Done

***

* Fix thicker letters in font
* Create template for view (remove svg from html file)
* Fix bug that searches for characters (instead of searching for whole words)
* Restructure files to meet Flask standards
* Render caption text on slant
* Deal with viewport of SVG so that extra white space is gone & caption looks good
* Print image and caption (render specific choices to template)
* Add randomness to caption tilt