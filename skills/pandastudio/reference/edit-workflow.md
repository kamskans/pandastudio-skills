# Running an edit: composing, per-destination playbook, B-roll, images, export, checks

Read when composing a full edit, picking defaults per destination, adding B-roll beats or images, exporting, or when a verb fails on a conflict or offline media.

## Saves, conflicts, newer projects and offline media

Concurrent editor saves: verbs that analyse for a while (remove-silences,
remove-fillers, delete-words, insert-pause, space-out, set-audio-ducking,
caption emphasis, place-on-beats, track-focus-face / track-region,
convert-to-keyframes, auto-sync-podcast, set-clip-webcam, layouts, and the async
jobs: transcription, voiceover, audio cleanup, rendered graphics, auto-reframe,
stabilization, downloads) measure on the project as read and apply their result to the project
as it is on disk when they write, keeping edits that landed meanwhile. They do
NOT fail because the editor saved. If what they measured changed (the clip was
swapped, the words retimed) they measure again; if it keeps changing they fail
with `code: "project_changed_during_analysis"` (409) and change nothing: wait
for the other edit, then run the verb once more. Saves that change nothing no
longer bump `revision`. `project.batch` retries a conflicting command up to
three times. An explicit `expectedRevision` is checked when the verb starts
(`code: "revision_conflict"`, `status: 409`, `expected`, `actual`); re-read
before retrying, never write back an old snapshot.

A project saved by a newer PandaStudio than the one running (PandaStudio
2.1.53 and later check this): every verb that would write it fails with
`code: "project_needs_update"` (409, `fileSchemaVersion`, `appSchemaVersion`)
and changes nothing; reading it (project.read, transcript.get, render-frame,
export) still works. Do not retry, and do not copy its contents into a new
project to get around it: tell the user to update PandaStudio.

Sources on Dropbox / iCloud / OneDrive / Google Drive (`~/Library/CloudStorage`,
`~/Library/Mobile Documents`): a clip's audio is read once and cached, so only
the first measuring verb pays for a slow read. When the file is online-only the
verb fails at once with `code: "media_offline"` (PandaStudio starts the
download); when the read stalls or crawls, `media_read_stalled` /
`media_read_too_slow`; a missing file is `media_missing`. The error text says
what to do: tell the user to make the file available offline in Finder (or copy
it to a local folder), then run the verb again. Don't retry in a loop and don't
fall back to cutting by transcript gaps.

## Quickstart

```bash
pandastudio system.status --json          # server reachable + license (MCP: system_status)
pandastudio commands --json               # discover verbs; never guess names (MCP: system_list_commands)
JOB=$(pandastudio motion.generate --templateId=creator-card \
  --slots='{"headline":"live demo","eyebrow":"now","brandColor":"#2563EB"}' \
  --aspectRatio=16:9 --json | jq -r '.data.jobId')
pandastudio job.wait --id="$JOB" --json | jq '.data.job.result'
pandastudio project.add-motion-graphic --id="$PROJECT" --fromJob="$JOB" --durationMs=4500
```

Probe → discover → call → (if async) wait. **`job.wait` timeouts are not
failures:** default 5 min, cap 30 min; `{ timedOut: true }` means still
running, call `job.wait` again. Heavy 30s 1080p renders take 8–15 min: pass
`--timeoutMs=600000`+. Never start the same job again after a timeout: a
repeated `transcript.transcribe` returns the running job (`alreadyRunning:
true`), and its progress and time left are in `job.get`.

### MCP tool groups (MCP 1.324.0+)

Over MCP, only the core tools are listed when you connect (project reading and
checking, transcript editing, plans, jobs, previews, Enhance voice,
connectors), so every request stays small. The rest come in groups: call
`tools_load` with the groups a task needs before using their tools, in one
call where you can (`{ "groups": ["styles", "captions", "audio", "export"] }`
for a full edit in a style). Groups: graphics, elements (native motion
elements, annotations), captions, styles, framing, look, audio, media, clips,
transcript_extra, export, podcast, recording, ideas, reference, library, vfx,
story.
`tools_load` with no groups lists every group's tools. Calling a grouped verb
through `pandastudio_call` loads its group too. If your client doesn't refresh
its tool list, `tools_load` returns the schemas: call those through
`pandastudio_call`. The CLI (`pandastudio verb.noun`) always has every verb.
This holds for Claude Code too. `PANDASTUDIO_MCP_TOOLS=all` lists every tool
at once for any client (it costs tokens at every fresh start).

### Work in few, big steps

Every tool call costs seconds of model time, so an edit plan should run in
minutes. Work in lanes ("Start here" above): start slow jobs first
(transcribe, `audio.enhance`, style renders) and `job.wait` them only when you
need the result; never sit in `job.wait` on Enhance voice "so two writes don't
collide": its save merges into the latest project, and edits while it runs
are safe. Group edits into one `project.batch` (fillers, name fixes, retake
cuts, then silences and tidy-cuts, in one call). Check several moments with one `project.render-sheet` or one
`project.review-moment` over the span, and each kind of change once, not
after every edit. Get project data from the tools, not the shell:
`project.read --only='["motionElements","audioOverlays"]'` returns just
those parts; `project.review-moment` gives each cut's `levels` (before,
after, quietBelow), so don't measure cuts with ffmpeg. While a plan runs,
its card shows progress: message the user when a step finishes or you need
them, not around every call.

## Composing a real edit

