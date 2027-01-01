# Editing tools: transcript cuts, visual edits, native motion

Read for cutting by words, zooms, trims, speed, crop, layouts and keyframes on footage.

## Transcript-based editing — PandaStudio's signature feature

Edit by deleting words: every deletion becomes a trim region the export skips.

### The full edit loop

`project.read` (clipStates) → `transcript.transcribe` (only untranscribed
clips; async) → `transcript.get` (words with source `startMs` and
`editedStartMs`; the default compact format, a window with `--fromMs --toMs`
(edited ms) or `--format=text` for reading; `transcript.search --query` for
phrases; never re-dump the whole transcript) → `transcript.remove-fillers` → `transcript.remove-silences`
(`--paddingMs` keeps a margin around words) → `transcript.find-replace --find
--replace [--preview=true]` for STT errors (never project.read → edit JSON →
save) → `transcript.delete-words --wordIds` / `transcript.search --query` for
phrases → `transcript.restore-words` to undo. `transcript.get` still lists
deleted words (check `trimsAdded`). Word fixes survive re-transcription and
text edits never move cuts. Matcher caveats, find-issues severity and the fix
store: [`reference/transcript-editing.md`](transcript-editing.md).

### Audio cleanup, background audio, music, and color grading

**Enhance voice** (`audio.enhance --id=$ID [--strength=light|natural|strong]
[--keepBackground=true] [--echo=true] [--restore=true] [--clipId]
[--source=host|guest|guest-2] [--reference=<clipId or file>]`, async:
`job.wait`) is THE audio cleanup step, one call: noise removal, coughs and
bumps out of pauses, mouth-click repair, broadcast tone, boom control, level
riding (it lifts very quiet speech too), de-esser, quieter pauses, -16 LUFS /
-1 dBTP. `light` (default) is a gentle tidy (noise removal that keeps a little
room between phrases, automatic gentle echo reduction, no gating) and with
Studio mic sound it is the best-sounding setup; `natural` is the full chain
with quieter pauses; `strong` is assertive broadcast processing, only when the
user asks for it (never pick `strong` yourself).
`--keepBackground=true` keeps the room (no noise removal, event remover or
pause expander) for vlogs, ambience and gameplay; level, tone and loudness
still run. A stereo source keeps its stereo (game audio panned left/right,
music, ambience): the result says `channels: 2`, or `channels: 1` with
`monoReason` (`one-channel`, `dual-mono`, `silent`, or `studio-mic` when
`--restore=true` rebuilt the voice). With `--keepBackground`, Studio mic sound
is off unless you pass `--restore=true` (it rebuilds the voice without the
room).
`--echo=true` adds Reduce echo (late-reverb suppression). Enhance voice already removes room echo with the Studio AI model; only use `--echo` when the result reports the model did not run (fallback) (`denoiser: deepfilternet3`, or `--keepBackground`). When the model
runs, `--echo` is skipped and the result says `echoSkipped:
"ai-model-removes-echo"` with `echoSkippedReason`: stacking both makes the
voice sound electronic. Light has its own gentle automatic echo stage instead
(on only in echoey rooms, reported as `echo.auto: true`). Podcast clips are processed per speaker. `--reference` makes this take
sound like another clip or file (two takes, two speakers). Every run starts
from the original media, so running it again replaces the result; `--off=true`
restores the original audio. The job result has `before` / `after` per source
(`integratedLufs`, `loudnessRangeLu`, `truePeakDbtp`, `speechToPauseDb`,
`balanceDeviationDb`): tell the user the headline ("-24 to -16 LUFS, pauses
12 dB quieter"). `project.read` shows `voiceEnhanced` per clip (a project
cleaned before 2.2 reads as `light` with `legacy: "clean"`).
A screen recording made with both the microphone and System audio keeps them
apart (the mix plays; the mic and the system audio are tagged stems inside the
file): Enhance voice cleans only the mic and mixes the computer's sound back
untouched, and the result says `systemAudioKept: true`. Older recordings (and
any file whose voice and background are one track) are processed whole.
**Original voice** (`project.add-original-voice --id=$ID --atMs --durationMs`,
returns `regionId`; `project.remove-original-voice --regionId`; ids in
`editor.enhanceOffRegions`) turns Enhance voice off for a stretch: the main
track plays its original audio there, enhanced everywhere else. Use it when
the enhancement hurts part of a take (a video or song playing in the room that
the denoiser eats, a laugh, a sound effect). Edited-timeline ms, follows its
words through later cuts like a mute region; only enhanced clips change (run
`audio.enhance` first); preview and export match. The app's timeline "+" menu
calls it "Original voice here".
The noise-removal engine is automatic: the studio model (MossFormer2) once the
app has downloaded it in the background, DeepFilterNet3 before that, offline,
or if the studio model fails (`denoiser` / `denoiserReason` in the result).
`--restore` is Studio mic sound (the app's name for it; a one-time download):
it rebuilds a fuller, studio-like voice. Leave it unset: it is then ON on Apple
silicon Macs with macOS 14+ (Light + Studio mic sound is the default there)
and off on Windows and Intel Macs. Pass `--restore=false` only when the user
asks; `--restore=true` on Windows / Intel Macs only for a thin, muffled or
call-quality voice (laptop or webcam mic, phone, Zoom). It runs on every
computer: TF-Restormer on Apple silicon Macs with macOS 14+
(about half the recording's length), AP-BWE on Windows and Intel Macs (on the
CPU, faster than real time). Both rebuild laptop, webcam and call mics (an
8 kHz band) and phone lines (a 4 kHz band); a recording that is already full
band comes back unchanged.
**Long recordings: say the time first.** `audio.enhance` answers with
`estimate` before it runs (`estimatedMs` / `estimate` on THIS computer, from its
measured speed; `--dryRun=true` returns only that). Studio mic sound is most of
a long run: two 44-minute podcast tracks take about an hour with it and about
16 minutes with `--restore=false`. When `estimate.advice` is present, tell the
user both times and offer `--restore=false` (the fast option for long podcasts
on decent microphones; Studio mic sound matters for thin laptop, webcam or
call audio). With no one to ask, keep the default and report the time.
The result's `restoreEngine` says which model ran.
Aliases kept for older recipes: `audio.clean` = enhance `--strength=light`
(`--echo` passes through, same rule: skipped when the Studio AI model ran); `audio.reset-clean --id=$ID --clipId=clip-1` =
`--off` on every source of that clip (omit clipId for all clips).
`audio.normalize --id=$ID --clipId=clip-1 --targetLufs=-16` is loudness only
(skips enhanced clips, which are already at -16 LUFS).
`audio.probe` reports `integratedLufs`, `tooQuiet`, levels and every silence
span (paged: `--startMs --endMs --offset --limit`) without exporting;
`audio.audition` listens to spans (breaths, clicks, room tone, speech at the
edges) so pause edits can be gated on what is actually audible.

 `project.add-audio` / `project.remove-audio` (music, SFX,
VO; `--fadeIn/--fadeOut`, `--ducking=true`; retime or re-fade a placed track
with `project.update-region --regionType=audio-overlay`, same `fadeIn/fadeOut`
names), `project.set-clip-volume` (balance
clips, 0–2), mute a stretch without cutting the picture
(`project.add-mute-region` / `remove-mute-region`), bleep a word instead
of cutting it (`project.add-bleep --wordIds='[...]'`: silenced, a tone of
exactly the word's length, captions show `d***`; `update-bleep` for sound /
volume / nudges, `remove-bleep`; see
[`reference/audio-color-music.md`](audio-color-music.md) "Bleeps"), ducking
(`project.set-audio-ducking --regionId [--amountDb --source=transcript|energy]`),
voiceover carve (`project.set-audio-carve --trackId [--amount --lowHz --highHz]`),
per-track FX racks (`project.set-audio-fx --trackId|--main --fx`), mix group
gains (`project.set-audio-buses --voice --music --sfx`),
volume automation (`project.set-volume-keyframes --target=clip|audio|overlay`,
`add-volume-keyframe`, `remove-volume-keyframe`), composed soundtracks with
every hit on the edit's cues (`media.compose-soundtrack`, the default for
promos, launch films and motion pieces:
[`reference/soundtrack.md`](soundtrack.md)), bundled / generated music
(`asset.list-music`, `media.generate-music`: beds under long talking-head
videos), SFX (~190 bundled:
`asset.list-sounds --category=ui|notification|motion|digital|impact|typing|outcome|ambience`
or `--tag`; place many timed cues in one call with `project.add-sound-cues
--group=sfx --cues='[{"sound":"ui-click-soft-1","atMs":1200,"volume":0.5}]'`,
re-run with the same group to replace them; `media.generate-sound-effect` only
when nothing fits) and colour (measure with `project.analyse-color`, then `project.auto-color`
or `project.match-color --referenceClipId=...` for several cameras, then
`project.set-clip-grade` for the look, wheels, curves, HSL; `--target=camera`
grades the camera separately). "Add a filter to my camera", "make me look
warmer / softer", "smooth my skin", "black and white me" = a camera filter,
not a grade: `project.set-camera-filter --id=$ID --look=warm|cool|natural|vivid|soft|studio|film|bw
[--intensity=0..1] [--smooth=0..1]` (no clipId = every clip with a person on
camera; finds the camera layer itself: the camera of a screen + camera clip,
the main video of camera footage, every person of a podcast clip;
`--participant=guest-2` (index, speaker id or label) sets one person, so each
guest can have their own look). `--smooth`
is touch up (skin smoothing that keeps eyes and edges sharp; 0.3-0.5 looks
natural, never above 0.7 unasked); `--look=none` keeps only touch up,
`--reset=true` clears. It runs after the colour grade, so fix flat footage with
set-clip-color first. Looks: `asset.list-camera-filters`; project.read shows
`clipStates[].cameraFilter` (podcast clips: `.participants` by speaker). Needs PandaStudio 2.1.67+. Detail + sound design + loudness:
[`reference/audio-color-music.md`](audio-color-music.md).

