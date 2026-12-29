# Review

Build a page one section at a time, and look at each section before you start the next. A fault that you find now costs one edit. The same fault at the end is on every page.

After each section:

1. `artboard_shot` with the `selector` of the section, at `scale` 1 or 2.
2. Read the lists in the answer first. They are facts, not opinions:
   - `overflows`: `clipped` means that the text or element is cut by its own box or the box around it, `viewport` that it leaves the page.
   - `missingFonts`: the page asks for a font that is not installed, so you look at another one. Get it with `font_install`, then take the picture again before you judge the type.
   - `coveredText`: two texts lie on each other. Move one, unless the person wants that look.
   - `netFailures`: a file is missing or an address was blocked.
3. Look at the picture and answer these six questions:

| Question | A good answer |
|---|---|
| Spacing | Things that belong together are closer to each other than to the rest. Equal gaps are equal. |
| Type | A few sizes, each with one job. The most important words are the first that you see. |
| Contrast | Small text reads easily on what is behind it, also on a photo. |
| Alignment | Edges that look as if they share a line do share it. Check with the boxes of `artboard_inspect`. |
| Cut content | No word, letter or picture ends too early, and the longest real text fits too. |
| Repetition | Equal parts look equal, and no text, picture or layout comes back without a reason. |

4. Correct what is wrong, with `artboard_patch` for a small change, and take the picture again. Go on when the lists are empty, or when you can say why an entry is meant.

When all sections are done, take the whole page once at `scale` 0.5: here you see the rhythm, not the details.

The same fault on several pages is one correction, not many: `artboard_patch` with `find` and `to` changes a text, colour or font on all pages. See the guide `pages`.

Tell the person what you see and what you left as it is. Do not say that a page is good when you have not looked at it.

**Find out why.** Never guess from the HTML what was drawn. `artboard_inspect` with a `selector`, or with `x` and `y` in page pixels, gives box, styles and `file:line`. A whole page returns the first 40 elements without styles. `artboard_tree` is the outline of a page that you do not know. A cut answer has `truncated: true` and a `hint`. Boxes are in CSS pixels of the page, not of the board.
