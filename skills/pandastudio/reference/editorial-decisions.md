# Editorial decisions: what to ask, what to assume, plans, the default pipeline, which tool for which moment

Read before any multi-step edit: plans, the default pipeline in detail, which tool for which moment, what to ask and what never to ask.

## Editorial decisions — what to ask, what to assume, what NEVER to ask

Asking about every small decision kills the magic; asking about none produces
wrong-shape output. **Ask only when the answer is genuinely user-specific AND
can't be inferred AND is hard to reverse.** Default everything else, narrate
what you did, and iterate via preview.

**How to ask (in-app agent): `chat.ask`.** When the decision has a few clear
answers, show it as a card instead of writing the question in prose:
`chat.ask --question="How much cleanup?" --options='[{"label":"Light cleanup","detail":"Fillers and long pauses only"},{"label":"Tight edit","detail":"Also cut tangents and retakes"}]' --recommended="Light cleanup"`.
2-5 options, one question per call; `--allowOther=true` adds a text box. The
call does not wait: **end your turn** right after it. The user's click comes
back as their next message (`My answer to "How much cleanup?": Light cleanup`).
External agents (Claude Code, Cursor...) get `not_supported`: ask in your own
chat instead.

### Plans: propose the edit before you make it (in-app agent)

In PandaStudio's own chat, any multi-step edit (the default pipeline below, a
recipe, a Short) starts as a **plan the user approves**:

1. `plan.propose --id=<project> --summary="Relaxed 14-minute interview; strongest material starts at 1:12" --steps='[{"title":"Transcribe, then Enhance voice in the background","stage":"prep","background":true},{"title":"Clean up: fillers, misheard names, retakes and long pauses","stage":"edit"},{"title":"Captions in the Hormozi Emphasis style","stage":"edit"},{"title":"Generate 3 B-roll images","stage":"edit","needsApproval":true}]' --questions='[{"text":"How much cleanup?","options":["Light cleanup","Tight edit"],"recommended":"Light cleanup"}]' [--recipeId=<from recipe.pick>]`.
   A video with no project yet (a cartoon, a promo, a faceless Short asked for
   on Home): pass `--newProject='{"name":"Fake AI skills","aspectRatio":"9:16"}'`
   instead of `--id`; the project is created with the plan on it (the result's
   `projectId`). Don't make an empty project with `project.new` first.
   Read the transcript (and `recipe.pick`) first so the summary and steps are
   specific to this footage. Few, big steps, one per lane ("Start here"), not
   one per tool call; `"background": true` on a job that runs alongside the
   steps after it (Enhance voice), so the card shows it running next to them.
   At most 3 questions and 20 steps; mark
   `needsApproval` on anything that spends money (image, music or voice
   generation, paid connectors), publishes, or reaches outside the app.
2. **End your turn.** PandaStudio shows a plan card; nothing has changed yet.
   From the Home chat (no project open in the editor), first make or find the
   project (`project.new` / `project.list`) and pass its `--id`: the card then
   appears in that same chat, with an Open project button. Never point the user
   at a card you have not just proposed in this chat.
3. When the user presses **Start editing** you get `Start the editing plan
   (planId ... on project <id>)` with their answers; the project id is there
   when the chat has no project open, so pass it as `--id` to every edit. Run
   the lanes: start the background steps and go on at once, and report with
   `plan.update-step --planId --stepId --status=running|done|skipped|failed
   --result="Removed 53 fillers and 12 pauses"` (the real counts), or several
   steps in one call: `plan.update-step --planId --updates='[{"stepId":"s1","status":"done","result":"Transcribed 9:48"},{"stepId":"s2","status":"running"}]'`.
   It answers with a short receipt (`next`, `inBackground`, `left`); `plan.get`
   has the whole plan. A step that failed and then passed on a retry: update it again
   (`--status=done`, the new result), even after the plan finished. Stop at a
   `needsApproval` step and ask (`chat.ask`) before it runs.
4. `plan.get` shows the open plan and the next step; `plan.finish
   --status=done|dismissed` closes one. `plan.start` only when the user said
   in chat to go ahead; `plan.answer --questionId --optionId` records an
   answer they gave you in chat instead of on the card. A new `plan.propose` replaces a plan still waiting, and
   fails while one is running.

External agents can use the same verbs, but the plan card only exists in
PandaStudio's chat: confirm the scope once in your own chat instead.

### Graphic ideas: preview before placing (in-app agent)

