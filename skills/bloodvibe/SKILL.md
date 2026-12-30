---
name: bloodvibe
description: Work on a BloodVibe board, a live infinite canvas of plain HTML, CSS and SVG pages that a person and several agents share. Use it to make, change, look at, undo and export visual work of any kind (UI screens, landing pages, slides, posters, diagrams, PDFs), through its MCP server or the `bloodvibe` command.
---

# BloodVibe

A board shows plain `.html` files as live cards, called artboards. Save a file and its card repaints. Your own tools (editor, shell, scripts, image tools) stay useful: the board only shows the files, takes pictures of them and coordinates the people and agents on it.

The program is still called `bloodvibe`, and so are its settings (`BLOODVIBE_URL` and so on).

No BloodVibe tools (`board_get`, `guide`)? If you read this at a web address, connect first, also when a `bloodvibe` command is there: https://bloodvibe.com/start.md. The person presses Allow once. The `bloodvibe` command is for a board on this computer.

## The loop

1. `board_get`: which cards are there. The person names a card by its code (`1A`).
2. Make or change a page: write the `.html` file, or `artboard_create`, or `artboard_patch` for a small change.
3. `artboard_shot`: look at it. Check `overflows`, `coveredText`, `missingFonts` and `netFailures` in the answer.
4. Not right? `artboard_undo` takes back your last `artboard_patch`.
5. The person wants a file? `export` writes PNG, JPG, PDF, a website folder or a video.

## Always

- Pass one `agent` name of your own. The person tags you with it.
- On a shared board run `agent_claim` before you edit and `agent_release` after. Never edit what another agent has claimed.
- No JavaScript runs in a page, and nothing is loaded from the web.
- Save one file, look, then start the next.

## Guides

Open the guide of your work and `calls`, both at once. That is enough for most work. Through MCP: `guide` with `topic`. As files:

| Topic | Read it when you |
|---|---|
| [calls](guides/calls.md) | start: the exact calls to make, look, change and export |
| [poster](guides/poster.md) | make a poster, a sign, a flyer or one picture |
| [post](guides/post.md) | make a social post, in one size or many, or with several slides |
| [video](guides/video.md) | make or change a video, a reel or a sound |
| [website](guides/website.md) | make a web page, or open, change or export a blood-web website |
| [document](guides/document.md) | make a menu, a document or slides |
| [campaign](guides/campaign.md) | make one idea in several formats, or change finished work everywhere |

The others answer one question each. Open one only when you have that question:

| Topic | Read it when you |
|---|---|
| [review](guides/review.md) | want to know if a page is good, or why something is wrong |
| [variations](guides/variations.md) | make other versions of a page to choose from |
| [pages](guides/pages.md) | change many pages at once, or want the rules of undo |
| [rendering](guides/rendering.md) | need to know what HTML and CSS can be drawn |
| [output](guides/output.md) | need more on fonts, pictures and PDF, or a PDF that the person approves on the board |
| [bloodshot](guides/bloodshot.md) | need captions, loudness, a check, a still, tracking or another command of Bloodshot |
| [board](guides/board.md) | place cards, notes, areas and arrows, or change board or project |
| [together](guides/together.md) | work with the person and other agents: selection, claims, tags, events |
| [shell](guides/shell.md) | have no MCP, or write a script |

`guide` with the name of a tool, such as `card_add`, gives every field that it takes. In a shell: `bloodvibe api card.add --fields`.

Two Blood programs that write pages for a board: [one price on a poster and a post](examples/one_price.blood), and [slides from plain text](examples/slides.blood).