**Lighting the person** ("my lighting is bad", "make it moody", "add a rim
light", "teal and orange", "make it night", "light me like the background"):
virtual lighting, live in the preview, nothing to download. "Fix my
lighting" = `project.relight-auto --id=$ID` (reads each shot: key on the side
the real light comes from, room at about a third of the face, colour cast
taken out; returns the reasons, tell the user them). A named mood =
`project.set-relight --id=$ID --look=classic|soft-window|moody-rembrandt|rim-teal-orange|night-practical|neon-creator|butterfly-beauty|split-drama`
(`asset.list-relight-looks`), then tune: `--amount=0..1`,
`--keySide=left|right`, `--lights='[{"id":"rim","role":"rim","az":150,"color":"#00c8ff","intensity":1.2}]'`
(merged by id; az -90 frame left, 90 right, 180 behind), `--background='{"level":0.4,"wash":{"color":"#ff6a00","amount":0.5}}'`,
`--keys='[{"ms":0,"amount":0},{"ms":8000,"amount":1}]'` (day to night,
clip source ms), `--reset=true` removes it. With a studio background
(`project.set-speaker-background --mode=image`), `project.relight-match-background
--id=$ID` lights the person like the plate. `project.analyse-lighting` reads a
shot without changing it. Lamps that should light the room by its real
shape (a desk lamp on the desk): `--depth=room` (opt in, downloads a 27 MB
model once; `media.bake-depth --id=$ID` bakes it ahead as a job, then check).
Always check one frame with project.render-frame.
Podcast clips, stills and screen recordings without a camera can't be lit.
Needs PandaStudio 2.1.94+. Detail: [`reference/audio-color-music.md`](audio-color-music.md).

