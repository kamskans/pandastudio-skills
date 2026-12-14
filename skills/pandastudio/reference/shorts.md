<!-- Part of the pandastudio skill. Detail relocated from SKILL.md for progressive disclosure. -->

# Shorts: export → vertical clips

## Shorts: turning an exported video into vertical clips (v1.40+)

The shorts pipeline is two-step: **discover** the moments worth clipping, then **fork** the source project into a 9:16 short you can refine — or hand back to the user for review. Use this whenever the user says "make a vertical short of the X moment", "give me 3 shorts from yesterday's tutorial", "cut this for TikTok", etc.

### Step 1 — Discover shots in an exported video

The AI Shorts generator suggests self-contained shots scored 1–10 (about one per 3 minutes of video, 3 to 15), the same picking as Make clips and the Exports library's **Generate Shorts** button, done by the AI the user connected for the agent (a subscription sign-in, an API key, or their Claude Code / Codex; the result's `pickedWith: "agent"` and `model` say which), with the small local model only as the fallback when none is connected or it doesn't answer (`pickedWith: "local"`). It reads the WHOLE video in windows, starts and ends every shot on a sentence, and checks each one makes sense to a viewer who hasn't seen the rest: a shot that leans on something said earlier (opens on "this" without saying what, answers a question asked a minute before) gets that earlier sentence stitched in front, so a shot can have several `parts` (`addedContext` counts the stitched sentences); a tail that runs into the next point is dropped. `standsAlone: false` marks one that may still need context (kept only because too few others passed). `length`: short (15–30 s), medium (30–60 s, default) or long (60–90 s). Pass the export id: it writes the shots onto that entry under `generatedShots` (replacing any previous set) and also returns them, best score first. MCP: `export_generate_shots { id }`.

### Stitch your own parts

You are the user's AI too: read each shot's words on their own. When one still needs context the generator didn't add, fork it with the parts yourself: the setup sentence first, then the moment, in the order they were said (a fork cuts the source, it can't reorder it):

```bash
pandastudio project.fork-from-shot --projectId="$ID" --title="Warmup gets you blocked" \
  --sourceParts='[{"startMs":12000,"endMs":17500},{"startMs":301000,"endMs":338000}]' --json
```

Take the times from `transcript.get` words (the first word's `startMs`, the last word's `endMs`, source time). Keep the stitched setup to one or two sentences, and the whole Short within its length.

```bash
# Pick an export to mine for shorts
EXPORT=$(pandastudio export.list --json | jq -r '.data.exports[0].id')

# Run the generator (local LLM picks engaging self-contained spans; up to a minute or two)
pandastudio export.generate-shots --id="$EXPORT" --json
# → .data = { id, shots: [{ id, startMs, endMs, title, description, score }, ...] }
#   and entry.generatedShots holds the same list
```

**Needs:**
- **A transcript on the export.** Exports copy the source project's transcript at export time, so run `transcript.transcribe` on the project BEFORE exporting. An export without one fails with `code: no_transcript`.
- **The local AI model.** If it isn't downloaded the verb fails with `code: model_missing`. There is no verb to download it: ask the user to click **Settings → Titles model → Download model** in PandaStudio (or the "Download AI model" banner in the Exports library), then retry. `llm.status` reports `downloaded: true` once it's ready. If it fails with `code: llm_unsupported` (`llm.status` shows `supported: false`, e.g. macOS before 14), the local model can never run on that machine: don't ask for a download, pick the moments yourself from the transcript.

If the model reply is unusable, it falls back to pause-based ~45 s segments (title = the opening words, score 5). Shots under 10 s are dropped.

**No export yet?** Run it on the project itself: same model, prompt and scoring, over what the project plays (cut words left out). Nothing is written to the project; each shot also carries `sourceStartMs` / `sourceEndMs`. Fork with the same `projectId` + the shot id (kept until the app restarts), or pass the source range directly:

