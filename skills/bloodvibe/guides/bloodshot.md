# Every command of Bloodshot

The tool is `bloodshot_run` (shell: `bloodvibe api bloodshot.run`). It takes `command`, `arguments` (a list, one word each) and `input`. Without a command it lists what the installed program has. Paths are absolute or start at the project folder. This guide is for Bloodshot 0.1.1.

```json
{"command": "captions", "arguments": ["film.json", "--input", "@input", "--emit-ops"], "input": "1\n00:00:00,500 --> 00:00:02,000\nHello\n"}
```

## Before you use it

- **To change a video of a card, use `video_change`.** It keeps undo and makes the new file. Commands that plan a change answer with `ops`: pass them there. `apply` is refused for a project of a card.
- **The answer:** `ok`, `exit`, `answer` (the JSON of Bloodshot) or `text`, `errors`, `files` (the new files) and `job`. With `ok` false, `answer` or `errors` says what to change. No file is kept then, except the pictures of `qa`.
- **New files only.** A name that exists is refused, so `--replace` has no use. The folder must exist. Show a file with `show` or `card_add`.
- **`input`** is a text or JSON. The command gets it as a file where an argument is `@input`, and also on its standard input (`-`).
- **Commands that write or take long are jobs:** `job_stop` ends them. The limits are 20 minutes, 4 GB of new files, 3 commands at the same time and one that writes. The other commands get 2 minutes.
- **A closed box:** no network, no file outside the project folder, nothing hidden (a name that starts with a dot).
- **Refused:** `freeze` and `import-take` (Baku), `performance studio` (a web server), `performance godot-check` (Godot), `--viewer` (node), and each project with a source of the type `take` or `stream_plate`.
- **The codec of `render`:** without `--codec` you get `h264`. `h264` and `hevc` work for every project. The encoders of macOS (`prores`, `--transparent`, `--draft`, `--video-mbps`, `--max-bytes`) work here only when a film plays in the project. With text, shapes or pictures alone they say "Cannot Encode" or "requires hardware support". `--codec h264_videotoolbox` and `--codec hevc_videotoolbox` fail here.

TIME is a frame (`f42` or `42`), a time (`1.5s`) or a marker. `--to` is not included. ID is the id of a clip in the project. `[ ]` can be left out.

## Project commands