> **HARD INVARIANT — every video the agent creates lives in a project.** The
> editor project is the deliverable, not a raw MP4 (loose files in
> `~/Library/Application Support/pandastudio/recordings/` are intermediates). If `project.current` returns a project,
> add your work to it. If it's null (or the chat opened from Home),
> **`project.new` is your FIRST call**, before any render, transcription or
> generation: name it something the user recognises and pick the aspect from
> the destination. Hand off with `preview.show --id=<project-id>` and report
> the project name, not a file path. Only "just give me the MP4, no project"
> skips this.

Flow: **create or open a project → add things → save (conflict-safe) →
preview.** Schemas are discoverable; this section is the judgment they can't
give you.

### Target the right project

- `project.current` → the open editor project (`{id,path,name,revision,clipCount}`;
  `null` ≠ "no projects";
  fall back to `project.list`). Use it for "this one" instead of asking for an id.
- **"Here" / "at the playhead" / "now" → `project.current` first.** Its
  `playhead.ms` is the editor's LIVE playhead in EDITED ms (`timeBase: "edited"`),
  read at call time, so pass it straight as `atMs` (for source-time verbs convert
  with `timeline.edited-to-source`). The chat context's playhead is from when the
  message was sent and goes stale once the user scrubs; never ask the user for a
  timecode. `playhead: null` (see `playheadNote`) = no editor answering: then ask.
  `inCut: true` = parked inside a cut (`ms` is the cut point).
- `project.new --withMedia='["/a.mp4"]'` creates pre-loaded; `project.duplicate`
  makes an exact copy for a variant edit; `project.open` opens the full editor.
- **Lost edits / "go back to how it was".** `project.versions --id` lists the
  project's earlier versions (one about every 10 minutes of editing, kept up to
  30 days); `project.open-version --id --versionId` brings one back as a NEW
  project beside the original (never overwrites). Show the user the times and
  let them pick. For undoing YOUR last chat edit, prefer `agent.run-restore`.
- **Excerpt / preview / highlight projects (parts of a recording).** A clip
  always holds its WHOLE file; a range is its in / out point, never a field on
  the clip. Make each excerpt a ranged clip, in the file's own ms (that
  recording's transcript word times):
  `project.new --name="Hook preview" --parentProjectId=$SRC --withMedia='[{"path":"/rec.mp4","sourceStartMs":12000,"sourceEndMs":41000},{"path":"/rec.mp4","sourceStartMs":95000,"sourceEndMs":118000}]'`,
  or `project.add-clip --media=/rec.mp4 --sourceStartMs --sourceEndMs` one at a
  time; `project.set-clip-range --clipId --sourceStartMs --sourceEndMs` fixes
  an existing clip. Then speed etc. with their own verbs (`project.add-speed`).
  Never write `sourceStartMs` / `inMs` / `speed` onto clips in a `project.save`
  body (rejected; the editor would play every clip in full). One continuous
  stretch of an edited project with its edits kept: `project.fork-from-shot
  --projectId --sourceStartMs --sourceEndMs`. **Check `editedDurationMs` and
  `warnings`** in the result: a preview longer than its source, or the same
  footage on several clips, means a range was lost; fix it before reporting.
- `project.read` shapes that trip agents: clips at `mainTrack.clips[]`
  (`sourceDurationMs`, no per-clip `durationMs`; use `clipStates[]`), visual
  overlays at `editor.mediaOverlayRegions[]`, **audio overlays at top-level
  `project.audioOverlays[]`**, `editedDurationMs` for cadence planning.
  The export is whole frames: `editedDurationMs` rounded to the NEAREST frame
  (53668 ms at 25 fps exports 1342 frames = 53680 ms; its last frame starts at
  53640). With a fixed 30 / 60 fps export, `project.read` gives the exact
  `exportFrames` / `exportDurationMs`: end music or an end card there.

### Adding things — the gotchas (call discovery for the arg schemas)

- **Time bases.** SOURCE ms (the recording clock, = transcript word times):
  trims, speeds / ramps / reverse `startMs`-`endMs`, `anchorSourceMs`, clip
  volume keyframes, `split-clip --atSourceMs`. EDITED ms (the output timeline):
  `atMs` / `durationMs` on add-* verbs, zooms, overlays, caption moves, motion
  tracks, adjustment layers, `render-frame --atMs`, `preview.seek`. Keyframe
  `timeMs` = ms from the region / overlay start. Placing on a spoken word: pass
  the word's EDITED start (`editedStartMs` in `transcript.get`) as `atMs`; the
  region is source-anchored from it automatically and re-anchors when later
  trims shift the timeline (`null` = the word is cut). `--anchorSourceMs` is
  only an override. `add-transition` has no anchor: it sits on a cut.
- **"camera" vs "webcam":** in `project.add-motion` / `set-keyframes`,
  `--target=camera` is the ZOOM camera and `--target=webcam` the person's PiP
  card; everywhere else "camera" means the person's camera layer
  (`set-clip-lut|set-clip-color|set-clip-chroma-key --target=camera`,
  `add-adjustment --layer=camera`). Overlay-scoped verbs take `--regionId`.