**Cutting to the beat** (music-driven Shorts, B-roll / photo montages, a
launch film cut to a track): `audio.detect-beats --id=$ID [--regionId=audio-N]
[--fromMs --toMs]` returns the music track's beats on the EDITED timeline
(`beatsMs`, `downbeatsMs` = bar starts, 4/4 estimated, `tempoBpm`,
`confidence`); it follows the track's trim, in-point and loop, runs locally and
is cached per file (first call on a song: a few seconds). For a montage use one
call: `project.place-on-beats --id=$ID --regionIds='["overlay-3","overlay-4"]'`
(existing pictures / B-roll / clips, in play order; B-roll transitions follow)
or `--paths='["/abs/a.jpg","/abs/b.mp4"]'` (adds them full-frame, stills with a
gentle push), `--every=1|2|4` (every beat, every other beat = default, every
bar from a downbeat), `[--fromMs --toMs]` (default: the music's span),
`[--musicRegionId]` (default: the longest music track). Item i plays from cut i
to cut i+1; what doesn't fit before the end comes back in `unplaced`. Pick
`every` by tempo: above ~110 BPM every beat is frantic, so use 2 (or 4 for a
calm piece); every beat suits a fast hype cut. No beats / confidence under 0.2
= no steady beat (speech, ambience): don't force a grid. Add the music first
(`project.add-audio` / `media.generate-music`). In the editor the same beats
show as markers on the music track (timeline "Beats" toggle) and items, the
playhead and clip splits snap to them (hold Alt/Option to drag freely); the
music track's inspector has "Place on beats".

**Shared motion recipes:** use `asset.list-sound-patterns` and
`asset.plan-sound-pattern`, then apply returned cues with `project.add-sound-cues`.
See `reference/audio-color-music.md` for timing inputs and replacement groups.

**Match sound to movement, throughout the edit.** Before placing or revising
effects, read the sound map in that reference. Choose by the visible action:
rolling/ratcheting for scrolling numbers (follow their speed and stop at the
settle), one light tick/pop per entrance in a counted stagger (five people =
five cues at their actual entrance times), slides for slides, and clicks for
presses. A graphic's default stinger is a starting point; replace or silence it
when it does not fit. Keep the combined effects below narration, remove
duplicate cues, and verify the two together in preview or a short mixed export.

### Timing to speech: zooms, graphics and sound on the stressed words

For a talking head or a Short, **`project.style-edit` does this in one call**
(see "Native motion elements" below). By hand, for any styled edit (Shorts,
long-form, tutorials): first run `project.inspect-footage` (flat colour,
green backdrop, rotation: it names the verbs to run), then time the picture
and the sound to the speaker: `project.speech-map` returns the words they lean
on (edited `atMs`, `wordId`, `phrase`, `strength` 1-3, measured from the audio
in any language). Put zooms on strength 2-3, keyword graphics on the phrases
as **native motion elements** anchored to the cue words
(`project.add-motion-elements`; HTML compositions only for bespoke extras),
and call `project.compose-soundtrack` LAST to score the edit from its own
timeline (it reads the elements' sound roles; pass an HTML composition's cue
times as `cues`). Its sound effects are recorded library sounds placed as cues
(group `score-sfx`, peaks on the moments), sparse under a voice; it takes over
the graphics' and zooms' own sounds. **Changed the graphics, zooms or cuts
after scoring? Re-run it.** `project.read` returns `composedScore: { stale,
doubledSounds, reasons }` when the score no longer fits (its effects land where
nothing happens now, or a graphic plays its own sound on top), and
`export.start` warns. With a score in place, don't give new graphics their own
sound (`soundUrl`); re-score instead. Full loop, density per format and a worked example:
[`reference/speech-timing.md`](speech-timing.md).

### Native motion elements: keyword graphics drawn by the engine

Word-timed graphics the render engine draws itself (preview = export, nothing
rendered to a file, editable any time): `keyword` headline, `chip`, `stamp`,
`count` (number / range rolls up), `steps`, `slam` (+ camera kick), `behind`
(word behind the speaker), `lowerThird`, `highlight`, `endCard`, `progress`,
`iconPop`, `frame`, `sticker`, long text (`ticker`, `credits`, `crawl`) and
the **creator effects** built around the speaker (2.1.47+): `reelWall` (her
own shot tiled into the wall behind her), `cardFan` (card reveal), `orbit`,
`polaroids`, `wordWall` (a word repeated behind her), `neon`, `bloom` (colour
bloom), `scrapbook` (ransom-note letters), `keycaps` (keys falling),
`productCard` (add to cart), `scrollList` (a scrolling phone list),
`splitScreen` (three scenes), `ribbon` (glass ribbon: a glowing 3D band wound
behind her, `veil` darkening the room around her, `spheres` floating glass
spheres; it draws under the other elements on its layer), `mediaRig` (one
3D picture engine in 12 looks: `ring`, `orbitBurst`, `columns`, `trail`,
`flicker`, `toss`, `grid`, `tiles`, `corridor`, `curvedWall`, `dive`,
`tunnel`; `focus` opens or closes on one picture filling the box, `cues`
time its steps, and with `follow.frame` it fits the followed box), the interaction
and ground graphics (`link`: lines that draw in with a dot travelling along
them, for links, process flows and hubs; `cursor`: a pointer or tap dot that
glides to points, clicks, drags a thing into place; `mark`: highlight / box /
outline / underline / strike / circle on part of a picture, attached with
`content.on` so it follows the picture; `field`: a moving background, a
drifting grid, a dot field under a wave or a dot floor, `layer: "background"`
for a ground under the speaker; `steps` app cards take `toggles`, `events`
and `pointer`), `prop` (a drawn object whose named parts act the sentence
out: an envelope opens, a tank drains, reels spin, a badge lands; 22 bundled
or your own SVG drawn to the prop standard, which style.guide returns in
extraGuides for Prop Room; beats timed in ms), twin speaker stickers
(`sticker { image: "@speaker", twin: true }`), `cardStack` (news cards with tags building one by
one on their words under a heading pill, sized for the middle third of a
`podcast-three-column` section) and `chapter` (a "Chapter 2 of 3" tracker pill
beside the date and title). **Kinetic type**: `kineticText` (a short
phrase, each word on its word with `cueWordIds`: `roll` blocks rolling on
over a faint grid, `clones` a word stepping out in outlined copies, `land`
words landing big one under another with the view framing each then pulling
back, `select` typed under a caret then a pointer drags a selection back) and
`wordDrum` (2-12 words, one per beat: `wheel` on the rim of a huge wheel,
`drum` a turning drum with the middle line big, `cloud` popping in round the
speaker, far words behind her). Both follow a person (`follow`). **The default for keyword graphics** on talking
heads and Shorts. **Data, comparison and device graphics**, each item landing
on the word that says it (`cueWordIds`): `chart` (line, bars, benchmark tiers,
value bars), `table` (grid, price list with `"~$49~ $19"` strikes, rank list
that climbs), `compare` (two panels, a face-off with a stream pouring between
the sides, a before/after wipe, a swap), `device` (a capture in a phone,
laptop, browser or window with a spotlight and push-in; typed code; a
terminal; a waveform player), `document` (a script card whose sections light,
a grid of pages), `diagram` (hub, satellites orbiting, flow chain, link, map
route, a cycle for a loop, a tour that flies the camera step to step, a journey that animates a process: the thing worked on flies through stations that act each step out), `card` (a frosted glass card whose rows check in and grow it) and
`assistant` (an AI answer typed and streamed in, a search, chat bubbles).
**Social cards** (`socialCard`, `look`: `comment` with a highlighter and
ticking likes, `thread` the view travels down, `post` with live counters
and a like burst, `bubbles` a text conversation with tapbacks and a read
receipt, `notice` notification banners stacking): when the speaker reads a
comment, quotes a post or a message, or a notification is the story.
Make it ride beside the person with `vfx.follow`. Original layouts, no logos.
Shapes in [`reference/motion-elements.md`](motion-elements.md).

- **"@speaker"** in any picture slot (`images`, `image`) is the speaker's own
  live shot; the picture types default to it, a sticker cuts her out of it.
  `layer: around` (orbit, polaroids, mediaRig) passes cards behind and in front of her.
  Run `project.detect-face` first so they centre on the face; neon / bloom /
  scrapbook go `layer: behind` only when there is headroom above the head.
  **Creator effects are for single moments too, not only the reel:** reach
  for one when a line asks for it (the speaker's own output → `reelWall`, a
  reveal of a set → `cardFan`, their tools → `orbit`, memories → `polaroids`, a run of pictures or
  clips flying round them → `mediaRig`,
  "part of me..." → twin stickers, the one word the video is about →
  `wordWall`, a product they name with a price → `productCard`, a long list
  said fast → `scrollList`, "three ways" → `splitScreen`). Social preset
  options on the same types (shapes in the reference): `orbit` `labels`
  (pills orbiting her), `motion: "step"`, `focus`; `cardFan` `pivot` (a wheel
  off an edge, one slot per cue); `polaroids` `arrange: "stack"`, `exit`,
  `order: "reverse"`; `steps` `rail` (cards on a tilted conveyor);
  `wordWall` `items` (a tag wall), `logo`, `sway`; `scrollList`
  `activeImage`; `diagram` journey / tour `stationLook: "card"`; `endCard`
  `logo`; `card` `badge` (release notes); `chapter` `look: "stepper"` (at the
  waist); `count` `look: "odometer"`, `headline`. Each draws inside the
  person's box when the element follows them. Limits: 2-4 per
  Short, 0-2 per long-form video, never twice in a row; behind / around ones
  need one person on a steady camera (person matte), so not on screen
  recordings or a two-person podcast layout. Full moment table, needs and
  limits: reference/motion-elements.md "When a creator effect fits".
  The one-call map of a whole "everything my editor can do" reel, and the
  `creator-effects-short` recipe: reference/motion-elements.md (Creator
  effects).

- **Vox / paper-cut / "cut-out on paper" / magazine collage look:**
  `project.style-edit --style=paper-cut` sets it all up (newsprint backdrop,
  speaker cut out with a white keyline in the lower half, serif ink-on-torn-
  paper strips with highlighter swipes, paper foley). By hand: the `paper`
  style family on any element + `project.set-wallpaper
  --wallpaper=/wallpapers/paper-cream.jpg` + `project.add-background-effect
  --mode=remove --outline=true`. This is for a SPEAKER. No footage, a narrated
  Vox-style film = the `paper-documentary` recipe, or `paper-explainer-short`
  for a Short (reference/paper-films.md).

- **One call:** `project.style-edit --id [--style=bold-short|editorial-long|clean-tutorial|paper-cut]
  [--applyFixes=true] [--texts='{"<wordId>":"English keyword"}'] [--endCard='["a","b"]']
  [--dryRun=true]`: inspect-footage, speech-map, elements + silent zooms on
  the stressed moments by a rules table (numbers → count, English statement
  hero → slam, heroes → keyword/stamp, key terms → chip, first moment → hook,
  last 4 s → end card, long-form topic turns → lower third), then
  compose-soundtrack. Run after the cuts. Re-runs replace only what it placed;
  anything the user edited stays. Read `plan.skipped` in a dryRun first.
- **By hand:** `project.add-motion-element --type --content (--wordId|--atMs)
  [--durationMs --style --zone --layer --sound]`, `project.add-motion-elements
  --elements` (batch, all or nothing), `update-motion-element --elementId`,
  `remove-motion-element`, `list-motion-elements [--catalog=true]`.
- Element text draws in any script, with symbols (≤ → ✓ ★) and colour
  emoji. style-edit's automatic headlines still use English keywords
  (`texts`) for non-Latin speech: its layouts are tuned for Latin words.
- Long text: `ticker` (scrolling news band), `credits` (rolling credits),
  `crawl` (opening crawl on a tilted plane, `tilt` / `turn`); lower thirds
  take `look: plate | plain | typewriter` (the typewriter's pace:
  `typeSpeed`, 5-80 characters per second) and a subtitle that wraps. Style a
  smaller line on its own with `style.secondary { size, opacity, color }`
  (a count's label, a subtitle), the main text with `style.opacity`.
- Reel titles (2.1.94+): keyword `motion: reveal | sweep`, `tilt3d` / `whip`
  on a slide, `look: "poster"` (+ `kicker`), `blocks`; highlight `look:
  "brush"`, `glow`; chip `glowEdge`; ticker `rows` 2-4 + `settle`, `enter:
  "scatter"`, `path: "wave"`; crawl `mode: "push"` + `snapFlat`; typewriter
  lower third `lines`, `caretGlow`, `frame`; assistant search `collapseTo`;
  a gradient word with `{gold:word}` or a face's `gradient: [a, b]`. All
  draw on a followed person's box. Table: "Kinetic title options" in the
  reference.
- `zone: auto` keeps them off the face; `layer: behind` puts any element
  behind the speaker; `sound` is a role the score plays (call
  compose-soundtrack last). Verify with `project.render-sheet`.
- Front elements draw over every image / video overlay and annotation with a
  default `zIndex`; `zIndex` orders them across types (see "Stacking order"
  under Adding things).

Full detail (content shapes, families, zones, layers, recipes, when to use
HTML instead): [`reference/motion-elements.md`](motion-elements.md).

## Visual edits — zooms, trims, speed, crop, layouts

Zooms (incl. follow-cursor), cuts (`project.add-trim`), speed regions, crop
(`set-crop`; on a clip that follows the speaker, the cursor or a person for the
project's shape the crop replaces that framing and the result lists
`framingRemoved`), move/scale the video (`set-screen-transform`, `set-backdrop`),
style (`set-style`, `set-wallpaper`), annotations, aspect ratio, face centring
(`set-focal-point`, `center-camera-on-face`), camera tile
(`set-webcam-layout`, `set-webcam-style`, `set-clip-webcam`), per-clip
overrides (`set-clip-layout`, `set-clip-style`; on a podcast clip with a screen
share, `set-clip-style --screenShareCameraSide=left|right` moves the camera
column to that side of the shared screen, default right, and
`--screenShareCameraSize=0..100` sizes it; `set-podcast-divider --color=#RRGGBB
--width=<px at 1080p>` draws a line of that colour between the people's tiles,
default none: flush tiles, or the wallpaper between them with padding), per-section layouts
(`add-clip-transform-region`), podcasts (`add-podcast-clip`,
`auto-sync-podcast`, `follow-speaker` to cut to whoever talks, sync with `set-webcam-offset` / `set-participant-offset`), overlay
crop / flip / glass (`set-overlay-crop`, `set-overlay-flip`, `set-overlay-backdrop-blur`), focus regions,
speaker background, green screen, frame checks and reset:
[`reference/visual-edits.md`](visual-edits.md).

**Stutter warnings (`project.tidy-cuts`).** Editing verbs warn "Two picture
changes N frames apart ... reads as a stutter". `project.tidy-cuts --id=$ID
[--dryRun=true]` resolves them: two cuts with nothing heard between them become
one cut, a word heard between them gets enough pause back to play as its own
shot, and zoom / layout / camera-move / overlay edges a few frames off a cut
move onto it. It reports `unresolved` pairs and the `remaining` stutters (two
regions near each other: move one with `project.update-region`). Full shape:
reference/commands.md "Tidy cuts a few frames apart".

**Gaps and ranges (`project.close-gap`).** The timeline's right-click on an
empty gap (an inserted pause on the main track, or an empty span of an overlay
sub-lane) or inside a shift-dragged range offers Close gap, Suggest something
here…, Add graphic here and Add B-roll here. Close gap is
`project.close-gap --id=$ID --startMs=5200 --endMs=6100 [--lane=media:0]`, EDITED
ms, one undo step:
- `lane` main (default): ripple-delete the range from the video (it becomes trim
  cuts; inserted pauses inside it are shortened or removed instead of cutting
  footage). Later content, captions and anchored graphics move back with their
  words, focus regions with what they cover. Free-anchored regions ripple in
  edited time. A voice track (narration, voiceover) crossing the range loses
  the same stretch: it splits at the join (a new `audio-N` id for the part
  after), only the words heard in the range go and every later word moves
  back in sync. Music beds play straight across the join.
- `lane` `media[:i]`, `audio[:i]`, `effects[:i]`: zero-based sub-lane, packed
  exactly like the timeline row (pinned items in their rows, the rest stacked by
  start time; `project.read` → `timelineLanes` lists the ids per row). The range must be EMPTY in that lane; every later item in the lane
  moves left by its length and keeps following its new content. Speed changes
  belong to their footage: they block a gap and never move.
Read the project (or `timeline.source-to-edited`) before choosing a range; a
range that isn't a gap fails with a reason, nothing is changed.

**One row per asset (`project.set-overlay-lane`).** The media and audio rows
pack items that don't overlap into as few rows as possible, so seven B-roll
shots or separate sound sections all land on one row. When the user wants each
asset on its own row (adjusting shots and sounds independently, "a track per
clip"), pin them:
`project.set-overlay-lane --id=$ID --ids='["shot1","shot2","shot3"]' --lane=separate`
puts ids[i] on row i (zero based, top first). Also `--overlayId=X --lane=2`,
`--ids=[...] --lane=1` (same row), or `--assignments='[{"id":"x","lane":0},{"id":"y","lane":null}]'`.
`lane` null (or `auto`) unpins. Layout only, one undo step: nothing moves in
time, what draws on top in the picture is still `zIndex` / `layer`, and
main-track clips stay one sequential track (reorder with `project.move-clip`).
A pin onto a row that another PINNED item holds at the same time fails with the
clashing id; unpinned items just make room. The result (and `project.read`)
returns `timelineLanes: { media: [[ids]...], audio: [[ids]...] }`, the same row
numbers `project.close-gap --lane=media:2` uses. In the editor: drag an item up
or down onto another row, or right-click → Move to its own row / Arrange row
automatically.

"Suggest something here…" opens the in-app chat with a prepared message: the
edited range, what is said before / during / after it (3 s either side) and what
already sits nearby. Answer it with one or two ideas (B-roll picture, motion
graphic or native element, and why), then ASK before changing anything. Pictures
follow the B-roll rule below: ask whether the user supplies them, wants them
generated on a connected image connector (only offer that when one is
connected), or wants to skip. Never generate images before they answer.

## Native motion — keyframes on footage

WHEN: "Which tool for which moment" above. HOW:
[`reference/native-motion.md`](native-motion.md). Verbs:
- **Motion regions and tracks:** `project.add-motion --target=screen|camera|webcam|frame|captions
  --atMs --durationMs [--preset=push-in|pull-out|slide-in-*|fade-in|fade-out|spin-in|pop-in|shake | --keyframes]`;
  keyframes on any layer with `project.set-keyframes --target=main|overlay|annotation|mask|focus|background-effect|adjustment`,
  `add-keyframe`, `remove-keyframe`; `project.convert-to-keyframes` bakes zooms
  into a camera track. Keyframe `x`/`y` are canvas fractions, `scale` a
  multiplier, `rotation` degrees, `opacity` 0–1; unknown fields and
  out-of-range values are rejected.
- **Time:** `project.add-speed --rampIn --rampOut`, `project.add-speed-ramp
  --fromSpeed --toSpeed` (source ms), `project.add-freeze-frame --atMs|--sourceMs
  --holdMs`, `project.add-reverse`.
- **Looks:** `project.add-adjustment` / `update-adjustment` (exposure, contrast,
  saturation, temperature, tint, blur, vignette, grain, glow,
  chromaticAberration, smooth (touch up), sharpen, posterize, glitch, lightRays
  (+ `raysOrigin`), shake, LUT `look`, `correction`, `--clipId [--layer=camera]`,
  keyframes, fades); clip grades and adjustment layers are one effect library.
  `--cadence=12` (4-24, whole-frame layers, PandaStudio 2.1.101 and later)
  steps everything under the layer at a film frame rate: a retro, stop-motion
  or hand-cranked feel, usually with `grain` and `vignette`.
- **Callouts:** `project.add-annotation --type=callout --callout=<shape|object>`
  (arrow, curved-arrow, circle, box, underline, highlight, badge, click; draw-on,
  hand style); restyle with `update-region --callout`.
- **Behaviours:** `project.set-behaviors --regionType=annotation|overlay|motion
  --loop=repeat|pingpong --wiggle='{"amount","speed","properties"}'`.
- **Follow motion:** `project.pin-to-motion --regionType=annotation|overlay
  --regionId [--atMs --target --followScale | --clear=true]`.
  `--blendMode` on overlays, FX and adjustments.
- **Text behind you:** `project.add-title-behind --text --atMs [--style=3d|bold|serif
  --durationMs --accentColor --position=auto|top|center --animation --behind=false]`,
  async (`job.wait` → `regionId`, `face`, `y`). Edit the words, style, colour or
  length later with `project.update-motion-graphic --overlayId --slots='{"text":"…"}'
  [--durationMs]`. Graphics tab: template "Text behind you".
- **Masks:** `project.set-overlay-mask --behindPerson=true | --source=shape|person|layer|none`
  (+ `invert`, `feather`, `expand`, keyframes); `project.track-focus-face`;
  `update-spotlight --source=person`; `update-region --motionBlur`.
- **Entrances:** `project.set-animation --regionType=annotation|overlay --enter
  --exit` (`fade`, `pop`, `rise`, `zoom`, `slide-*`, `none`).
- **Captions that move:** `caption.move --whileRegionId | --atMs --durationMs
  --positionY [--offsetX --size] [--style]` (`style` = a caption look for the
  span: colour, plate, shadow; alone it restyles in place).
- **Stills:** `media.image-to-video --id` (Ken Burns image clip),
  `project.set-clip-duration`.
- **Verify every animation** with `project.render-sheet` (or 2–3
  `render-frame`s) across its span.
