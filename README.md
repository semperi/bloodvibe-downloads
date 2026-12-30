[![BloodVibe: a red and white dotted camera next to the name BloodVibe](cover.jpg)](https://bloodvibe.com)

# BloodVibe: a vibe design app for Mac, written in Blood

Ask your coding agent for a website, a poster or slides, and watch it arrive on your board. Your boards open in their own window. Every design is a file in a folder on your Mac.

**[Download for Mac](https://github.com/semperi/bloodvibe-downloads/releases/latest)** · [Use it in the browser](https://bloodvibe.com)

Works with Claude Code and Codex. Needs a Mac with an Apple chip and macOS 15 or later.

## Install

1. Download the zip file and open it.
2. Move BloodVibe to Applications, then open it.
3. Press "Copy for any agent" and paste the text into your coding agent.

The app is signed by fleksa GmbH and checked by Apple. `SHA256SUMS` lets you check the zip.

## Written in Blood

BloodVibe is written in [Blood](https://github.com/anomalyco/blood). It grew out of [Napkin Canvas](https://github.com/rassul-red/napkin-canvas) and makes films with [Bloodshot](https://github.com/anomalyco/bloodshot). Thank you to the people who make them.

[`film/film.blood`](film/film.blood) is the source of our launch film. It is a Bloodshot scene and does not build alone: it needs the Bloodshot source, two fonts and two pictures that are not in this repo.

[`film/aperture.blood`](film/aperture.blood) is a second Bloodshot scene, a 3D camera. It needs the Bloodshot source too.

## Skill for your coding agent

[`skills/bloodvibe`](skills/bloodvibe/SKILL.md) tells an agent how to work on a BloodVibe board. It has 16 guides, the same ones as on [bloodvibe.com](https://bloodvibe.com/SKILL.md).

Two small Blood programs in [`examples`](skills/bloodvibe/examples) make pages for a board. They need Blood 0.0.25. Run them in that folder, with the folder of your board:

```sh
blood run one_price.blood -- ~/my-board '$14.50'
blood run slides.blood -- ~/my-board < talk.txt
```

The first writes a poster and a post with the same price. The second makes one slide from each block of text.

© 2026 Nuxa, Inc.
