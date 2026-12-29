# Video and reel

A card shows the finished file. Its Bloodshot project (`.json`) is the source. The tools below are run with `run_tool`: `{"name": "video_read", "arguments": {"cardId": "1A"}}`. Captions, loudness, checks and other commands of Bloodshot: guide `bloodshot`.

**On the board.** The card shows the finished file. Its Bloodshot project is the source.
1. `video_open` gives a card a project, or puts a project on the board. Do this for each format.
2. `video_read` returns the revision, the clips and the shared parts.
3. `video_change` with the `source` of a part changes every format on the board that uses it. Name the formats in `cards` and in `kept` to the person.
4. `video_part` with `own: true` makes an exception, and with `own: false` ends it.
5. A note can have a `pin` with the tag `shared part`: the person chose that part on the card `artboardId`. `file` is the part to change. Without other words from the person, change that file: it reaches every format that links to it. "Only here" needs `video_part` first.
6. After a change, start your answer with one line `✓ Changed the price in 3 formats`, with the real part and number. The board shows this line as done. Then say on a new line what each format shows now. Write the line only when `video_change` or `video_part` succeeded.
7. `video_undo` takes the last change back. `export` with `format: "video"` writes a copy in `export/`, only when the person asks for it. When it must make the file first, `job_list` shows it as a job of the kind `video`, and `job_stop` ends it. It also ends when your connection closes.

**Look at the result.**
- Watch a film in real time and listen to the end. A good first picture can hide a film that does not play or a sound that stops early.
- Check each cut and the last frame after all text has come in.

**Limits of Bloodshot.** Use even numbers for pixel sizes and positions. A child project must last as long as its longest use. At most 64 layers at the same time on Metal. An existing output file is not overwritten: use a new name. Two H.264 exports can differ in pixels: name the codec (`--codec h264`) and keep the original file.

**Long jobs.** Write to a temporary name and move the file when it is complete. Save the hash of inputs and result before you report success. Start an interrupted film again from the beginning.