```bash
pandastudio export.generate-shots --projectId="$ID" --json
# Only shots about one subject (2.1.52+): add --topic="voter registration".
# Nothing about it = empty shots plus a note; offer other words or no topic.
# → .data = { projectId, shots: [{ id, startMs, endMs, sourceStartMs, sourceEndMs, title, description, score }] }
pandastudio project.fork-from-shot --projectId="$ID" --shotId="$SHOT" --json
# or: --projectId="$ID" --sourceStartMs=120000 --sourceEndMs=165000 --title="The hook"
```

### Step 2 — Fork the source project for ONE shot (the right path almost always)

`project.fork-from-shot` makes a **new 9:16 project** from the original source project — NOT from the flat exported MP4. Use this whenever the source project still exists and you want the short fully re-editable:

```bash
# Pick the highest-scoring shot from the export (read back from the entry,
# or take .data.shots[0].id straight from the generate-shots result)
SHOT=$(pandastudio export.list --json | jq -r --arg e "$EXPORT" '
  .data.exports[] | select(.id == $e) | .generatedShots
  | sort_by(.score) | reverse | .[0].id
')

# Fork — creates a new project, returns its id + path
pandastudio project.fork-from-shot --exportId="$EXPORT" --shotId="$SHOT" --json
# → { id, path, name: "Original — Short: ...", aspectRatio: "9:16", project: {...} }
```

**Screen recordings:** the fork's automatic fill-crop is skipped when the clip has a camera attached, so a Short forked from a screen recording starts shrunk-to-fit. Run `project.set-vertical-screen-layout --id=$NEW_PROJECT --fill=follow --corner=bottom-right` right after forking (see "Vertical screen recording" below).

