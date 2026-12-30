# Fonts, pictures, PDF and other files

**Fonts.** `fonts_list` lists the fonts of the system and those installed on the board. `font_install` downloads a Google Font, with Latin and Cyrillic, into the project folder and returns a `<link>` tag to paste. A link to Google Fonts itself is not loaded.

**Pictures.** Save them in the folder of the board and use a relative path. Pictures that the person pastes or drops are cards, and their files are in `images/`. HEIC, AVIF and TIFF do not show inside a page: convert them to PNG or JPEG.

**PDF.** `export` with `format: "pdf"` writes one page for each artboard, in deck order or as `cardIds` says. Text stays selectable and links stay clickable. `filter`, `backdrop-filter`, blurred shadows, `feTurbulence` and colour emoji become pixels. `compression`:

- `original` (default): JPEG files as they are, other photos as JPEG at quality 90.
- `lossless`: every pixel exact. Larger when photos are PNG or WebP.
- `share`: photos scaled down to 2880x1620 at most, JPEG at quality 86.

**Pictures of pages.** `export` with `format: "png"` or `"jpg"` writes one file for each page, into `export/` or the folder `out`. `scale` 2 is twice the size, 4 the most. JPG is at quality 90. SVG is not possible. `artboard_shot` is only for looking: it writes nothing.

**A PDF that stays on the board.** `job_start` with `kind: "pdf"` asks the person first. A card with No and Yes appears beside the last page. Only the person can answer it, on the board. You cannot, and no tool does. Say that the card waits, then follow the job with `job_get` or `events_wait`. After a yes the PDF is made in `export/` and shows on the same card. If a page changes before the yes, the card asks again. Prepare a job only when the person asks for it. `preview: true` returns the plan and saves nothing. `key` stops a second job for the same request. `job_stop` stops a job. A job that works when the program ends starts again when the board opens.

**A board on another computer.** The answer of `export` then has `url`: a link that downloads the file for one day, a folder as a ZIP file. Give the person this link, not the path. For a normal page as files, make it in a folder of its own: `file_read` of that folder answers `url`, a ZIP file of the page, its stylesheet and its pictures.

Do not edit or commit `.canvas-data/thumbs/`.
