# Menu, document, slides

Read `calls` with this one. Together they are enough. Advice, not rules.

**Pages.** One `.html` file for each page, with names in order: `menu-1.html`, `menu-2.html`. Paper is `a4`, `a5` and so on, slides are `slide`. Put type, colours and spacing into one stylesheet that all pages link.

**One PDF.** `export {"format": "pdf", "cardIds": ["1A", "1B", "1C"], "out": "export/menu.pdf"}` puts them in this order. Text stays selectable and links work. For a small file to send: `"compression": "share"`.

**What often helps.**

- **The text decides the layout.** Count it before you choose columns. When it does not fit, use another page. Do not make the type smaller than 13 px on A4, or 24 px on a slide.
- **A menu** is searched, not read. Names lead, prices are easy to find and stand near their dish, and groups have clear titles. Prices in one column line up on their last digit (`font-variant-numeric: tabular-nums`).
- **A slide** makes one point, and its title says it. A person in the last row has to read it.
- **The same thing is in the same place** on each page: title, margins, page number.
- Leave a margin of 45 px or more on A4. Printers cut into less.
- All facts come from the brief. List what is missing. Do not fill it with invented words.

**Look** at each page at `scale` 1 and read the text against the brief: every name, price and sign. Then look at all pages small, next to each other.