When the user asks for graphic ideas ("any motion graphics you'd add?") or a
graphic is a judgment call, render it, then show it instead of placing it:
`motion.generate` / `motion.render-html` -> `job.wait` -> `motion.propose
--id=<project> --fromJob=<jobId> --atMs=<edited ms> --title="Animated line graph: hits vs flops" --reason="Ryan talks about videos that flop"`.
The chat plays it with **Add to timeline** and **Try another**; the user's
click comes back as a message ("I added the graphic ..." / "Try a different
version of ..."). Propose two or three ideas at most per turn. A graphic the
user explicitly asked for goes straight in with `project.add-motion-graphic`.

**Posting: suggest a schedule, the user approves (in-app agent).** "Where and
when should I post these?" -> `export.list` + `social.channels`, then
`post.plan --summary="3 Shorts over the week" --rows='[{"exportId":"...","networks":["instagram","tiktok"],"caption":"...","when":"2026-11-03T18:30:00+00:00"}]'`.
The chat shows an editable schedule card; nothing posts until they press
Approve schedule, which queues every row through `export.publish-social` and
comes back as a message with the job ids (`job.wait` each and report). Pick
times from what you know of the audience; one caption per network when they
differ (LinkedIn longer, TikTok shorter).

**Boost** (Make clips > a clip > Boost) is the user picking a Shorts recipe
and the moves to add (captions, motion graphics, music, punch-ins and
transitions, B-roll, hook). It arrives as a message in the clip's project
saying it's approved: write it as a plan, `plan.start` it, and work through
it; still `chat.ask` before anything that spends money.

### The default edit pipeline (vague "edit my video", no specifics)

The pipeline below is the cleanup every edit gets, then the STYLE from a recipe
(`recipe.pick`, "Recipes" above). Steps 7-10 are the fallback for when no
recipe runs (no candidate fits, or the user asked for a plain clean-up).
"Full polish", "a good style", "edit my video" are NOT a plain clean-up: they
get the recipe's style (load the `styles` tool group first). A plan step that
names the style ("Talking-head style and captions") can only be marked done
once a style pack or graphics are in the project; `plan.update-step` refuses
it otherwise. Captions and zooms alone are not a style: if the user really
asked for a plain edit, mark that step `skipped` and say why.

When the user asks to **edit / polish / clean up** without naming an
operation, run this in the lanes of "Start here" (top of this skill): the
numbers below are what each step does, not a queue. Transcribe (1) and wait;
start Enhance voice (6) right after it and don't wait; steps 2-5 go into one
`project.batch` (word cuts first, silences and tidy-cuts last); zooms and the
style follow on the final cuts; `job.wait` Enhance voice only before the
preview:

Word and filler cuts land on the quietest point between the cut words and their neighbours: a measured pause, or (fillers run into the next word in natural speech) the dip in level between them, never inside a neighbouring word. A join that isn't in a pause gets a short equal-power fade in export (`faded` counts them). `transcript.remove-fillers` cuts every filler by default: one fused to a word (no dip at all, common in fast speech) is cut at the transcript's word boundary with the same fade. Only `--force=false` keeps those and lists them in `kept[]` (`{ wordIds, text, reason: "joined to the next word", code: "fused", side }`); use it when the user asked for a cautious pass. Results include `snapped` edge counts and `warnings`; `--snapToAudio=false` restores legacy timing. Silence cuts keep a 50 ms hold after measured decay.

1. **Transcribe** clips where `clipStates[i].transcribed === false` (`transcript.transcribe`).
2. **Remove fillers + immediate repeats** (`transcript.remove-fillers`; safe
   tier only unless asked for `--aggressive=true`).
3. **Fix STT errors** in names, brands, products and numbers with
   `transcript.find-replace` ("Right Panda" → "WritePanda"; a name split into
   letters becomes one word). A word STT DROPPED → `transcript.insert-words
   --afterWordId|--beforeWordId --text` (also next to a voiceover / narration
   word, `audio-N-w-i`: it goes into that track's words). Do this BEFORE captions, graphics or
   titles: they derive from the transcript.
4. **Cut bad takes:** `transcript.find-issues` (read-only), then
   `transcript.delete-words` on each `duplicate-take` / `false-start`
   candidate's `wordIds` (they point at the discarded, earlier attempt: keep
   the LAST take). **Keep `severity: "low"` candidates** (often deliberate
   parallel structure) unless context clearly shows an abandoned take; ask the
   user when you can't tell which take is better.
   **Tighter talk** (long talking head / podcast, the user asks to "edit for
   clarity" or cut the rambling): `transcript.edit-for-clarity` proposes
   cuts with before/after (rules + the AI the user connected, else the local
   model; a job when a model runs;
   add your own picks with `--cuts` for restatements), show them,
   then `transcript.apply-clarity --proposalIds` on the ones the user accepts
   (transcript-editing.md).
5. **Remove silences** (`transcript.remove-silences`, 600ms default = the UI
   button) after content cleanup, then `project.tidy-cuts` for the cut pairs a
   few frames apart the passes left (the stutter warnings). Steps 2, 4, 5 add
   trims and shift the edited timeline, so finish cleanup BEFORE placing
   graphics/zooms (regions placed earlier are source-anchored automatically
   and follow the cuts).
   **Shaky camera footage** (handheld, walking; the user says it shakes or
   asks to steady it): `project.stabilize-clip` (job, standard strength), never
   on screen recordings. It leaves footage that is already steady alone. Not a
   step for every edit.
6. **Enhance voice** (`audio.enhance`) where `voiceEnhanced` is absent,
   STARTED right after transcription and left running in the background (it
   works on the source audio, so the cuts don't change it, and its save
   merges into the latest project): one call with the defaults (Light, plus Studio mic sound on Apple silicon): do
   not pass `--strength` or `--restore` unless the user asked. `--keepBackground=true` for vlogs /
   ambience where the room is part of the video. No `--echo`: Enhance voice
   already removes room echo with the Studio AI model; only use `--echo` when
   the result reports the model did not run (fallback: `denoiser` is
   `deepfilternet3`, or `--keepBackground`) and the user mentions echo.
7. **Style: run the recipe** (`recipe.pick` → apply-style → render → follow
   its prompt). It covers captions, graphics, zooms and sound, so skip 8-10.
   Without a recipe: **captions** — `caption.toggle` + `caption.set-template`
   by format unless the destination profile says otherwise: vertical
   (Shorts / Reels / TikTok) `hormoziEmphasis`, long-form / 16:9 `classic`.
   Not `glowStack` (a loud yellow-orange gradient) unless the user asks.
8. **Motion graphics** — on a talking head, read and follow
   [`reference/talking-head-effects.md`](talking-head-effects.md)
   (`skill_read file=talking-head-effects`; the library first, your own animation only to explain). Otherwise follow
   the Motion-graphics Rules: decide what each
   beat should show, then choose a template or author it; vary by beat. Featured
   templates are good starting points for functional elements; camera-only /
   imported footage can lead with a `paper-panel` / `vox-side-panel` designed
   segment; on a talking head (`kind === "camera"`) open with a TOPIC card in
   the first 10–30s (`caption-editorial-emphasis` or your own); explainer beats
   get authored diagrams, not bullets.
9. **Emphasis zooms** on the key beats (below), and **plan the 2.0 moves**
   ("Which tool for which moment") on the beat map. They are part of the plan,
   not extras. Long-form on camera: for each chapter, one title (behind the
   presenter where the frame allows) and at most one other move from the
   table. Shorts: the hook treatment plus at most two moves. Skip only when a
   recipe or the user forbids it; the restraint caps below still hold. Verify
   each move as you place it (below).
    **Plan first, then fill.** Once steps 8-9 have decided what goes where,
    lay every planned layer out at once with ONE `project.add-placeholders`
    (`[{label:"Hook title", kind:"graphic", startMs, endMs, note:"what fills it"}]`)
    before making any of them: the person sees dashed "Planned: ..." blocks
    across the whole timeline in seconds and can move or delete one while you
    work. Then make each with `project.fill-placeholder --placeholderId
    --command=<the add verb> --args='{...}'` (it uses the block's CURRENT
    span, so a move the person made is kept, and removes the block). A block
    the person deleted is a layer they don't want: skip it. A renderer that
    only starts a job (`motion.generate`): `job.wait`, then fill with
    `project.add-motion-graphic` from the result. Before `preview.show` and
    export, `project.timeline-summary` shows no `placeholders` left (export
    refuses with `placeholders_pending` otherwise); remove ones you dropped
    with `project.remove-placeholders`.
10. **Only for "make it engaging / cinematic / give it energy"** (not a plain
    clean-up): scene transitions at real section boundaries
    (`project.add-transition`, ~1 per major section, one style). Still no FX.
11. **Final check before `preview.show`:** `project.render-sheet --count=24`
    over the whole edit (default range) and look at it: every text element
    sits inside the frame (nothing clipped at an edge), nothing covers the
    face, the planned moves are there. The sheet puts a frame in every shot
    (clip boundaries, cuts, scene changes such as a window switch in a screen
    capture); when it returns `unsampledChanges`, sheet those stretches too.
    Then the motion: `project.render-sheet --sampling=overlays` over each
    stretch with graphics (a once-a-second sheet never shows an entrance):
    entrances ease, nothing flashes early or fades out in place, nothing
    collides with the captions. Fix, then re-check.
12. **Generate** title / description / timestamps (`llm.generate-title`,
    `llm.generate-description`, `llm.generate-timestamps`; they name known
    speakers on their own, and `--instruction` passes on what the user wants
    stressed), then **preview**.

**Report what actually ran.** Every confirmed step is a real verb call this
session; quote each result ("removed 14 fillers, cut 2 bad takes + 3 repeated
phrases, removed 67 silences, captions on, 4 graphics, 6 zooms"). A step that
returned 0 is said explicitly. The three most-skipped steps are NOT optional in
a full polish: `transcript.remove-fillers`, `find-issues` → `delete-words`
(running find-issues without deleting does nothing), and
`transcript.remove-silences`.

**Ask once, for scope.** For a vague "edit my video", confirm in ONE message
(combined with the destination question if that's unknown too): *"Want the
full polish — fillers/repeats/silences, transcript typos, bad takes (keeping
the latest), enhance voice, captions, motion graphics and emphasis zooms? Or just
some of it?"* On yes / "just go" / "do everything", run it all without
per-step asking. A named operation ("just add captions") → exactly that.

**Only when the recipe or the user asks:** background music, intro / outro
cards (the user's footage stays the first and last frame), and FX overlays
(`project.add-fx`: not even for "make it engaging"). You may *suggest* them in
your narration; without a recipe, add them only after a yes.

### Emphasis zooms — punch in on the key beats

A static frame reads as unedited. `project.add-zoom` on the payoff word, a
"look at this", a key number or a name reveal gives the cut an edited feel and
is part of the default polish. Find beats from the transcript (emphatic
phrasing, a stated result); duration and cadence come from the destination
profile (long-form holds 6–8 s through the thought, Shorts ~3 s). Depth 2
(1.5x) is the default, 3 for a UI/detail reveal; depth → scale: 1=1.25x,
2=1.5x, 3=1.8x, 4=2.2x, 5=3.5x, 6=5.0x (no separate scale arg). **Screen
recordings (`kind === "screen"`, or a clip with a webcam) already get
cursor-telemetry zooms: don't add your own.** Aim for a real beat, not a
constant push; never zoom inside a designed-segment window. Don't pre-ask.

### Library or authored: decide by the beat

Every graphic starts as a beat on the transcript beat map, and each beat gets
ONE moment, read from what is said:

| Moment | The beat | Source |
|---|---|---|
| `hook` | the opening line or punchline | library |
| `title` | a section, chapter or topic title | library |
| `emphasis` | one stressed word or phrase | library |
| `stat` | a number, price, percentage, result | library |
| `list` | named steps or items in order, a simple step flow | library |
| `compare` | before / after, this vs that | library |
| `quote` | a quote, testimonial, review | library |
| `social` | comments, posts, messages, notifications | library |
| `name` | who is speaking, a guest, a source | library |
| `product` | an app, site, device, shortcut, AI chat | library |
| `media` | several photos or clips together | library |
| `reaction` | energy, humour, a feeling around the speaker | library |
| `cta` | subscribe, follow, link, buy | library |
| `brand` / `outro` / `transition` | a logo; the end; a section change | library |
| `explain` | how something works: parts interacting, data moving, a mechanism | **authored** |
| `scene` | a situation or place described ("imagine you are...") | **authored** |
| `concept` | an idea or metaphor only this video has | **authored** |

Then `library.find --moment --id` (or `--format=short|long`; `--hasPerson=false`
for a screen recording or faceless video). `decision: "library"`: place the
first result that can show what is said, with its `place.tool` and
`place.args`, words from the transcript, in the edit's style; native elements
come first because they draw in the edit's fonts and palette; catalog items
are stock and need restyling. Author instead only when no result can show the
beat, and say which beat and why in the plan. `decision: "author"`: write it
with `motion.render-html` (the `custom motion graphics` contract), in the same
palette and type as the rest of the edit; results are parts (a cursor, a device
frame, a counter) you may mount inside your composition.

A TV-presenter or explainer video is mostly `explain` / `scene` beats, so most
of its graphics are authored; a talking-head Short is mostly `hook` /
`emphasis` / `stat` / `list` beats, so most come from the library. The beat
decides, not the video type: an explainer's name bar and subscribe card still
come from the library. `motion.render-html` returns a `libraryNote` when no
`library.find` ran in the last 30 minutes: treat it as a missed step. A recipe
or style pack's own graphic rules win over this table.

### Which tool for which moment

The pipeline makes a clean edit; these rules decide WHEN a native (2.0) tool
earns its place. For a talking-head edit "with effects" (or a full polish
of a talking head or a camera + screen recording with no style pack or
recipe), read [`reference/talking-head-effects.md`](talking-head-effects.md)
first (`skill_read file=talking-head-effects` over MCP), before the plan: one table from each kind of beat to the library piece that shows it
(native elements and their looks, creator effects, VFX presets, templates),
authored animation only for the explanations nothing in the library can show,
and the rhythm caps. Plan them on the transcript beat map after cleanup. HOW (args,
keyframe fields, examples): [`reference/native-motion.md`](native-motion.md)
and the doc named in the row.

**On-screen things: read their position, never guess it.** For a box, blur,
spotlight, callout or zoom on something named on screen ("box the Export
button", "blur the email", "zoom into what he clicks"), call
`project.screen-text --atMs=<the moment>` (or `--query="Export"` to find it,
`--fromMs --toMs` for a span) FIRST and use its numbers exactly: `paddedRect`
(the text's rect padded ~0.8% each side) as `project.add-spotlight` x / y /
width / height (spotlight or blur), `center` or a click's `point` as
`project.add-zoom --focusX --focusY`, `annotationBox` / a click's
`annotationPoint` for `project.add-annotation` (canvas %). For "what he
clicks", use the click's `point` (and `nearestText` for what was clicked).
Never estimate a position from a frame image. Time a box or zoom ~150 ms before
the word that names the thing (callouts 200-400 ms, as below).

| The moment | Reach for | Not |
|---|---|---|
| Box, blur, spotlight or zoom on a named on-screen thing (a button, a menu item, an email, a field) or on what the user clicks | `project.screen-text --atMs \| --query` then the exact `paddedRect` / `center` / click `point` / `annotationBox` it returns, ~150 ms before the word that names it | coordinates guessed from a frame image |
| Chapter title or the video's key claim, speaker full frame on camera | `project.add-title-behind --text="FOCUS" --atMs [--style=3d\|bold\|serif --durationMs=2000–4000]` then `job.wait --id=<jobId>`: ONE call renders 1–3 huge words, sets them at head height from face detection and places them behind the presenter (the head passes in front); the result has `regionId` and the `face` box used. Then `project.render-frame --atMs=<midpoint>`. No face in that span fails with a clear message: pick a moment with the presenter full frame, don't force it. Annotations cannot go behind the presenter; if the verb fails, skip the move rather than substituting an annotation. | a card that hides the face; an annotation as the title |
| The HOOK (or one punchline) of a talking-head video, speaker full frame in a locked medium shot, 16:9 or 9:16 (vertical Shorts too; built from the crop the Short shows) | `project.add-3d-captions --id --startMs --endMs [--style=bold\|editorial --heroWords --accent]` then `job.wait`: ONE call renders 5-20 s of 3D camera captions (camera whips in and trucks between caption groups at different depths, a hero word behind the head, an optional ring of words turning in front of the speaker, a staircase finale) from the clip's own footage, matte and word timings, and places it over the range (the editor's captions hide there). Do it AFTER the cuts. Look at every `beats[].still` in the result. At most one per Short, one per 2-3 min of long-form. Refuses a moving camera or an extreme close-up: pick another moment, don't force it. Detail: [`reference/3d-captions.md`](3d-captions.md). | plain subtitles; a handheld or moving shot; stacking zooms or graphics inside its range |
| Dull stretch: setup, install, B-roll, a demo with no speech you need | `project.add-speed --speed=2–4 --rampIn --rampOut` (eases 1x → fast → 1x) or `project.add-speed-ramp` for a timelapse build | a hard cut that loses context; speeding up talk |
| Lower third, camera card or top graphic sitting where captions are | `caption.move --whileRegionId=<overlayId> --positionY=<clear zone>` for exactly its span | moving the global caption position |
| Mood shift, flashback, aside, "imagine…", emphasis beat | `project.add-adjustment` over that span with `--fadeInMs/--fadeOutMs` (desaturate, cool, vignette, grain, blur); ONE look per meaning | a different LUT per clip |
| One element must move precisely MID-SPAN (logo lands on a word, PiP bubble dodges a graphic, frame pulls back): motion `set-animation` can't express | keyframes: `project.set-keyframes --target=overlay\|annotation`, `project.add-motion --target=webcam\|frame\|screen` | re-rendering a template; keyframes for an entrance or exit |
| Reveal (title wipes on, screenshot unmasks) | `project.set-overlay-mask --source=shape` + width/height keyframes, or `project.set-animation --enter=…` | fading everything |
| Text, emoji, lower third, image or graphic entering / leaving (any entrance or exit, including a card sliding away) | ALWAYS `--enter` / `--exit` on `add-annotation` / `add-emoji` / `add-lower-third`, or `project.set-animation` | a keyframe track |
| Restyle or retime a region already placed | `project.update-region`, `project.set-animation`, `project.set-keyframes` | `project.save` with the whole project JSON |
| Privacy on a person who moves | `project.add-spotlight --kind=blur` + `project.track-focus-face --regionId` | a static blur box |
| Blur / spotlight on something else that moves (a window, a card, a scrolling email) | `project.add-spotlight` around it at the frame it shows, then `project.track-region --regionId --atMs=<that frame>` | hand-made keyframes |
| Point at a button, field or menu item in a screen recording (a click, a step, a setting) | `project.add-annotation --type=callout --callout=circle\|arrow\|click\|badge\|highlight` 200-400 ms before the moment, `--exit=fade`; detail: native-motion.md "Animated callouts" | a still arrow (`type=figure`); a motion graphic for a simple pointer |
| A callout, emoji or label must stay on something that moves (a scrolling page, a dragged card, a moving product) | place it on the thing, then `project.pin-to-motion --regionType=annotation\|overlay --regionId --atMs=<that frame>` | hand-made keyframes |
| A badge that pulses, an arrow that bobs, a sticker that floats | 2-3 keyframes + `project.set-behaviors --loop=pingpong`, or `--wiggle='{"amount":0.3}'` | many hand-made keyframes |
| A retro, vintage film or stop-motion feel | `project.add-adjustment` over the span with `cadence` 8-16 (12 = film on twos) plus `grain` 0.3, `vignette` 0.4, warm `temperature` | dropping frames from the export |
| An impact, a cut with energy, a handheld feel, a glitchy tech beat, sunlight | `project.add-adjustment` with `shake` (keyframe `amount` down for a hit), `glitch` (0.2-1 s burst), `lightRays` + `raysOrigin` | a stock FX overlay video for the same thing |
| Handheld or walking camera footage that visibly shakes (vlog, event, a product held in the hand, a bumped tripod) | `project.stabilize-clip --clipId [--strength=light\|standard\|strong]` then `job.wait`; read `shake.level`, `reductionPct`, `zoomPct`. `limitedPct` high = `--strength=strong` | a screen recording (refused), a tripod talking head (already steady: it would only crop), rolling-shutter wobble or motion blur (not corrected) |
| Presenter filmed on green (main video or camera tile) | `project.set-clip-chroma-key --target=screen\|camera` (on an overlay: `set-overlay-chroma-key`) | `add-background-effect` (AI matte for real rooms) |
| Messy real room behind the presenter | `project.add-background-effect --mode=blur\|image` | chroma key |
| Music under a voice | `project.set-audio-ducking --regionId` or `project.add-audio --ducking=true`; to keep the music full, `project.set-audio-carve --trackId` (with a lighter duck) | hand-drawn volume dips (volume keyframes are for deliberate swells) |
| Shape a track's sound (rumble, harshness, sibilance, uneven level, a touch of room) | `project.set-audio-fx --trackId=<audio id>\|main --fx='[...]'` (EQ, compressor, de-esser, reverb, gain) | re-encoding the audio elsewhere |
| Music / SFX / voice too loud or quiet as a group | `project.set-audio-buses --music=-3 --sfx=2` | changing every track's volume one by one |
| Product demo / launch audio | sound effects timed to clicks, typing and scene changes (audio-color-music.md "Sound design") | a song under everything |
| A still image (photo, screenshot, generated beat) | Ken Burns image clip: `media.image-to-video --id` (no move: `project.add-clip --media=<img>`) | a flat held still |
| A picture of what's being said, cut in over the speaker for a beat (talking-head edits) | B-roll, as the LAST step of an edit with no style and only after asking (see "B-roll beats"; with a style pack or recipe the pictures go to the plan BEFORE the style instead): you pick the lines → `project.check-broll --moments` → ask → `project.add-broll --imagePath --wordId` | generating or inventing images the user didn't agree to |
| Emphasis on one frame ("look at this", the turn of a story) | `project.add-freeze-frame --holdMs=1000–2000` (+ adjustment layer and a slow push over the hold for a record-scratch beat) | a long zoom |
| Playful rewind ("wait, go back") | `project.add-reverse` over 1–3 s, audio muted | reversing speech you need |
| Graphics that should all arrive the same way (a blur entrance, a settle with no pop, the next card pushing the last one out) | `motion` on the element (`project.add-motion-element` / `update-motion-element`): `{ "enter": "blur-rise", "exit": { "preset": "blur-out", "after": true }, "own": "skip" }`; presets blur-rise, blur-in, settle, stage-settle, drop, scale-in, push-left/right/up/down, fade, blur-out, defocus-up; a push exit plays after the element's end, so the next card pushes it out; `own: "skip"` drops the type's own pop; `null` removes it | a whip transition on the footage for a graphic change (it moves the speaker, not the graphic) |
| Keyword on the stressed word, a number, a key term, the hero line, an end card | native motion element (`project.add-motion-element --wordId`, or the whole pass with `project.style-edit`) | an HTML render for plain words; words in a script the engine fonts can't draw |
| A fast "everything my editor can do" Short: a different on-camera effect every beat (reel wall, card reveal, orbit, polaroids, twin stickers, word wall, neon, colour bloom, scrapbook, keys falling, add to cart, scroll list, three scenes) | creator-effects motion elements, one `project.add-motion-element` each on the word (`reelWall`, `cardFan`, `orbit`, `polaroids`, `sticker {image:"@speaker",twin:true}`, `wordWall`, `neon`, `bloom`, `scrapbook`, `keycaps`, `productCard`, `scrollList`, `splitScreen`), or the `creator-effects-short` recipe | HTML templates of the same look (they can't show the speaker's live shot or stand behind her) |
| A line that asks for one picture-around-the-speaker moment: their own output, a reveal of a set, their tools, memories, two sides of themselves, the one word the video is about, a named product with a price, a long list said fast, "three ways" | ONE creator effect on that word (`reelWall`, `cardFan`, `orbit`, `polaroids`, twin `sticker`, `wordWall`, `productCard`, `scrollList`, `splitScreen`): reference/motion-elements.md "When a creator effect fits"; 2-4 per Short, 0-2 per long-form video | an effect where no line calls for it; behind / around effects on a screen recording or a two-person layout |
| Punch-in on the payoff line | `project.add-zoom` (default), or `project.add-motion` keyframes for a snap without the swoosh | both on the same beat |
| Gentle push on a face / full-height run, held to the cut | `project.add-zoom --scale=1.066 --rampMs=<duration> --easing=ease-in-out --release=cut --soundUrl=none` (1.09 / 1.17 with a 0.5 s ramp for a quicker push) | the classic 1.25x punch that zooms back out |
| Camera shake on a landing (a card or word that lands) | `project.add-zoom --scale=1 --durationMs=700 --shake='{"amount":8,"axis":"y"}' --soundUrl=none` | a slam motion element just for the kick |
| Speaker's head breaking out of a panel; speaker framed by face size / eye line in a layout | `project.add-clip-transform-region` on a cam-* preset with `popOut`, `framing`, `rect`, `frame` (reference/video-authoring.md 5b) | a person cut-out sticker over a cropped panel |
| The speaker beside, above or in a corner of a picture / clip / graphic (product shot, screenshot, reaction clip, two angles) | `project.add-layout` with `slots` (`project.list-layouts` for the ids); leave a slot out when the person should pick the media | a free-floating overlay box over the face |
| Glow, light leak, texture over footage | `--blendMode` on the overlay / FX / adjustment (`screen` drops black, `multiply` drops white, `softLight` / `overlay` lay texture in) | an opaque overlay |
| A zoom you need to shape frame by frame | `project.convert-to-keyframes --regionId=<zoomId>` | re-placing zooms by hand |

Restraint and variety (defaults; the user's style or recipe wins):
- **Don't use a 2.0 tool just because it exists.** Each move answers a moment
  in the table. A clean cut with good captions beats a busy one.
- **Frequency caps.** Long-form: at most one behind-the-presenter title per
  chapter (roughly one per 2–4 min), one freeze and one reverse per video, one
  adjustment look per video, ramps only where the footage has dead stretches.
  Shorts (≤60 s): one behind-the-person title (the hook), one freeze, two
  caption moves.
- **Never stack.** One thing changes at a time: no freeze + zoom + graphic on
  the same moment, no mask reveal on top of a set-animation entrance, ≥3 s
  between moves on long-form.
- **Keep the speaker.** On on-camera long-form the face stays full frame for at
  least half the runtime; behind-the-person titles, masks and adjustment layers
  sit over the full-frame shot, never over a camera-card slide or a graphic.
- **Vary.** Don't repeat one move on consecutive beats; alternate with zooms,
  graphics and plain footage.
- **Verify every move.** After each 2.0 move, call `project.render-frame` at
  its midpoint (or `project.render-sheet --fromMs --toMs --sampling=overlays`
  for anything that enters, leaves or moves) and look at it; this overrides any "don't
  render" rule about motion_screenshot. Check: the head covers part of the
  title but it still reads; captions clear of the lower third; the key is
  clean; text inside the frame. Ramps and freezes change the output length: re-read
  `editedDurationMs` before placing later edited-time regions.

### On-screen text and clicks (`project.screen-text`)

Screen recordings: the text on screen with exact positions, plus the recorded
clicks, for a moment or a span. Read-only; with no id it reads the project
open in the editor.

```
project.screen-text --atMs=12400 [--spanMs=1500]       # the moment (edited ms) +/- 1.5 s
project.screen-text --fromMs=10000 --toMs=20000        # a span
project.screen-text --query="Export" [--atMs | --fromMs --toMs]  # find text; no range = the whole edit
                    [--clipId] [--limit=40]
```

- Read on the device (Apple Vision on macOS, Windows OCR on Windows) just
  before every recorded click, every 2 s and at `atMs`, and cached per
  recording: a moment already read answers at once; otherwise the call
  returns `{ jobId }` and `job.wait` gives the result.
- `items[]`: `text` (for a query: the matched words, `line` = the whole line,
  `score`), `rect` / `paddedRect` / `center` in VIDEO space (0-1 of the video
  as shown, crop applied: what `add-spotlight` x / y / width / height and
  `add-zoom` focusX / focusY take; they follow the video through zooms),
  `annotationBox` (the padded rect in canvas %, for `add-annotation`, as drawn at `atMs` with
  that moment's zoom), `atMs`, `firstSeenMs` / `lastSeenMs` (edited ms, the
  sampled frames it was on screen in), `sourceRect` (0-1 of the recording).
  Without a query, items are ordered by nearness to the clicks in the range.
- `clicks[]`: `atMs` (edited), `point` (video space), `annotationPoint`
  (canvas %), `sourcePoint`, `nearestText` (the text under the click).
- `hiddenByCrop` counts text the crop cuts off; `notes[]` say when there is no
  cursor telemetry (imported videos: no clicks) or the crop couldn't be read
  (then `rect` is 0-1 of the full recording and `annotationBox` is missing).
- No match for a query: try one distinctive word, a wider span, or look at the
  frame with `project.render-frame`.

### MUST ASK (only when context is missing)

<HARD-GATE>
Before `project.new`, `project.add-*`, `motion.generate` or `motion.render-html`
calls that depend on user-specific information, you MUST have:

**1. Destination profile.** It drives aspect, pacing, zoom cadence, captions
and lower thirds (music and intro/outro stay opt-in). Infer first, in order —
first match wins; everything after the user's own words comes from one
`project.read --includeTranscript=false`:
- "Shorts" / "TikTok" / "Reels" / "Instagram story" / "vertical" / "phone" → **`shorts`** (9:16)
- "LinkedIn" / "client pitch" / "professional" / "corporate" → **`linkedin`**
- "Loom" / "internal" / "async update" / "for the team" / "quick video" → **`loom`**
- "YouTube" / "long-form" / "tutorial" / "vlog" / "channel" → **`youtube-long`**
- Project made by `project.fork-from-shot`, or project aspect already 9:16 / 1:1 → **`shorts`**
- Workspace project defaults name a destination → use it
- Duration: ≤ 90s → **`shorts`** (any orientation; a landscape short gets
  reframed); > 8 min → **`youtube-long`** (or `loom` for a screen recording with
  cursor telemetry and no framing); 90s–8 min → content type as tiebreaker
  (screen recording → youtube-long/loom; phone-framed talking head → shorts),
  else ASK
- Portrait source, no other signal → `shorts`; landscape → `youtube-long`
- Ambiguous or no clips → ASK ONE QUESTION: *"Where is this going — YouTube
  long-form, Shorts/TikTok/Reels, LinkedIn, or internal/async (Loom-style)?"*

"Just go" / "use defaults" → `youtube-long` unless the duration band says
shorts. LONG recording + short-form ask ("make a short from this") = the
fork-from-shot pipeline (shorts.md), then the `shorts` profile on each fork.

**2. Lower-third content.** "Add a name plate" without the text → ask name +
subtitle in one message. Never invent a name or title. Skip for `shorts` /
`loom` (no lower thirds).

**3. Brand / style direction.** A named style or creator (Ali Abdaal, Vox,
MrBeast, MKBHD, Kurzgesagt, Linear…) → first `recipe.list`: a recipe whose
title or description names that style (e.g. Ali style, Vox paper-cut) runs the
whole edit. No recipe matches → a fitting template with its colors set via
`slots`; custom HTML (from `motion-philosophy.md` §1) only when none matches. No
style reference but multiple clips hinting at a brand → ask once: *"Any brand
colors, fonts, or visual references — or default look?"*

**4. Templated vs. custom for a from-scratch video (Mode B).** Ask once:
*"Templated quick version, or fully custom? For a promo I'd default to fully
custom scenes."* No preference → fully custom. (Never ask in Mode A.)

**5. Voiceover & music for a from-scratch promo.** If the brief doesn't say,
ask up front: *"Want a voiceover and/or a music bed? Both shape the timing."*
Narration: `media.generate-narration` (local Kokoro by default; cloud models
and the user's own ElevenLabs voices via `--model`). In the user's OWN voice:
`--model=zonos3-local` with a voice from `voice.list` (on device, free, 44
languages; no voice yet: `voice.record` opens the app's recorder for them,
`voice.create` makes one from a recording of them; in another language it
gets a native accent for Indian languages and sounds most like them with a
sample in that language, `voice.add-language` / `voice.record --voice
--language`, see reference/media-generation.md). Fish Audio, when connected, is the cloud
alternative for cloning (see "Connectors"). Music + SFX for a promo,
launch film or motion piece: **`media.compose-soundtrack`** is the default.
TEMPO FIRST: pick it with `media.beat-grid --duration --bpm` BEFORE timing
the film, put cuts on bar lines and landings, feature words and the logo on
beats, name them as cues, make the music answer them with `accents` (change,
hit, stab, chime, rise, stop) and fix every moment the result's `grid` reports
off the beat ([`reference/soundtrack.md`](soundtrack.md)).
Alternatives: `asset.list-music`, `media.generate-music` (Lyria only, ~30 s
instrumental clips; under a longer video: `project.add-audio --loop=true
--endMs=<video>`; MusicGen was removed for its non-commercial licence, so there is no
reference-track matching or custom length; change a placed track with
`media.regenerate-music --regionId` in place, paid); SFX: `asset.list-sounds`,
`media.generate-sound-effect`. With narration, generate the VO FIRST and time
each scene to its line. A generated narration placed with `project.add-audio`
goes into the transcript automatically (its script timed to the audio), and so
does a track added with `--audioKind=voice`; pass `--transcribe=true` (or
`--audioKind=voice`) for any OTHER voiceover. `job.wait` the `transcribeJobId`
before captions. Never for music. A video whose voice is on audio tracks
(b-roll + imported voiceover files) has NO transcript until those tracks are
transcribed: titles, descriptions, chapters, Shorts and captions all need it.
`transcript.transcribe` covers them (voice tracks by default; a track it can't
tell from music is listed in `skippedOverlays`: pass `--overlayIds='["audio-N"]'`).
Detail: media-generation.md.

Services behind a connector (Higgsfield video, fal video with MiniMax H3,
HeyGen avatars, ElevenLabs, Fish Audio voices, Replicate): see "Connectors" before promising
anything.

Combine asks into a single message. If these are clear, proceed.
</HARD-GATE>

### DO BY DEFAULT, narrate transparently

Run these without asking and say what you did; all are reversible (trims are
spans, cleaned audio is a sibling file, generated text is text).

**Read `clipStates` first** (`project.read`): skip `transcript.transcribe` where
`transcribed: true` and `audio.enhance` where `voiceEnhanced` is set; only pass
un-processed clips. `contentIssues.total > 0` → run `find-issues` in the polish.

**`kind` decides the visual strategy** (don't guess from aspect ratio):
`camera` (talking head) or `upload` (imported) → no screen to zoom into, so lead
with a premium designed segment (`paper-panel` / `vox-side-panel` via
`project.add-designed-segment`); `screen` → cursor-telemetry zooms, never
camera-only clip-transform splits; `podcast` = a multi-party composite (host + up to three guests) that
edits as one clip. `kind` is stamped at capture since v1.28; older projects
get an inferred one (paired webcam or cursor telemetry → `screen`, managed-dir
media → `camera`, else `upload`) with `kindInferred: true`: **never assume `screen` when unsure** (it suppresses the camera
enhancements); treat doubt as `camera` or ask, then lock it with
`project.set-clip-kind --clipId --kind=camera|screen|upload|podcast`.

| Operation | Default |
|---|---|
| `transcript.remove-fillers` | Safe tier (um/uh/uhm/umm/hmm/hm + immediate repeats). `--aggressive=true` (like / you know / I mean…) only for a requested thorough cleanup. |
| `transcript.find-issues` → `delete-words` | Keep the most recent take; keep `severity: "low"`; ask when a repeat might be deliberate emphasis. |
| `transcript.edit-for-clarity` → `apply-clarity` | Only when the user wants the talk tighter. Show before/after and apply what they accept; nobody to ask: only `filler-phrase` / `repeat` / `retake`. Model unavailable: rules only, or pass your own picks as `--cuts`. |
| `transcript.remove-silences` | After content cleanup; 600ms default (don't raise it "to be safe"); two passes (word gaps + audio-level detection) like the UI button, so pauses the word timings run across are cut too. `removedCount: 0` comes with a warning saying why (`audioPauses` counts what the audio held): don't re-detect silences yourself. |
| `project.tidy-cuts` | Right after the cut passes (fillers, retakes, silences), before any graphics or zooms: resolves the cut pairs a few frames apart the stutter warnings name (merges wordless slivers, widens a sliver holding a word, snaps region edges onto cuts). `--dryRun=true` to show the user the count first; then run it. Read `remaining` / `unresolved` before saying the stutters are gone. The cut verbs already merge wordless slivers next to their own new cuts (`tidiedCuts`). |
| `audio.enhance` | Un-enhanced clips only, the defaults (Light + Studio mic sound on Apple silicon; don't pass `--strength` / `--restore`). `--keepBackground=true` for vlogs / ambience; no `--echo` (Enhance voice already removes room echo with the Studio AI model; only use `--echo` when the result reports the model did not run, i.e. fallback `denoiser: deepfilternet3`); `--strength=natural` / `strong` only when the user asks for fuller or punchier sound. Report the before/after loudness it returns. (`audio.clean` is a deprecated alias: Light.) |
| `caption.set-template` ("add captions", no style named) | Pick by format, always pass `--templateId`: vertical Shorts / Reels / TikTok → `hormoziEmphasis` (heavy white caps with a black outline, readable on any footage, key word highlighted); long-form / 16:9 / tutorials / talking heads → `classic` (clean white sentence-case text with an outline). Set the highlight to the brand colour when the brand kit has one (`caption.set-style --highlightColor`, or `--emphasisColor` on an emphasis template). Don't pick `glowStack` unless asked: its yellow-orange gradient fights most footage and brands. (New projects already start on these defaults by shape; set the template anyway so a native-aspect vertical video gets the vertical style.) A recipe's caption setting wins (some turn captions off). Animated styles for Shorts energy, `bold` / `editorial` for long-form: captions-metadata.md. "Highlight the key word" / Hormozi / Captions.ai-style looks → an emphasis template (`hormoziEmphasis`, `tiltedBox`, `serifItalic`, `condensedCaps`, `scriptKeyword`, `wordBoxes`, `goldSerif`, `keywordBox`, `limeItalic`): it marks the IMPORTANT word of each phrase (detected from the audio on apply), not the spoken one. |
| `llm.generate-title` / `-description` / `-timestamps` | After the edit pass; show them, let the user regenerate or edit. |
| Zoom moments | Pick from the transcript ("you said 'click here' at 12.4s — adding a zoom"). Don't pre-ask. |
| FX overlays | **Never by default**, only on explicit request, placed where they said. |

Good narration after a pass names the real count for every step:

> "Edited. • Transcribed both clips (136 words). • Removed 14 fillers + 3
> repeats (reversible). • Cut 2 bad takes (kept the cleaner second attempt).
> • Removed 67 silences (>600ms), ~48s of dead air. • Cleaned audio on both
> clips. • Zoom at 12.4s where you said 'click here'. • Captions on (Hormozi Emphasis).
> • Title: *'How I Built This in 24 Hours'*. Opening preview now."

### NEVER ASK about

Whether to remove fillers or repeated words, whether to clean audio, zoom
positions or focus points, caption colors / font sizes, whether to generate a
title / description / timestamps, whether to enable captions when they said
"add captions", lower-third design / colour. Just decide.

### Preview, then export. Never export, then preview.

Before the preview, a quick health check: `project.edit-tips --id=<uuid>`
(app 2.1.94 and later; instant, no AI). It lists what's still worth fixing, the
same tips the editor's character points out while the user edits: `slow-start`
(nobody speaks in the first seconds), `dead-air` (long pauses left after the
cuts), `clicks-without-zoom` (screen recordings), `fillers`, `duplicate-takes`
and `long-static` (45 s or more with no cut, zoom, graphic or speaker change).
Each tip has `ranges` (edited ms, plus source ms / `wordIds`) and
`fix.calls: [{ verb, args }]`: run those calls with the project id to fix it
(`duplicate-takes`: read the words first and keep the LAST take). A tip with
`dismissed: true` is a kind the user turned off for this project ("Don't
suggest this"): leave it unless it really matters. An empty `tips` list means
nothing obvious is left; don't chase `long-static` on a deliberate one-shot.

After a meaningful pass: `preview.show --id=<uuid>` → tell the user what you did
(`project.edit-summary --id` gives the lengths, counts and plain `highlights[]`
to report, far cheaper than `project.read`) → ask *"Does this look right?
Anything to tweak before I export?"* → only after explicit confirmation,
`export.start`. The preview shows every effect exactly as
the export renders it. An export takes 30–90s and writes a multi-MB MP4; one
wasted by skipping the preview is the worst failure in this surface.