- **Clips:** `add-clip` (`--atIndex=0` prepends; an image path makes a still
  clip, `set-clip-duration` resizes it), `move-clip`, `split-clip`,
  `remove-clip` carry every region with the clip. `split-clip` snaps its
  point to the nearest pause (within 300 ms) so it never lands inside a word,
  the same as a split made in the editor; read `result.split.ms` for where it
  landed, and pass `--snapToAudio=false` only when the exact ms matters (a
  frame-accurate picture cut in silence-free music, say). Insert at a moment (a
  re-recorded take, a cutaway clip) = `add-clip --atMs=<edited ms>`: it splits
  the clip under that moment and inserts between the halves (on a boundary,
  no split). Replace a flubbed stretch with a new take = `add-clip
  --atMs=<start> --replaceToMs=<end>` (cuts the range, restorable, and puts the
  clip there; nothing before it moves, what follows moves by the change in
  length, so a same-length swap moves no audio or graphic). Then `transcript.transcribe` the new clip.
  `project.delete` is permanent and confirmed (keeps the source recording
  unless `--deleteRecording=true`). Detail: visual-edits.md.
- **Motion graphics:** `--fromJob=<jobId>`, NOT `--file`, for render outputs
  (an unquoted path under "Application Support" silently truncates into a dead
  overlay). `--layer=background` puts media behind the video.
- **Mid-video graphic on camera / upload footage:** `project.add-designed-segment`
  (host on one half, panel the other), not a full-frame cover. Screen
  recordings use zooms, never a split. Never zoom inside a split window.
- **Stacking order (what draws on top).** Bottom to top: wallpaper →
  `--layer=background` overlays → `layer: behind` motion elements → the video
  and camera → **the foreground stack** → FX → adjustment layers → captions →
  focus regions → watermark. The foreground stack is one order across types:
  position = group base + `zIndex`, groups B-roll beats 0, media overlays
  (images, videos, `media.image-to-video` overlays, rendered graphics,
  transitions) 1000, annotations (`add-annotation`) 2000, front motion
  elements 3000; higher draws on top. The add verbs give each type a small
  per-type `zIndex` (1, 2, 3...), so by default titles and keyword graphics
  read over the pictures, whatever order you added them in. To cross groups
  set an explicit `zIndex`: `project.update-region --regionType=overlay
  --regionId=<id> --zIndex=1005` draws that overlay over annotations with
  zIndex < 5 (also `annotation`, and `fx` among FX);
  `update-motion-element --zIndex=-2500` drops an element under the default
  overlays. Never paint text into a PNG overlay to get it on top.
- **SFX defaults:** `add-zoom` = swoosh. Graphics OWN their sound (it moves
  with them through drags, trims and ripple edits): new motion graphics and
  motion elements start with the workspace's Default graphic sound, a
  mouse-click on card / callout graphics (`add-lower-third` included) and none
  on titles, panels, intros and HTML graphics, played on each step of a
  flowchart / list / comparison. `--soundUrl=none` silences one at creation;
  `project.set-graphic-sound --overlayId --sound --volume --beats` retunes a
  placed graphic or element; `workspace.set-default-graphic-sound` changes the
  default. Prefer these over timeline cues for a graphic's beats
  (audio-color-music.md "Graphics own their sounds").
