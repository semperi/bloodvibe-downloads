# Pages

An artboard is a standard `.html` file in the folder of the board. Saving it, or a CSS, SVG, image or font file that it uses, repaints it. No call is needed.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="canvas-viewport" content="1440x900">
  <link rel="stylesheet" href="./tokens.css">
</head>
<body>…</body>
</html>
```

The size is 1920x1080 unless the file names another in `canvas-viewport`. Sizes with a name: slide 1920x1080, hd 1280x720, desktop 1440x900, tablet 820x1180, phone 390x844, a2 1587x2245, a3 1123x1587, a4 794x1123, a5 559x794, a6 397x559, square 1080x1080.

**Make.** Write the file yourself, or `artboard_create` (`html` for a whole document, or `body` and `stylesheets`). `artboard_open` puts a file on the board. `artboard_duplicate` copies one for a variant, or makes many copies in one call with `copies` or `titles`. If a card is missing a few seconds after a save, do not save again: read `board_get`.

**Change.** Edit the file for anything big. For a small change use `artboard_patch`: it writes only the bytes that change. One call changes one element (`selector` with `text`, `style`, `nudge`, `resize`, `visible` or `delete`), or many:

```json
{"cardId": "1A", "edits": [
  {"selector": "h1", "text": "New title"},
  {"selector": ".cta", "style": {"background": "#111", "color": null}}
]}
```

`edits` is all or nothing: when one fails, the file stays as it was and the error says which one. They run in order, each on the result of the ones before, so delete an element after you changed those behind it. All are on one page. Pass `revision` to refuse the change when somebody else changed the file since you read it.

**Change many pages.** `find` looks for a `text`, a `color` or a `font` on all pages of the board, or on those in `cardIds`:

1. `{"find": {"color": "#c0392b"}}` changes nothing. It answers the matches of each page and the `revisions`.
2. The same call with `"to": "#1f6f5c"` and those `revisions` changes all of them, also in the stylesheets of the project that the pages use.

It is all or nothing: when one file changed since, no file is written and the error names the page. A text is exact and inside one element: `Old <b>name</b>` is not found as `Old name`. A fixed space (`&nbsp;`) counts as a space, and `to` replaces it too. A colour is found in every notation. With `cardIds` a shared stylesheet stays as it is and is listed under `notChanged`. The pages of a website are listed there too: `find` never changes them. Scripts and pictures are not looked through. Pages in the folder without a card, such as those behind a video, are only named, under `notOnBoard`: change them with `file_read` and `file_write`, then make the video again.

**Undo.** `artboard_undo` takes back your last `artboard_patch` of that page, and `artboard_redo` makes it again. One call with `edits` is one step. One call with `find` is one step of all its pages: leave out `cardId`, or name any of them. You undo only your own patches, never those of the person or of another agent. The answer has `changed`, `canUndo` and `canRedo`. `skipped: true` means that somebody wrote over that place later, so it stays.

Undo does not know files that you wrote yourself or with `file_write` and `artboard_create`. The steps are gone when the server restarts.
