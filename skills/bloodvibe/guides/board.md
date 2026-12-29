# Board

**Names.** A tool takes a card by the code on its face (`1A`), its file name (`02-landing.html`) or its id. A name that matches nothing returns the list of cards that are there. Areas are named spaces, such as `Intro`.

**Read.** `board_get` returns cards, arrows (`edges`), areas and your open tags. `artboard_list` returns the pages of the folder, also those that are not on the board.

**Place.** Leave `x` and `y` out and a free place is found. `in` puts a card into an area. `after` puts it to the right of a card, with an arrow.

- `show`: files side by side on one sheet, for the person to look at. `sizes: ["phone", "desktop"]` shows one page in several sizes.
- `draw`: shapes, notes and arrows in one call, for an outline or a flow.
- `card_add`, `card_update`: one card (artboard, image, file, note, idea, shape, ink, text or area). A `file` card plays a video or a sound, or turns a 3D model (`.glb`).
- `website_shot`: a picture of a public website on a card. With the `cardId` of that card it takes the picture again.
- `video_parts`, `video_open`, `video_change`, `video_undo`, `video_part`: change a video, a post or a sound. Read `video` first.
- `connect`, `disconnect`: an arrow. `disconnect` takes the id of the edge.

**Delete.** `card_delete` never deletes the file. Keep its answer: `board_restore` with those `cards` and `edges` puts them back. A page that you removed stays away until `artboard_open`, `card_add` or `board_restore` puts it back.

**Several boards.** You stay on the board that was in front at your first call. `boards_list` shows the open ones, `board_use` takes you to another. Go only when you are asked to. `projects_list` and `project_create` are for projects inside one board: pass `project` to work on one.

**Files on a server elsewhere.** `file_read` and `file_write` reach the project folder when you cannot (`encoding: "base64"` for a small picture or font). For a photo, film or sound on your computer, `file_upload` answers a link: `curl -T kitchen.jpg 'LINK'` sends the file. When an answer of `export` has `url`, that link downloads the file, for one day and without a password: give it to the person.