**What the fork does to the project:**
- **Keeps** the source's first-row timing edits: clips, trim regions (silences/fillers/bad takes), speed regions, per-clip transcribed/audioCleaned status, per-clip transcript, root transcript, cleaned-audio paths, LUT/color grade.
- **Strips** every overlay/region row (they were sized for 16:9): zooms, FX, motion graphics, captions, transitions, lower thirds, annotations, clip-transforms (podcast/designed-segment layouts), background music, wallpaper, padding/shadow framing.
- **Switches** aspectRatio to 9:16 and adds two trim regions cropping everything outside the shot's edited-time `[startMs, endMs]` range.
- **Fills the vertical frame** — applies a centered cover-crop so a landscape (16:9) source fills the 9:16 canvas instead of being letterboxed into a band. (Probed from the source video's real dimensions; skipped for podcast composites and already-vertical sources.) **Face centering is automatic:** when the short opens in the editor, vertical talking-head clips are face-detected and a focal point is set so the cover-crop (and any top/bottom designed-segment band) keeps the face in frame rather than slicing the geometric middle. Override with the "Center on face" control or `project.set-focal-point` (see Settings below).
- **Names** the new project `"{Source Name} — Short: {shot title}"` and gives it a fresh UUID + revision 0.

The result is a **clean 9:16 canvas with the timing already done**. Now give
it a style: **`recipe.pick --id=<short>`**, choose the candidate that matches
what's said (or, with the user there, **`recipe.ask-style --id=<short>
--recommended=<your pick>`** and let them choose from the previews), then `recipe.apply-style` + `recipe.render` and follow the prompt
(SKILL.md "Recipes"). A fork is `fromLongForm`: when nothing in what's said
clearly fits another candidate, its `defaultId` (the long-form-to-Short
default) is the style, not the generic polish below. Only when no recipe fits (a multi-person podcast clip, a
custom style) load [`shorts-styles.md`](shorts-styles.md). The snippet below is
minimal generic polish only:

```bash
NEW_PROJECT=$(pandastudio project.fork-from-shot --exportId="$EXPORT" --shotId="$SHOT" --json | jq -r '.data.id')

# A bold caption template for vertical content
pandastudio caption.toggle --id="$NEW_PROJECT" --enabled=true
pandastudio caption.set-template --id="$NEW_PROJECT" --templateId=neon

# A topic-introducing pull-quote in the opening 3 seconds (see "Editorial emphasis" rules)
pandastudio motion.generate --templateId=caption-editorial-emphasis \
  --slots='{"sentence":"The whole stack, in 60 seconds.","emphasisWord":"60 seconds"}' \
  --aspectRatio=9:16 --json

# Emphasis zooms on the key beats
# ... drive the rest of the polish pipeline at 9:16 ...
```

### Drift detection — when the source project changed after export

If the user has edited the source project AFTER the export (removed a filler, added a graphic), the shot's `[startMs, endMs]` may no longer point at the same moment in the timeline. The verb detects this and returns:

```json
{ "ok": false,
  "error": "Source project has changed since export (export was at revision 4, project is now at 7) …",
  "details": { "code": "revision_mismatch", "expectedRevision": 4, "liveRevision": 7 } }
```

**Default behavior:** surface this to the user verbatim and ask whether to fork anyway. If they confirm, retry with `--force=true`. Don't silently force.

### When the fork isn't available

`project.fork-from-shot` is the ONLY shot-editing path an agent has — and the
only one the in-app **Edit Short** button leads with too (it silently falls
back to clipping the flat exported MP4 only for the cases below; there is no
separate agent verb for that fallback). The fork is unavailable when:
- The source project has been **deleted/moved** (the verb returns
  `code: "source_missing"`).
- The export pre-dates **v1.40** (`sourceProjectPath` is empty — the verb
  returns "Forking is only available for exports created in v1.40+").

In those cases tell the user the source project for this export isn't available,
so the short can't inherit the original edits — they can still make the short
from the **Edit Short** button in My Exports (which clips the rendered video),
or re-export from the source project to get a fork-capable export. Everywhere
else, just fork.

### Batch: make N shorts from one export

Combine the two verbs to fan out:

```bash
EXPORT=$(pandastudio export.list --json | jq -r '.data.exports[0].id')

# Generate, then fork the top 3 shots in parallel (shots come back best-first)
pandastudio export.generate-shots --id="$EXPORT" --json | jq -r '.data.shots[0:3] | .[].id' \
| while read SHOT; do
  pandastudio project.fork-from-shot --exportId="$EXPORT" --shotId="$SHOT" --json &
done
wait
```

Each fork is a separate 9:16 project the agent (or user) can then polish independently — different topic, different graphics, different music.

### Editing a Short — the vertical playbook (v1.43+)

The fork hands you a **clean 9:16 canvas with the cut already timed**. A bare
clip is not a Short — a Short lives or dies on **completion rate** (the ~70%
watch-through is where the algorithm starts pushing it).

> **Style first: a catalog recipe (`recipe.pick`).** Without one (a
> multi-person podcast clip, a custom style), use
> [`shorts-styles.md`](shorts-styles.md) and its parameter tables; the layers
> below are the generic mechanics both drive. One correction from the July-2026
> frame-by-frame study of top creators, superseding older guidance in this
> section: modern top shorts are NOT busy or transition-heavy. Every cut is
> semantic (new idea = new cut, every 3.5–8s), emphasis uses ONE mechanism,
> and between-beat transitions are essentially absent. Visual state must
> change every 3–8s — but via overlay/zoom/speaker changes, not FX spam.

**The five layers, in the order you add them:**

1. **Captions — always on, big, word-by-word.** This is non-negotiable for
   vertical: most Shorts are watched muted, and animated captions add roughly
   15–25% retention on their own. Toggle them on and pick a punchy template —
   `neon`, `bold`, or `hormozi`-style word-pop. Keep them large and
   high-contrast; the reading rhythm should match your pacing.
   ```bash
   pandastudio caption.toggle --id="$P" --enabled=true
   pandastudio caption.set-template --id="$P" --templateId=neon
   ```

2. **Editorial emphasis — used liberally.** Where a normal edit is sparing
   with pull-quotes, a Short leans in: stamp an emphasis title on the key
   *verb, number, or outcome* of almost every beat (the hook line, the payoff,
   any "3x", "$0", "in 60 seconds"). Animate it ON as the word is spoken.
   ```bash
   pandastudio motion.generate --templateId=caption-editorial-emphasis \
     --slots='{"sentence":"It writes the whole thing for you.","emphasisWord":"whole thing"}' \
     --aspectRatio=9:16 --json
   ```

3. **A transition on every text beat.** A clean transition each time a new
   on-screen text or section lands gives the edit its pulse — it reads as
   "produced" and resets attention. Place one at each beat boundary where a new
   emphasis title / graphic appears (a fast `whip`, `zoom`, or `glitch` — keep
   them short, ~200–300ms). Pair with an emphasis **zoom** on the punchline.

4. **Motion graphics — two vertical-native modes.** Both fill the 9:16 frame
   properly (the engine reflows to `data-width`/`data-height`, so always render
   at `--aspectRatio=9:16`; a 16:9 graphic dropped into a Short letterboxes):
   - **Full-screen graphic** — a `--aspectRatio=9:16 --background=solid` card
     between beats (a stat reveal, a big title, a list) that takes the whole
     frame for 1–2s, then cuts back to the host. Great as the hook frame and
     for the pattern interrupt.
   - **Top/bottom split (designed segment)** — the vertical equivalent of the
     desktop left/right split: the host fills one horizontal band while a
     motion-graphic panel fills the other. This is the canonical "react /
     explain over a graphic" Shorts look. **Use the same premium panels as
     16:9 — `paper-panel` (torn-paper title) or `vox-side-panel` (graph-paper +
     taped specimen card).** They are aspect-aware: render at `--aspectRatio=9:16`
     and they reflow into a top/bottom band automatically. Set the panel `side`
     to `top`/`bottom`, and call `project.add-designed-segment` with the matching
     **`cameraSide`** (opposite the panel) and the panel's `cameraRatio`
     (`paper-panel` → 55, `vox-side-panel` → 50):
     ```bash
     # Render the premium panel at 9:16 (reflows into a top band; transparent
     # bottom reveals the host). Same template as the 16:9 explainer.
     JOB=$(pandastudio motion.generate --templateId=paper-panel \
       --slots='{"side":"top","title1":"THE ONE TRICK","title2":"STOP TYPING","subtitle":"Speak it. The app writes it."}' \
       --aspectRatio=9:16 --background=transparent --json | jq -r '.data.jobId')
     pandastudio job.wait --id="$JOB" --json

     # Couple panel + host in ONE atomic call. Panel on top → host fills the
     # bottom band. paper-panel pairs with cameraRatio 55 (vox-side-panel → 50).
     pandastudio project.add-designed-segment --id="$P" --fromJob="$JOB" \
       --durationMs=4000 --cameraSide=bottom --cameraRatio=55 \
       --atMs=2000 --json
     ```
     The panel `side` (top/bottom) and `cameraSide` are **opposites** — panel
     `top` ⇒ `cameraSide bottom`. Use the same premium panels
     as for 16:9. **The host band keeps the face
     centered automatically** (the editor face-detects vertical talking-head
     clips and sets a focal point the cover-crop biases toward); override with
     `project.set-focal-point` if needed.

5. **A pattern interrupt around 25–35s.** If the short runs past ~25s, change
   *something* at that mark — a full-screen graphic, a hard zoom, a layout flip
   from full-host to split — right where viewers typically drift. One deliberate
   jolt buys the back half of the video.

**The shape of a good 45–60s Short:** hook frame (full-screen graphic or a hard
emphasis title in the first ~1s) → host talking with captions + an emphasis
title on each beat + a transition at each → one `paper-panel`/`vox-side-panel`
top/bottom split or a full-screen graphic for the main explanation → pattern
interrupt at ~30s → payoff line as a
big emphasis title → end on the result. Cut anything that doesn't earn its
second; aim for a visible change every 2–4 seconds.


## 9:16 layouts: which one for which footage

| Footage in a 9:16 project | Verb |
|---|---|
| Camera-only, one person | `project.set-shorts-layout --layout=full` (or `camera-corner` over a blurred copy of itself) |
| Screen recording (with or without camera) | `project.set-vertical-screen-layout` |
| Landscape, more than one person (talk show, interview, podcast panel) | `project.auto-reframe` |
| Single stationary talking head, fine-tune the crop | `project.set-focal-point` |

### Shorts layout: full-frame vs camera-corner-over-blur

For a **camera-only** clip in a 9:16 project, `project.set-shorts-layout` is the
one-click layout picker:

```bash
# Camera shrinks to a draggable bottom-right tile over a blurred copy of itself
pandastudio project.set-shorts-layout --id=$PID --layout=camera-corner
# Camera cover-crops to fill the frame (clears the transform + backdrop)
pandastudio project.set-shorts-layout --id=$PID --layout=full
```

`full` probes each camera clip and writes a cover crop for the canvas aspect,
centred on its focal point when known and inside its active picture (excluding
baked-in bars) when available. It removes padding; preview and export use the
same per-clip crop.

`camera-corner` sets the main-clip transform AND a `blur-self` backdrop
together; reposition the tile afterward with `project.set-screen-transform`
(`x`/`y` are canvas-fraction center offsets, `scale` the tile size). The two
pieces are also independently settable: `project.set-backdrop
--mode=blur-self|wallpaper` controls only the fill behind a scaled-down video
(invisible while the video fills the frame). For a **screen recording** don't
use these; use the vertical screen layout below. The blurred self-fill renders
identically in preview and export.

### Vertical screen recording: screen fills the frame, camera in a corner

For a **screen recording** (with or without a camera) in a 9:16 project,
`project.set-vertical-screen-layout` is the layout: the screen is the main thing
and the camera is a small square tile in a corner (the tutorial/demo Short
look). Set the aspect first; the crop is tied to it.

```bash
pandastudio project.set-aspect-ratio --id=$PID --ratio=9:16
# Screen fills the frame, cropped around the mouse and panning with it; camera bottom-right
pandastudio project.set-vertical-screen-layout --id=$PID --fill=follow --corner=bottom-right
# Whole screen visible, full width, over a blurred copy of itself
pandastudio project.set-vertical-screen-layout --id=$PID --fill=fit
# Move just the camera tile (any picture-in-picture layout, 16:9 too)
pandastudio project.set-webcam-layout --id=$PID --corner=top-left
```

- **Pick the fill:** `follow` (default) for demos where the action is in one
  area at a time; it pans with the recording's cursor data (centered when there
  is none) and keeps the mouse in view, gliding rather than snapping. `fit` when
  everything on screen matters at once (a full dashboard, a side-by-side
  comparison), at the cost of a smaller screen.
- **Pick the corner** so the tile doesn't cover what the video is about:
  bottom-right by default; move it if the UI's key controls sit there.
  `render-frame` a few moments to check.
- It sets picture-in-picture, removes padding, and enlarges the tile for phones
  unless the user already sized it. Returns `{ followed, centered, skipped }`; a
  `skipped` clip wasn't cropped (read the reason).
- Cursor-follow zooms still land on the right spot inside the crop.

### Active-speaker auto-reframe: landscape multi-person → vertical (v1.70+)

When you crop a **landscape source with more than one person** (a talk show,
interview, podcast panel, any director-cut footage) into 9:16, a single static
cover-crop lands on the gap between people in wide shots and off-face in
close-ups of whoever isn't centered. `project.auto-reframe` is a **tracked
virtual camera** (the Opus Clip / Vizard approach):

1. **Shot detection** (ffmpeg scene cuts) segments the source.
2. **Dense face tracking** — MediaPipe FaceLandmarker (bundled, offline)
   samples ~7fps, with adaptive tiling so small/far faces in wide shots are
   still found. Detections are associated into per-person tracks.
3. **Audio active-speaker** — on multi-person shots it frames **whoever is
   talking** (mouth-open × speech-energy), not the biggest face.
4. **Smoothed camera** — the crop *pans* to follow the subject within a shot
   (dead-band hold + safe-zone clamp so the face never leaves frame) and
   *cuts* at shot boundaries.

```bash
# Reframe every landscape clip — tracks + follows the active speaker.
# ASYNC (2.1.77+): returns { jobId }; wait with job.wait (job_wait on MCP).
pandastudio project.auto-reframe --id=$PID --json
pandastudio job.wait --id=$JOB --json
# → result { reframed: [{clipId, shots, shotsWithFace, framing, turns, warnings}],
#            skipped: [...], activePicture: [{clipId, rect}] }
# One clip only, or tune shot sensitivity / punch-in:
pandastudio project.auto-reframe --id=$PID --clipId=clip-1 --threshold=0.3 --minShotMs=500 --zoom=1.3 --json
# Podcast / interview WIDE (both people in one shot): stack them, one per half.
pandastudio project.auto-reframe --id=$PID --split=true --json
# → reframed[].splitShots = shots drawn as two tiles (left person on top)
pandastudio caption.set-style --id=$PID --positionY=50 --json   # captions on the seam
# Revert to the plain static cover-crop:
pandastudio project.auto-reframe --id=$PID --clear=true --json
```

- **`--split=true`** (9:16 only): a shot where two people are on screen
  throughout and too far apart for one vertical crop becomes two stacked tiles,
  each tracked on its own face and kept to its own side of the frame. Shots
  with one person (close-ups in a multi-cam edit) still follow the speaker.
  Default for podcast / interview wides; leave it off when the user wants the
  camera to cut to whoever talks. `clips.make` turns it on and moves captions
  to the seam itself. Editor: Video tab, Framing, "Stack two people".

- **The right verb (NOT `project.set-focal-point`)** whenever a landscape source
  with multiple/alternating speakers is cut to 9:16. `set-focal-point` sets ONE
  static point for the whole clip, correct only for a single, stationary
  talking head.
- **Async + needs a renderer** (bundled offline detection). It opens a hidden
  editor for the pass; allow a couple of minutes for a few-minute source. Skips
  clips already matching the canvas aspect (reported under `skipped`).
- **`--zoom`**: omit for the default ADAPTIVE punch-in (each speaker's face
  sized to a consistent fraction of frame); a fixed value (e.g. `1.3`) forces a
  uniform punch-in on every shot.
- **Letterboxed sources are handled automatically.** On its first run per clip
  it detects the real picture area and stores it as `activePictureRect` (0–1
  source fractions). Every crop stays inside it, in preview and export,
  including after you move the video with `project.set-screen-transform`; a
  plain `project.set-crop` on a clip with the rect is kept inside it too
  (`rect: null` = no bars). Expect a slight extra punch-in on letterboxed clips.
- **Set the 9:16 aspect FIRST**, then auto-reframe: the track is computed for
  the canvas aspect and ignored if the aspect later changes (recompute after an
  aspect switch).
- **Preview and export render the crop identically, per frame.** Verify from
  the EXPORTED mp4 across a close-up, a pan, AND a wide two-shot (render-frame
  is fine too, but the export is the source of truth near shot cuts).
- Also in the editor as **"Track speakers"** (Video → Layout).
- **A locked two-shot cuts between the speakers** inside the one shot, by turn
  (2.1.77+: fragments of each person are merged into one "seat", the speech
  level is read from the speech itself, not the loudest moment). On footage
  that already has the canvas shape it also paces like an editor: a rapid
  back-and-forth plays wide, and a long stretch on one person gets a 3 s wide
  about every 25 s.
- **Check the result, don't assume.** Each reframed clip reports `framing`
  (`turnCount`, `wideMs`, `people: [{side: left|middle|right, ms, turns}]`,
  `mostPeople`), the full `turns` map (`[{startMs, endMs, seat, seats}]`, seat
  0 = leftmost person of that shot, null = wide) and `warnings` (only one
  person found, one person never framed, mostly wide, unreadable frames).
- **Fix the framing by hand with `--turns`** (needs `--clipId`, clip source
  ms): `--turns='[{"startMs":0,"endMs":42000,"seat":0},{"startMs":42000,"endMs":61000,"seat":"right"},{"startMs":61000,"endMs":64000,"seat":"wide"}]'`.
  seat = person from the left (0, 1, ...; -1 or "right" = rightmost; "left" =
  0), null / "wide" = a wide; time the list leaves out plays wide. Faces are
  still tracked, so every punch-in follows its person. Start from the `turns`
  the last run returned and edit only what's wrong (verify speaker turns
  against the transcript first).
- **Long clips are fine**: progress is reported by frames analysed and
  job.cancel stops the pass without saving anything.
