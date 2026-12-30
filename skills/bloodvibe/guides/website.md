# Website

Read `calls` with this one.

There are two kinds. A **normal page** is an `.html` file on the board. A **blood-web website** is a project with Blood code. Is there a folder with such a project, use the second part.

## A normal page

Make it at `desktop`, and look at `phone` too: `show {"items": [{"path": "index.html", "sizes": ["phone", "desktop"]}]}`. Let the height of the page follow its content: give the `viewport` the height that the page needs. Links between pages are relative paths. No script runs on the board.

Advice, not rules:

- The first screen says what it is, for whom, and what to do next. A shop shows its food or work there, not a slogan.
- Build one section, look at it, then the next. Each section has one job, and its layout comes from what is in it: not three equal cards each time.
- One type scale, one set of spaces, few colours, in one stylesheet.
- Text at 16 px or more. Lines of up to about 70 characters. Buttons at 44 px or more on a phone.
- Facts, prices and hours only from the brief.

## A blood-web website

A blood-web website is a project folder whose pages are made by Blood code. The Blood code is the only source. The board shows the built pages as cards.

**Open.** `site_open`, with `name` when the folder has more than one. The first time a question appears on the board. Only the person can answer it: you cannot, and no tool does. Say that the question waits, then follow the website with `site_list`. After the yes the build takes about half a minute. `state` is `ask`, `building`, `ready`, `failed` (read `reason` and `missing`) or `closed` (the person said no, or it is not open).

**Look.** `artboard_inspect`, `artboard_tree`, `artboard_shot` and `export` work on these cards. They show the built page. Never edit a built file: the next build replaces it.

**Change.** `artboard_patch` accepts one `selector` with `text` or `style`, a group in `edits`, or a separate `order` list. Give the latest `revision` from inspection. A build proves source changes before writing. Read `answer`:

- `done`: made; `places` says where.
- `ask`: other places change. Nothing is written. Show the person `places`; only after their yes, repeat with those places as `seen` and the current revision.
- `refused`: nothing is written. `reason` says why.

Each group item has a distinct `selector` and either `text` or one `style` property. A grouped style needs an existing inline literal and a string value. A text item may name `placement`, its authored section ID without `#`, for a direct typed literal. An inherited-only local override is refused. `order` is a separate list of 2–200 unique authored IDs for matching sibling section calls, not arbitrary page rearrangement. It cannot be combined with `edits` or `seen`. Example: `order: ["pricing-secondary", "pricing-primary"]`. A group or reorder is one source step. `nudge`, `resize`, `visible`, `delete` and `artboard_duplicate` remain unavailable for websites.

**Undo and redo.** `artboard_undo` and `artboard_redo` act on the last step of the whole website, including the person's. Ask first when it was not yours. A stale revision or outside change is refused.

**Export.** `export {"format": "website", "site": "NAME"}` writes the website into a new folder of the project, for a web host.