- `schema [--index]`: the format of a project and the recipes for `ops`. Read it before you write a project.
- `probe FILE`: the facts of a video or sound. Call it as `project probe`: a bare `probe` is the file command.
- `sample PROJECT --clip ID [--inside ID] [--from TIME] [--to TIME] [--step N] [--picture N] [--uv U V] [--events] [--event-id ID] [--event-kind KIND]`: which source picture each frame shows.
- `conform FILE.mkv (--grid RATE | --preserve-pts) -o NEW.mov`: FFV1 to ProRes. Takes FFV1 only.
- `fonts [--search WORDS] [--limit N] [--include-unavailable]`: the exact names of installed fonts.
- `stabilize PROJECT --clip ID --roi X,Y,W,H --holdout X,Y,W,H [--sigma-ms N] [--max-zoom F] [--verify FILE] [--verify-mode original|stabilized] [--emit-ops]`: does not work in the installed Bloodshot 0.1.1. After it checks the areas it looks for its own file `scripts/bloodshot`, which is not there ("No such file or directory"). Do not try again and do not make that file.
- `camera --track FILE --corners X0 Y0 X1 Y1 X2 Y2 X3 Y3 --size-mm W H --focal-px F [--principal-px X Y] [--from N] [--to N]`: the way of the camera from a `track` file.
- `audio-keys FILE [--rate RATE] [--from TIME] [--to TIME] [--at FRAME] [--range QUIET LOUD] [--tag-range] [--attack-ms N] [--release-ms N] [--sensitivity F] [--error F] [--limit N]`: keyframes that follow a sound.
- `captions PROJECT --input FILE [--plate ID] [--prefix NAME] [--track N] [--rect X Y W H] [--size PT] [--active-color COLOR] [--clip-to-cut] [--update] [--emit-ops]`: captions from an SRT or from words with times.
- `svg PROJECT --input FILE.svg [--at TIME] [--duration N] [--track N] [--prefix NAME] [--scale F] [--offset X Y] [--emit-ops]`: a drawing as layers. Colors need six digits (`#ff0000`).
- `place PROJECT --input TITLE.json --prefix NAME [--at TIME] [--from TIME] [--to TIME] [--track N] [--transform JSON] [--blend MODE] [--opacity F] [--isolate] [--emit-ops]`: a title project as layers.
- `occlude PROJECT --plate ID --target ID --seed X Y W H [--protect-letters] [--emit-ops]`: a title behind a thing in the picture.
- `holdout PROJECT --plate ID --target ID --samples JSON --lut NEW.cube [--emit-ops]`: a moving person before artwork. Samples: `{"foreground":[{"at":0,"rect":[x,y,w,h]}],"background":[…],"effects":[]}`.
- `package PROJECT -o NEWFOLDER [--base REVISION] [--max-bytes N] [--dry-run]`: a project with all its files in one folder.
- `verify-package FOLDER`: checks such a folder.
- `loudness PROJECT [--from TIME] [--to TIME] [--target LUFS] [--ceiling DBTP] [--master-out NEW.wav] [--emit-ops]`: how loud it is, and what to change.
- `match PROJECT --reference OTHER.json --pairs JSON [--clip ID] [--emit-ops]`: the light and color of one shot for another. Pairs, 1 to 8 with different frames: `[{"reference":{"at":0,"roi":[x,y,w,h]},"target":{"at":0,"roi":[x,y,w,h]}}]`. `neutral` in place of `roi` is for the white balance, `"holdout":true` marks a pair that only checks. An area needs more than 2048 pixels and light and dark parts.
- `qualify PROJECT --clip ID --at TIME --sample X Y W H [--exclude X Y W H] [--target SPEC] [--emit-ops]`: a change of one color only.
- `landmarks FILE [--rate RATE] [--from TIME] [--to TIME] [--silence-dbfs N] [--min-silence-ms N] [--min-gap-ms N] [--limit N]`: cuts, silence, peaks and beats.
- `init FILE… -o NEW.json [--rate RATE] [--size WxH] [--still-frames N] [--bin-only] [--picture-clock] [--include-tail]`: a new project. For a card, use `video_open` with `files`.
- `import-take TAKE -o NEW.json`: refused, it opens a take of Baku.
- `freeze PROJECT -o NEW.json`: refused, it uses Baku.
- `inspect PROJECT [--at TIME] [--pictures] [--compact] [--hash]`: the timeline, or what lies at one frame.
- `follow PROJECT (--plate ID --track FILE | --clip ID) [--inside ID] [--uv U V] [--point X Y] [--target X Y] [--auto-target] --zoom F [--smooth N] [--group ID] [--cover] [--replace] [--emit-ops]`: a close-up that follows a thing. `--zoom` is 1 to 32. `--cover` goes without it, and `--replace` keeps the zoom from before.
- `clone PROJECT --plate ID --track FILE (--box X Y W H | --corners X0 Y0 X1 Y1 X2 Y2 X3 Y3) (--offset X Y | --sample X Y | --suggest) [--id ID] [--mask-size W H] [--margin L T R B] [--feather F] [--radius F] [--smooth N] [--loss error|hide|hold] [--min-confidence F] [--from TIME] [--to TIME] [--emit-ops]`: removes a thing from a shot.
- `nest PROJECT --clip ID --child NEW.json [--cover] [--emit-ops]`: a clip as a project of its own.
- `scopes PROJECT --at TIME [--roi X Y W H] [--histogram] [--display] [--transparent] [--engine metal|linear] [--base REVISION]`: light, color and contrast of one frame.
- `measure (PROJECT | --text JSON)`: how wide text is and whether it is cut off. Call it as `project measure`: a bare `measure` is the file command.
- `fit-text JSON`: the size at which a text fits: `{"source":{"type":"text","text":"Hello","size":80},"box":[X,Y,W,H],"min_size":10}`.
- `validate PROJECT [--preflight]`: finds faults in a project. `--preflight` also asks the picture engine.
- `apply PROJECT --ops JSON (-o NEW.json | --dry-run) [--base REVISION] [--with-undo] [--compact] [--preflight] [--engine ENGINE]`: `ops` into a new project.
- `diff BEFORE.json AFTER.json [--compact] [--frame-hashes]`: what differs, and in which frames.
- `still PROJECT --at TIME -o NEW.png [--engine ENGINE] [--transparent | --proof-bg COLOR] [--quality N] [--base REVISION] [--hash]`: one picture. `.exr` needs `--engine linear`, see `render`.
- `preview PROJECT`: many pictures in one call. `input` is a list of requests, done in this order: `[{"at":"f10","out":"a.png"},{"ops":[…],"base":"REVISION","at":"f10","out":"b.png"}]`. Others: `save` (a new project), `crop`, `scopes`, `inspect`, `frames`.
- `render PROJECT -o NEW.mp4 [--from TIME] [--to TIME] [--engine auto|metal|ffmpeg|linear] [--codec h264|hevc|prores|exr] [--quality N] [--video-mbps F | --max-bytes N] [--audio-kbps 96|128|256] [--keyframes N] [--no-audio] [--draft] [--frame-hashes] [--transparent | --proof-bg COLOR] [--base REVISION] [--hash]`: the film, as `.mp4` or `.mov`. For the film of a card, use `export` with `format: "video"`.
  - `prores` and `--transparent` need `.mov`. `--transparent` takes `prores` only (`exr` with `linear`).
  - `--draft` and `--video-mbps` go without `--codec`. `--max-bytes` goes without it or with `hevc`, and `--audio-kbps` needs both `--codec hevc` and `--max-bytes`. None of them goes with `--quality`, `--transparent` or `--engine ffmpeg`, apart from `--draft` with `--quality`.
  - `--engine linear` takes 10-bit HEVC films with Rec.709 tags and EXR pictures, each as large as the project, and no text or shapes. It writes `prores`, or with `--codec exr` a new folder of pictures.
  - A clip with a speed `ramp` and `"sound":"varispeed"` has the fault of `stabilize`: `render` and `loudness` say "varispeed: audio processing failed". Use `--no-audio`, or `"audio":false` on the clip and no `sound` in the `ramp`.
  - Sound alone is not possible with `render`. `loudness PROJECT --master-out NEW.wav` writes the sound of the whole project, set to the `--target` loudness. For a card with sounds only, `export` with `format: "video"` gives an `.m4a`.

## File commands

Each one tells its own fields: pass `--help` as its argument.

- `qa`: flashes, faults of the picture and of the sound. `exit` 1 can be a verdict: read the answer. New pictures: `--seam-out`, `--spec-out`, `--seam-wave-out`.
- `image`: `crop`, `grid`, `probe`, `exr2png` and `deflicker`, for example `image crop` with `["a.png", "--rect", "0,0,200,100", "--out", "b.png"]`.
- `sheet`: many pictures or a film as one picture, for example `["--in", "film.mp4", "--count", "8", "--labels", "--out", "sheet.png"]`.
- `measure`: compares a picture with its model: `compare`, `grid`, `probe`, `solve-color`, `relight-diff`, `aov-sheet`, `audit`, `fit` and `contour`.
- `track`: follows a point or a plane in a film. Write its answer in a file with `file_write` for `camera`, `follow` and `clone`.
- `performance`: movement of a figure: `capture`, `mocap`, `benchmark`, `segment`, `compile`, `sample`, `verify` and `occlusion-bench`.
- `probe`: the limits of the engine.
- `daylight`: sun and sky of an `.hdr` picture.
