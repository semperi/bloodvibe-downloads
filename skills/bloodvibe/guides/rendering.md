# Rendering

Pages are drawn by an HTML, CSS and SVG engine of its own, which aims at what Chrome draws. If a design has to match Chrome pixel for pixel, check it in Chrome.

**Does not work**

- JavaScript. Make charts as inline SVG, or as a picture before.
- Web addresses (`http(s)://`). Save pictures, CSS and fonts next to the page. Blocked ones are in `netFailures`.
- `<canvas>`, `<video>`, WebGL and AVIF pictures. Animations show the state they end in.

**Works**

- Layout: flexbox, grid with `subgrid`, tables, floats and `shape-outside`, columns, vertical writing, `position: sticky`, anchor positioning.
- CSS: container queries, nesting, `:has()`, `@layer`, `@scope`, `@property`, custom properties, `clamp()`, trigonometry, `if()`, `sibling-index()`.
- Colour and effects: `oklch()`, `color-mix()`, relative colours, `light-dark()`, every gradient, `backdrop-filter`, `filter`, `mix-blend-mode`, `mask`, `clip-path` with `shape()`, `corner-shape`, `border-image`, shadows, 2D and 3D `transform`, `offset-path`.
- Text: `text-wrap: balance`, `line-clamp`, `initial-letter`, hyphenation, `background-clip: text`, variable fonts, `@font-face`, every script and emoji, counters, `<ruby>`.
- Pictures: PNG, JPEG, WebP, GIF, BMP, ICO, and SVG inline or linked, with CSS, `<filter>`, `<mask>`, `<pattern>`, `textPath`, markers and `<foreignObject>`.
- Frames: `<iframe>`, `<object>` and `<embed>` show `srcdoc` and `.html`, `.svg` and picture files from the folder of the board. Inspect the framed file itself.
- Formulas: MathML, or what KaTeX makes, with its CSS and fonts in the folder. Brackets and roots grow in a font with a `MATH` table, such as STIX Two Math.

For aurora, mesh or grain backgrounds use gradients, `filter: blur()` and SVG `feTurbulence`.