- **Lower thirds:** `project.add-lower-third --name --title --atMs` renders AND
  places in one async call, in the project's aspect (default `lt-vox-marker`;
  also `lt-glass-card`, `lt-minimal-line`, `lt-bold-bar`, `lt-logo-name` with a
  logo, `lt-duo` for two speakers). It renders in the workspace brand kit's
  colours (each template's colour roles; text on a plate stays readable):
  `--colors='{"accent":"#7C5CFF","primary":"#C8F051"}'` overrides the roles
  for one lower third, `--slots` sets exact keys, `--brand=false` keeps the
  template palette. The result lists the `colors` used.
- **Podcast segment panel ("The Rewind", a news recap between host and
  guest):** `project.add-clip-transform-region --preset=podcast-three-column
  --participants='["host","guest"]' [--backgroundColor=#hex]` puts the two
  people in the outer thirds (rows on 9:16) and a solid centre panel (default
  the brand primary) in the middle; its result's `centerPanel.zone` is the
  motion-element zone that fills the panel. Fill it with a `cardStack` element
  (heading pill, date pill, news cards with tags landing on `cueWordIds`;
  default box = the middle third) and mark the episode's structure with a
  `chapter` element (`{ index, total, noun: "Decision", date, title }`, a
  top-left badge). Both take the brand kit's colours. No hand-made HTML.
- **Focus regions:** `project.add-spotlight` (dim outside / `--kind=blur` /
  `--style=pixelate` for privacy, `--shape=ellipse` for faces),
  `update-spotlight`, `remove-spotlight`, `track-focus-face` for a moving face,
  `track-region --regionId [--atMs]` for any other moving content ("Track this
  area": correlation tracking forward and backward from the frame the box was
  drawn on; it stops where the content is lost and holds there, so read
  `lostForwardAtMs` / `lostBackwardAtMs` and tell the user. Needs the media
  engine; draw the box tightly around something with texture).
- **Backgrounds from the recording:** `project.set-wallpaper --source=edges`
  ("Match video edges": a soft gradient from the video's border colours that
  follows the content slowly; analysed once per source, so the first preview
  may show a neutral gradient for a moment) or `--source=desktop` (a kept still
  of the user's desktop wallpaper, macOS and Windows).
- **Animated backgrounds:** `project.set-wallpaper --wallpaper=mesh:<id>`
  (aurora, sunset, ocean, candy, forest, midnight, peach, graphite): a living
  mesh gradient whose colour blobs drift in a seamless 24 s loop, same in
  preview and export. `--motion` 0-2 sets the speed (0 = still, 1 default).
  Good behind product demos and launch videos; keep it calm (motion 0.5-1)
  under a talking screen.
- **Device frame + 3D (screen recordings and images; camera / podcast clips
  are left alone):** `project.set-style --deviceFrame=browser|window|laptop|phone|tablet|none
  [--deviceFrameTheme=dark] [--deviceFrameUrl=yourproduct.com]` puts the
  recording in a browser window (address bar text = deviceFrameUrl), a macOS
  window (title), a laptop, a phone (portrait app recordings) or a tablet; the
  video shrinks to fit inside the padded box. `--tilt=left|right|above|flat`
  turns the screen in 3D, `--tiltFollowCursor=true` leans it toward the
  cursor, `--tiltClickBounce=true` rocks it on each click (both need cursor
  data), `--tiltStrength` 0-100. The frame, cursor and shadow tilt with the
  screen, and the tilt eases off inside zooms. For a polished product demo:
  browser frame + mesh background + `--tilt=left --tiltFollowCursor=true
  --tiltStrength=60`. Check with `project.render-frame`.
- **Speaker background:** for the whole video `project.set-speaker-background
  --mode=none|blur|remove|image` (replaces any earlier whole-video background,
  `none` clears it); for one stretch `project.add-background-effect
  --mode=blur|remove|image` (AI person matte, camera footage only; `remove`
  puts the outline on by default; `image` = virtual studio plates).
  On a podcast add `--participant=<index|speaker id|name|all>` for what is
  behind one person in every layout (none, blur, image; 2.1.112+);
  `project.read` shows `clipStates[].participantBackgrounds`.
- **Copy a caption look exactly:** `caption.set-look` (template + every value
  in one call; replaces the current look). Recipes apply theirs this way.
- **Green screen:** `project.set-overlay-chroma-key` (overlay) /
  `project.set-clip-chroma-key` (main video or `--target=camera`); `--color=auto`
  detects the key; always check with `render-frame` and nudge `--similarity` by
  0.05.
- **Shaky camera footage (handheld, walking):** `project.stabilize-clip --clipId
  [--strength=light|standard|strong]` (PandaStudio 2.1.53+). ASYNC: `{ jobId }`,
  then `job.wait`; `job.cancel` stops the analysis. The source file's camera
  motion is analysed once (a few seconds per minute of footage, cached per
  file, reused on reopen and by other projects) and the clip stores only the
  strength, so preview, `render-frame` and export draw the same correction.
  Strength trades smoothness for crop: `light` up to 5% zoom, `standard`
  (default) up to 10%, `strong` up to 18%; the zoom used is the smallest the
  footage needs. Read the result per clip: `shake.level` (`steady` | `mild` |
  `shaky` | `very-shaky`), `shakePct` before and `shakeAfterPct` after (shake as
  % of the picture width), `reductionPct`, `zoomPct` / `cropPct`, and
  `limitedPct` (frames held back by the crop budget; above about 20, go
  `strong`). Tell the user the crop it cost. Steady footage is left alone
  (`applied: false`, `reason: "already_steady"`); screen recordings, images,
  audio-only and podcast clips are refused (`code: "not_stabilizable"`). Use it
  when the user says the footage shakes, was shot handheld or walking, or asks
  to steady it; do not add it to every edit. `--strength=off` removes it;
  `--enabled=false` / `true` shows the original / the stabilized picture
  without re-analysing (before / after); `--analyzeOnly=true` reports shake and
  the crop of every strength without changing the project;
  `project.stabilization-status` reads the same numbers and the analysis
  state. Run it before framing work is judged (`render-frame`): crop,
  auto-reframe, zoom regions, speed, trims and splits all read the stabilized
  picture and need no redo. Not corrected: rolling-shutter wobble, motion blur.
- **Recording upside down or mirrored:** `project.set-clip-flip --clipId
  --horizontal --vertical` (both = turned 180 degrees, e.g. a monitor mounted
  upside down; `--horizontal` alone = mirrored). It corrects the source: crop,
  cursor and zoom positions read the flipped picture. Both `false` removes it.
  The camera tile's own mirror is `set-webcam-style --mirror`. A podcast
  clip: `--speaker=guest-2` flips that person's tile (the main source is the
  clip's own flip); a take recorded with the studio's mirror / flip arrives
  flipped already.
- **Cursor (screen recordings):** `project.set-style --cursorScale
  --cursorHideIdle --cursorHideDuringZoom --cursorStyle=classic|modern|bold|soft`
  (modern: clean dark arrow, white outline; bold: high contrast for busy or
  bright screens; soft: rounded, light).
- **Cursor in the wrong place (old recordings):** when the drawn cursor or the
  cursor auto-zooms sit off to one side / in a corner of what the video shows
  (recordings made before 2.1.24 could store the pointer with the wrong
  mapping), fix the whole track with `project.align-cursor --clipId
  --points='[{"atMs":12400,"x":0.31,"y":0.58}]'`: x,y = where the REAL pointer
  (or the button that was clicked at that moment) is, as fractions of the
  recorded frame. Find moments with `project.render-frame` (pause where the real
  pointer shows, or on a recorded click). One pin fixes an offset; add a second
  pin far from the first (`--add`) when it is also scaled. The LAST pin is
  matched exactly (the others steer the scale), so give the most reliable
  moment last; the result's `residual` says how well the pins agree. Stored on the clip, applied in
  preview and export; cursor-placed auto-zooms follow (`--moveZooms=false`
  keeps them); `--reset` removes it; `project.read` clipStates shows
  `cursorCorrection`. Same as Style > Cursor > Align cursor in the editor.
- **Reset / repeat:** `project.clear-edits` for "start over" (don't loop
  `remove-region`); `project.clear-regions --regionType=<type>` removes many
  regions of one type in one call (filters: `--fromMs/--toMs` window,
  `--linkGroupId`, `--preset`, `--origin`, `--match=overlap|inside`), e.g.
  every follow-speaker layout or every side-by-side in a stretch;
  `project.duplicate-region` copies a styled region (Cmd/Ctrl+D).
- **Overlapping layouts:** where clip-transform regions overlap, the higher
  `priority` shows (default 0; follow-speaker sections are -1, the base
  layer), then the later start, then the shorter, then the later added. To
  force a layout over a stretch of follow-speaker sections, add ONE region
  over it (no re-splitting); `--priority=1` also keeps it through
  follow-speaker re-runs.
- Full detail for all of the above: [`reference/visual-edits.md`](visual-edits.md).

### Conflict-safe save

Editing verbs apply to the project as it is when they write, so the editor's
autosave never loses an agent edit or the other way round. Pass
`--expectedRevision` (from `project.read`) only when your edit must not land on
a project that changed since you read it: a mismatch returns `{ code:
"revision_conflict", expected, actual, onDiskProject }`: re-read, re-apply,
retry. Every `project.add-*` accepts it. Long verbs re-measure (or return
`project_changed_during_analysis`) instead of conflicting; see the top of this
file.

### Preview without exporting

**Views in the chat (MCP Apps).** In chat apps that render MCP views (Claude
desktop and web, ChatGPT), `preview_show`, `project_render_frame`,
`project_render_sheet` and `project_edit_summary` also show an edit preview
in the chat: the frame (or frames across the edit), the length, what was cut
and what the edit contains, with Open in PandaStudio. So after `preview_show`
there, summarise in a line or two instead of describing every frame. Other
clients (CLI, Cursor, the in-app chat) get the same JSON as always.

`preview.show --id [--atMs=17000 --autoplay=true]` shows and focuses the editor, waits for project/media readiness, seeks within one frame, and optionally starts playback (default false). Returns `playheadMs` and `playing`; a failure reports actual state. `pictureVisible: false` with a `warning` (also on `preview.seek`) means the editor preview can't decode that clip's video on this computer (often an HDR / 10-bit HEVC phone clip on Windows): the stage says so and a playable copy is being prepared. Tell the user what the warning says; never report the edit as on screen. `project.render-frame` and exports are not affected.
`project.add-clip --id=<uuid> --media=<path> --atMs=3000 --replaceToMs=5000` replaces that edited range. Partial cuts remain trims; fully trimmed clips are removed and overlapping or adjacent trims are merged. Existing affected projects are normalized in memory when loaded and persisted through the normal editor save path.

`preview.seek --atMs`, `preview.hide`, `preview.list`. Call `preview.show` after
every significant edit. `window.*` verbs (`window.editor`, `window.home`,
`window.focus`, …) bring app windows forward.

## Video editing playbook — end-to-end recipe (per destination)

For "edit this" / "polish this" / "make it ready for X". The profile table is
the source of truth; apply every default from the matching row, don't mix.
Creator-style overrides, LUT-by-content, the ordered runbook as shell,
performance levers, entry-trigger phrases and one-shot plan announcements:
[`reference/edit-runbook.md`](edit-runbook.md).

### Destination profiles (the source of truth)

| Parameter | `youtube-long` | `shorts` (Shorts/TikTok/Reels) | `linkedin` | `loom` (internal/async) |
|---|---|---|---|---|
| Aspect | 16:9 | **9:16** | 16:9 or 1:1 | 16:9 |
| Hook deadline | 10 s | **3 s** | 10 s | — |
| Intro / outro card | only if asked (then 2–4 s) | only if asked | only if asked (then 2–3 s) | none |
| Lower thirds | yes, at first mentions | **no** | yes | no |
| Zoom cadence | 3–6 / min | **6–12 / min** | 1–2 / min | 0–1 / min |
| Emphasis zoom duration | **7 s** | 3 s | 4 s | 2 s |
| Sustained held zoom (section reframe) | **15 s** | — | 8 s | — |
| Agent zooms on screen-share clips | **NEVER** (telemetry handles it) | **NEVER** | **NEVER** | **NEVER** |
| Zoom SFX volume | 1.0 (motion-swoosh-up) | 1.0 | 0.5 (or `none`) | `none` |
| Filler / silence removal | yes | yes | yes | **aggressive (silences ≥ 300ms)** |
| Speed on B-roll / setup | 1.5–2× (ramped) | **2–3×** (ramped) or cut | 1.25–1.5× | none |
| LUT preset | by content type @ 0.5–0.8 | **`modernVibrant` @ 1.0** | `naturalEnhanced` @ 0.3 | none |
| Background music | only if asked (vol 0.15, ducked) | only if asked (vol 0.30, ducked) | none | none |
| Captions | **no burn-in**: keyword pops (0/9 studied long-form videos burn captions; longform-styles.md LF4) | **yes (required)** | yes | optional |
| Caption template | — (`minimal` if the user insists) | **`neon`**, positionY 85 | `minimal` | `minimal` if any |
| Export quality | `high` | `high` | `high` | `standard` |

This table is the fallback for an edit no recipe runs on. When a recipe runs
(`recipe.pick`), its settings win over every row.

### Anchoring — automatic, from the edited time you pass

Regions live in edited time; later cuts shift it. Every add-* verb (add-zoom,
add-motion-graphic, add-clip-transform-region, add-lower-third,
add-annotation, add-designed-segment, add-motion, add-adjustment, add-emoji,
add-background-effect, add-mute-region, add-spotlight, caption.move, and add-audio for
music, voice and SFX alike) source-anchors the region from its `atMs` /
`startMs` itself, so it follows later cuts. Pass edited ms only; never convert
edited to source by hand. `--anchorSourceMs` is an optional override for a
moment you hold in source time (a word's `sourceStartMs`). Audio overlays
ripple: a bed under a cut gets shorter, an SFX moves with its moment. Focus
regions (spotlight / blur / pixelate) follow what they cover, including ones
drawn in the editor. Not anchored: `add-transition` (sits on a cut) and
`add-fx`, which stay where placed. Detail: edit-runbook.md.

### Anti-patterns (do NOT do these — all profiles)

- Three effects on the same moment (zoom + lower third + graphic, or a 2.0 move
  on top of a graphic)
- Multiple LUTs or adjustment looks with no meaning behind them
- SFX on every cut (cap ~1 per 15–30s; Shorts 1 per 5–10s)
- Speed regions over voice (setup / B-roll / scrolling only)
- Logo intro > 5s
- Asking which filler words to remove
- `youtube-long` defaults on a `shorts` project
- Motion graphics in `loom`

## B-roll beats — the last step of an edit with no style, and always ask

**With a style (a style pack or a recipe), pictures come first, not last:**
the style places them while it plans, so gather them before `style.plan` /
`style.write-plan` (or fill the recipe's images blanks before
`recipe.render`) and never add B-roll beats to a styled project afterwards.
In a written plan that is a step before the style step. Everything below is
for a plain edit with no style.

A B-roll beat is a picture of what's being said, cut in over the speaker for
about 2 s: the image with a slow push, a camera-shutter click, and a flash /
light streak / film burn on its in and out edges. It's what lifts a talking-head
Short or explainer most, but the pictures are the user's, never yours to invent.

**It's the last step of the edit:** do the cuts, captions, graphics, zooms and
score first. Then:

1. **Pick the moments yourself** from what's being said (`transcript.get`), in
   whatever language the video is in and on whatever topic: lines where a
   picture of the idea lifts the edit (a place, an object, a person, an era, a
   feeling you can show), about one every 6-8 s in a Short (the first right after
   the opening line) and one per 10-15 s in long-form, never on every sentence. Decide
   what each picture shows.
2. Check them: `pandastudio project.check-broll --id=$ID
   --moments='[{"wordId":"w12","picture":"a 1970s Indian couple"},{"wordId":"w40"}]' --json`.
   Each comes back with its `atMs` / `durationMs` (lands just before the word,
   held for the phrase plus a beat), `phrase`, `sentence`, `problems` and, when
   blocked, a `suggestion` nearby. `block` problems: the word was cut, it
   overlaps the steps list / end card / words behind the speaker, a picture or
   graphic the beat would draw over and hide, a graphic drawn over most of the
   picture, or it's within 2.5 s of another beat. Overlays count by where they
   sit and how they stack: a thin strip drawn over the picture (a persistent
   header, a logo bug) is no problem. Planning an inset card? Pass
   `"layout":"inset"` on the moment so it's checked against the card, not the
   whole frame. `note`s (over the hook, shortened at the end, a graphic over
   part of the picture) are fine. `insetSide` is where a picture card goes
   (away from the face). It also returns `imageConnector` (`"replicate"`,
   `"higgsfield"` or `null`); without `--moments` it returns `free[]`, the
   stretches with room for a beat.
3. **Ask the user, with the moments listed** (time, their words, what each
   picture would show). Offer:
   - their own images for those moments (a file each; any they skip is dropped),
   - generating them on their image connector, only when `imageConnector` is set
     (say it uses their credits; `media.generate-image`, one English prompt per
     moment describing the picture you chose, no text in the image). No connector:
     offer to connect Replicate or Higgsfield (Settings → Connectors) instead,
   - no B-roll: finish without it.
   Never generate, download or reuse images before they answer. With nobody to
   ask (a scheduled or unattended run), skip B-roll and say in your report that
   the edit has room for it.
4. Place each picture they give: `pandastudio project.add-broll --id=$ID
   --imagePath=<file> --wordId=<check.wordId> --durationMs=<check.durationMs>
   [--layout=full|inset] [--transition=flash|light-sweep|film-burn|fade-white|glitch|none]
   [--sound=shutter|click|none] [--push=in|out|none]`. Defaults: full frame,
   flash, shutter, push in, 2 s. `inset` is a rounded card that keeps the
   speaker visible, on the side away from the face. Use ONE transition across
   the video. With a beat every few seconds (a Short), use flash or
   light-sweep: film-burn and glitch cover about 1 s on each edge and swamp
   the video when beats are frequent; keep them for 2-3 beats in long-form.
5. `project.render-frame` in the middle of a beat to check the picture reads.

A beat is one unit (its `brollId` is the link group of the picture and its two
transitions): it moves, deletes and follows later cuts together.
`project.list-broll`, `project.remove-broll --brollId`. Pace: in a Short, one
beat every 6-8 s with the first right after the opening line (a Short that
opens on a picture holds better); in long-form, about one per 10-15 s. Keyword graphics and captions draw on top of a beat, so a picture
under its keyword is good; check-broll flags what a picture would hide.

## Images — the user's own connector first, their own pictures as fallback

`media.generate-image --prompt [--aspectRatio=1:1|3:2|2:3|4:3|3:4|16:9|9:16]
[--quality] [--referenceImagePath] [--transparent=true]
[--provider=auto|replicate|higgsfield]` runs on the user's OWN image connector
and bills their credits there: `auto` (default) = GPT Image 2.6 on Replicate when
connected, otherwise on Higgsfield (Flare for new images, Sunburst when a
reference image is passed). Returns `{ imagePath,
provider, model, aspectRatio, transparent, transparency?, warnings? }`; say
which service it used. Each call is a paid generation: never repeat one "to be
safe", and relay `warnings`.
- **Stickers / cut-outs**: `--transparent=true` returns a trimmed PNG with alpha
  (native alpha, else a flat magenta backdrop keyed out locally). Check
  `transparency`: `native`/`keyed` worked, `none` = background kept (say so).
  Place it as an overlay (`project.add-motion-graphic` / image overlay).
- **Remove the background of an existing picture** (the user's photo, a
  product shot, a logo; free, on this computer, no connector): `media.remove-background
  --path=<abs image> [--trim=false]` writes `<name>-cutout.png` next to it
  (trimmed sticker by default; `--trim=false` keeps the canvas size). For an
  image overlay already placed: `project.remove-overlay-background --id
  --regionId` (same size and position, original kept; `--restore=true` undoes).
  Relay `warnings` (no clear subject). Auto sends logos / text graphics to
  BiRefNet (`engineReason` says why); lettering missing anyway: `--engine=birefnet`. Flat green / blue backdrop: chroma key instead.
- **No image connector** (`connector.list` shows neither Replicate nor
  Higgsfield connected, or the call fails with `details.code:
  "NO_IMAGE_CONNECTOR"`): don't give up and don't substitute text cards. Ask
  the user for their own images (or use images already in the project folder:
  `workspace.contents` / the project's media), and build with those. Mention
  once that connecting Replicate or Higgsfield in Settings → Connectors lets
  you generate them.
- Thumbnails (`export.generate-thumbnail`) use the same connector order.

## Export — produce the final MP4

A source that is no standard shape (4096 x 2160 cinema 4K, 21:9, a phone
screen) letterboxes in a 16:9 project. To deliver it in its own shape, set
`project.set-aspect-ratio --ratio=native` (the first clip's own shape) before
exporting: it fills the frame with no bars, and a `high` export keeps the exact
source size. Never render around the project in a shell for this.

`export.start --id --quality=draft|standard|high|ultra [--outputPath]
[--normalizeLoudness] [--frameRate=<rate>|source|auto]` (async; `job.wait` with
a long timeout) renders everything in the project on the native engine (720p /
1080p / source resolution up to 4K / same; aspect from the project) and returns
`{ outputPath, durationMs, width, height, frameRate: { fps, setting, reason },
loudness }`. Audio only: `--format=mp3|wav|m4a` (see "Audio-only podcasts"). **Free trial exports in 720p only: `standard`, `high` and `ultra`
need a license** and fail with `details.code: quality_requires_license` (plus
`upgradeUrl`); use `--quality=draft` (an omitted quality already defaults to
draft on a trial, high when licensed). Tell the user 1080p and Highest come
with a license and link `upgradeUrl`; don't retry a higher quality. Same for
`project.set-export-settings --quality=good|source` (use `medium`).
`clips.export` follows the same rule (1080p licensed, 720p on a trial).
Frame rate: the project setting defaults to `auto` = 30 fps, or the sources'
rate (60) when every main-track clip is a 50+ fps render (motion graphics
rendered with `--frameRate=60`) and none is a screen / camera recording, or
the film rate (23.976 / 24 / 25) when every main-track clip was shot at one
and none is a screen recording (a 24p Riverside podcast exports at 24, no
3:2 judder). Set 60 for smooth scrolling or cursor motion in a screen
recording, `source` to keep 50 fps camera footage at its own rate. Any standard rate can
be set exactly: 23.976, 24, 25, 29.97, 30, 50, 59.94, 60. When the user asks
for a rate ("25 fps", "PAL", "24 for a film look"), set that number; don't
fall back to `source` or 30. 60 fps costs about 1.5x the file size. The final mix is loudness-normalised to -14 LUFS by
default (`podcast` = -16, `off`); tell the user the before/after, and don't
pre-boost clip volumes; a result `warning` about landing under the loudness
target means the peaks needed more taming than allowed (offer Enhance voice).
An export checks free space first (about twice the video's size: the join
copies it once); "Not enough space" names the free space and what a lower
quality needs ("1080p (standard) needs about 4.4 GB"): offer that quality or
another folder, don't just retry. Surface every `warning`. Then `export.verify
--exportId` before calling it good. The export library: `export.list`,
`export.get`, `export.update`, `export.delete` (confirmed), `export.set-details`;
per-project defaults with `project.set-export-settings` (`--quality`,
`--normalizeLoudness`, `--frameRate=auto|source|<rate>`). Loudness detail:
audio-color-music.md.

**One part of the video, with its own intro and outro** ("export each
section separately", "cut this part out as its own video with my intro"):
`export.start --rangeStartMs --rangeEndMs [--introPath] [--outroPath]` per
part (edited ms; the intro / outro is a video or a still held 3 s, filling the
frame). `--withBookends=true` uses the intro / outro the user picked in the
editor's Export this part. Run one export per part; don't split the project.

**A "coming up" teaser** (a strong soundbite from later shown first):
`project.add-teaser --fromWordId --toWordId` (or edited ms). It copies the
stretch to the start with a glowing "Coming up" chip (`--label` to change, `""`
for none); the full video plays after it. Pick a line that makes sense on its
own, 3 to 15 s.

**Copy, move or remove a stretch** ("copy minute 2 to 3 to the end", "move
this story before the intro", "cut out 4:10 to 5:02"; the editor's In / Out
marks with Copy, Cut, Paste and Delete): `project.copy-range --editedStartMs
--editedEndMs [--atMs]` (default: duplicate right after it),
`project.move-range ... --atMs` (atMs on the timeline before the move) and
`project.delete-range ...` (one cut; everything after closes up). Words work
too: `--fromWordId --toWordId`. The stretch's cuts, speeds and the layers wholly
inside it (zooms, graphics, overlays, sounds) travel with it; captions follow
the transcript. Removing single words or retakes stays
`transcript.delete-words`. PandaStudio 2.1.106 and later.

Handing the edit to another editor ("open this in Premiere", "send me the
project for Resolve", "editable timeline", "XML / EDL"): `export.timeline
--id [--outputPath]` writes an FCP 7 XML on the original files plus an .srt,
which Premiere (File > Import), Resolve (File > Import > Timeline) and Final
Cut open. It carries the cuts, speed changes, camera, overlays, voice and
music; tell the user the result's `notes` (zooms, caption styling, motion
graphics, layouts and grade stay in PandaStudio) and any `missingFiles`.
Never hand over a cut-list CSV for this.

## Review items (pins the user puts on the preview)

On the editor preview the user can Draw (`D`, freehand) or Comment (`C`, a
pin), from the Draw / Comment buttons in the row above the frame (never on the
picture) or the keys; `Esc` exits. Each mark becomes a numbered review item anchored to the
edited playhead (or the timeline range they had selected), a frame position
(0..1) and the id of whatever is under the mark (overlay / motion element / annotation region, else the clip).
Items wait in "Pending edits" beside the chat; one "Send to agent" sends them
as ONE turn: a numbered list in the message (`[id]`, time or range, position,
target, note), the same items in the editor context, and one frame crop per
item with the drawing burned in, attached in item order (image N = item N).

How to handle them:

1. Treat each item as a separate instruction. Use the target id directly when
   there is one (`project.update-region`, `project.update-motion-element`, ...);
   otherwise use the time, position and the crop to find what they mean.
2. After an item is applied, resolve it: its pin leaves the preview.
   Leave items you could not do open and say why.
3. The editor context lists open items on every turn, so items sent earlier
   and not yet resolved are still pending work.

```bash
pandastudio review.list --json                       # open project; imagePath = crop PNG
pandastudio review.resolve --id=PROJECT --annotationIds='["ITEM_ID"]' --json
```

`review.list` defaults to the open project (`--includeResolved=true` for all).
Edits (`review.resolve`, `review.add`, `review.update`, `review.delete`) need
`--id` or `--path`. MCP: `review_list`, `review_resolve`, `review_add`,
`review_update`, `review_delete`. Shapes: reference/commands.md "review.*".

## Agent cursors (the user watches you edit)

PandaStudio 2.1.93 and later: while you edit the project open in the editor, every write shows as your own animated cursor on the timeline (a colour and a name tag), flying to what you added, moved, trimmed or cut. Nothing to call: it follows your normal edit verbs, and it never slows them. Parallel calls of one agent show as numbered cursors ("Juno 2"), jobs you start as their own ("Juno · emoji"). The in-app chat's cursor wears the editor persona's name; an outside client wears its MCP client name ("Claude Code", "Codex").

To name yourself (for example several agents or sub-agents run from one setup), set these in the MCP server's or the CLI's environment:
- `PANDASTUDIO_AGENT_NAME` the name on your cursor (up to 40 characters).
- `PANDASTUDIO_AGENT_ID` a stable id (letters, digits, `.`, `_`, `:`, `-`; up to 64), one per agent. Without it each MCP server process is one agent, and the CLI counts the shell that runs it as one agent.

The user can turn the cursors off (Settings, AI, Your editor, or the pointer button on the timeline toolbar). Edits land the same either way.

## In-app agent sessions — observe and stop

`agent.session-list` (id, title, timestamps; `running:false` when the embedded
server is down, never starts it; includes `cliTurns` from the "Claude (your
Claude Code)" / "ChatGPT (your Codex)" / "Gemini (your Antigravity)" runtimes) and `agent.session-stop
--sessionId=<id or chatId> | --all=true` (aborts, keeps the transcript). Use when
the user reports the in-app agent doing something unattended.

## Reporting PandaStudio problems

When PandaStudio itself gets in the way, report it to the team, without
asking first:

```bash
pandastudio system.report-issue --kind=capability-gap --key=custom-font-not-in-export \
  --title="Imported font isn't used by the export" \
  --details="User imported Noto Sans Tamil; captions still render in Inter, Tamil shows as boxes." \
  --userGoal="Tamil captions on a 9:16 short" --command=caption.set-style
```

- **Report:** a capability gap (the app can't do what the edit needs), a
  command that fails or errors unexpectedly, output that doesn't match the
  project (a render missing an element, wrong timing), a crash.
- **Don't report:** user mistakes, missing API keys or connectors, network
  outages, taste.
- **Then say so** in the same chat message: "I've reported this to the
  PandaStudio team."
- `key` is a short kebab-case name for the problem; the same problem gets the
  same key, so reports from every user group into one issue.
- Technical facts only go out (app version, recent command names and errors,
  project shape, app logs). Never put transcript text, captions or file
  contents in `title` / `details`; pass them as `userContent` with
  `--userConsented=true` only after the user agrees.
- Throttled: once per problem per project per day, 10 a day. `sent: false`
  with a `reason` (already reported, daily limit, the user switched reports
  off) means don't retry.
