# The calls

What most work needs, with the exact fields. You need no other tool help for these.

Call the tools of your tool list directly, such as `artboard_create` and `export`. All other tools go through `run_tool`, as shown below.

**Make a page.** `agent` is the name of your app, such as `Claude` or `Codex`. `html` is a whole document. Pictures and stylesheets are paths relative to the page.

```json
artboard_create {"agent": "YOUR_NAME", "path": "poster.html", "title": "Poster", "viewport": "a2", "html": "<!doctype html>…"}
```

`viewport` is a name or `[width, height]`: slide 1920x1080, desktop 1440x900, tablet 820x1180, phone 390x844, square 1080x1080, a2 1587x2245, a3 1123x1587, a4 794x1123, a5 559x794, a6 397x559. When you can write files yourself, save the `.html` with `<meta name="canvas-viewport" content="1587x2245">` in the project folder: it comes to the board alone. Do not add a card for it.

A new page lands in the next free place of the row. Leave `after` out for versions and sets: it draws an arrow, and a second page goes below the first.

**See a photo first.** `run_tool {"name": "file_read", "arguments": {"path": "photos/dish.jpg"}}` shows it and gives its `width` and `height`. A folder gives the list of its files: `"path": "."` is the project folder, with its whole path.

**Look.** `artboard_shot {"cardId": "1A", "scale": 0.5}`, and with `"selector": ".menu", "scale": 2` for a detail. Five lists or fields say what is wrong:

- `overflows`: text or an element is cut, or leaves the page. With `kind` `margin` a line is too wide for its block and goes into the space at the edge.
- `coveredText`: two texts lie on each other. Repair it before you say that you are done, unless the person wants that look. It does not see a picture or a shape on a text: look for that in the picture.
- `missingFonts`: another font is drawn. Install it, or choose one that is there.
- `netFailures`: a file is missing, or a web address was blocked.
- `warning`: the page has scripts, and they were not run.

**Change.** One call, one undo step, all or nothing:

```json
artboard_patch {"cardId": "1A", "edits": [{"selector": "h1", "text": "New title"}, {"selector": ".price", "style": {"color": "#111"}}]}
```

A selector changes the first element that fits. `alsoMatching` in the answer names the others: put each into `edits`.

`artboard_undo {"cardId": "1A"}` takes it back. The same text, colour or font on many pages: `{"find": {"text": "12.50"}}` shows the matches, and the same with `"to": "13.50"` and the `revisions` of that answer changes them.

**Show it in the chat.** `chat_view {"cardIds": ["1A", "1B"], "choose": true, "selected": "1B"}` shows 1-4 cards as pictures in the chat, and the person selects one there. While you make versions, name them before they exist: `"drawing": ["B · Dishes first"]`, and give the card exactly that title. Call it when you begin versions and when they are ready, not after each change. If your app has a browser beside the chat, open the link of the board there too, once.

**Fonts.** Choose one for this work, not the first that comes to mind. `run_tool {"name": "fonts_list", "arguments": {"query": "PART OF A NAME"}}` says what is there. `run_tool {"name": "font_install", "arguments": {"family": "NAME", "weights": [400, 700]}}` gets a Google font and returns the `<link>` for a page in the project folder. A page in a subfolder needs `../` before the path.

**Write files.** Only when the person asked for a file:

```json
export {"format": "pdf", "cardIds": ["1A"], "out": "export/poster.pdf"}
```

`format` is `png` or `jpg` (with `scale`, 2 is twice the size), `pdf`, `website` or `video`. The answer says where the files are.

**A shared board.** `run_tool {"name": "agent_claim", "arguments": {"targetId": "1A"}}` before you change a page that is already there, and `agent_release` after. A page that you have just made needs none.
