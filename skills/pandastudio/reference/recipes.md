# Recipes — reusable edit styles

A recipe is an edit that worked, saved so it can be run again on new footage:

- a **prompt** with fill-in blanks (`{{language}}`, `{{accentColor}}`) for the parts that depend on the video,
- a **fixed style**: the whole look of the reference edit, applied exactly: aspect ratio, the full caption look (template, words per line, position, font, colours, case, emphasis), the speaker background (none / blur / remove / studio), vertical framing, grade, camera layout, plus the B-roll rule and the title / callout design (fonts, colours, element family) that the agent must use verbatim,
- a **checklist** to verify with rendered frames before saying the edit is done.

Recipes are grouped by **format**: `short` (vertical Shorts / Reels / TikTok) and `long` (YouTube videos, product demos, courses, explainers). Starter recipes ship with the app; users can save their own per workspace. In the app, users find them in three places: the **Start from a recipe** row on the home screen (pick a recipe, then record, import or choose a project; the editor opens with that recipe ready), the suggestions in an empty AI chat, and the **Recipes** tab of the AI agent panel, where they fill the blanks and press **Run on this project**. After an edit, the chat offers **Save this edit as a recipe**, which asks you to run `recipe.save`.

## Starter recipes open a style pack

Every starter recipe names the native style pack that replaced it and the look
variant that reproduces it (`stylePack: { id, look, note?, fields }` on
`recipe.get`). `recipe.apply-style` then chooses that pack in that look
(`style.apply --pack --look`), and `recipe.render` returns the style flow
(cut rule, then `style.guide` + `style.write-plan` or `style.plan`) instead of
a prose prompt. Only the blanks in `stylePack.fields` apply. The user's own
recipes (saved, imported, learned) keep the prose flow described below.
PandaStudio 2.1.81 and later.

## Which recipes exist, and which to use

The catalog is live and changes without an app update, so this doc doesn't
list it. Ask the app:

- **`recipe.pick [--id=<project>]`**: no style named? The recipes that fit this
  project's format and footage, each with `pickWhen` (when it's the right
  pick), plus `defaultId` for this situation. Choose by what's said in the
  video (a long 16:9 video of one person to camera keeps its default, the
  Lesson style pack, unless the user asks for another look). This is the
  normal entry point. Situations: `<format>:<footage>`
  (e.g. `short:camera`), plus `short:camera:from-long` for a Short cut from a
  landscape long-form video (`fromLongForm: true`: a fork, a landscape
  source, or `--format=short` on a 16:9 project), which wins over
  `short:camera` there.
- **`recipe.ask-style [--id=<project>] [--recommended=<candidate id>]`**:
  let the user choose instead (PandaStudio 2.1.102 and later). The same
  candidates as `recipe.pick` (saved recipes first) appear in the open
  editor as a scrollable grid of picture cards, your pick marked
  Recommended; the user selects one and presses Use this. Use it whenever
  the user is there to answer and named no style: read the transcript
  first and pass your pick as `--recommended`. In PandaStudio's own chat it
  returns at once: end your turn, and the choice arrives as the user's next
  message ("My answer to ...: Ember Brief (style:ember-brief)"). From
  2.1.110 the user can also skip it: the id is then `none` (No style). Do
  the edit they asked for with no recipe, style pack or designed look, and
  take the current style off if they were changing one. Other
  agents get a `jobId`: tell the user to pick in PandaStudio, then
  `job.wait` it for `{ chosen: { id, title } }` (`chosen: null` when they
  closed it: use your pick). `--ids` limits and orders the cards. Fails with
  `no_editor` when no editor window is open, and `nothing_to_choose` when
  one or no style fits. Never in unattended runs (routines, schedules).
- **`recipe.list [--format=short|long] [--goal=...]`**: every recipe (the user's
  saved ones first), with `description` and `pickWhen`, when the user asks what
  styles exist. `--goal` (PandaStudio 2.1.110 and later) keeps the ones behind
  one of Home's cards: `talk` (a video of someone talking), `no-filming` (from
  an idea or a script), `product` (a product or website), `story` (drawn
  characters) or `podcast`. It also returns `defaultId { short, long }`, what
  Home's "Pick for me" uses. For a Short of
  someone talking, Home offers Cream Board, Glow Word and Velvet Studio and lets
  you choose by what is said. `clips` has no recipes: use `clips.make`.
- **`recipe.get --id`**: one recipe in full (blanks, fixed style, checklist).

Starter prompts name the 2.0 native moves where they fit (behind-the-presenter titles, caption moves, keyframed punch-ins, speed ramps, adjustment layers, audio ducking) and say "skip if the command doesn't exist", because the same catalog serves older apps. On 2.0, do them; on an older app, skip them silently.

Shorts recipes follow the short-form grammar measured across popular educator, business and podcast Shorts: no preamble (speech by 2.5 s), something visible changes every 3 to 8 s, graphics in the top ~40%, captions at chest height, faces never covered, end on the payoff.

A recipe's former ids (`aliases`, e.g. `saas-launch-film` after it merged into `motion-graphics-launch`) still work in `recipe.get`, `recipe.render` and `recipe.apply-style`; use the id `recipe.list` shows.

## A video started from Home

In PandaStudio 2.1.110 and later, Home asks "What do you want to make?" and
sends the filled-in form as the first message ("I chose ..., filled in the
form and pressed Make my video"). "Edit it for me" in the editor, offered after a
recording, sends the same. That message is the approval: propose the plan,
start it yourself and finish the video. The user watches in the full editor,
and follows your plan in the chat, so write step titles a beginner
understands, and use PandaStudio's own tools: shell commands that would need
approval are refused until the video is ready. They may edit meanwhile: keep
their changes. When the message says they chose "No style",
don't pick, ask about or apply a recipe or style pack. Ask (`chat.ask`)
only about money, credits or something only they have. With no image
service connected, use free pictures (`media.search-images`) without asking.

Two looks came with it: `website-walkthrough` (a narrated tour of a live site,
recorded with `recording.browser-demo`) and `cartoon-sketch` (people who talk to
each other, `sketch.*`). A story with animals or creatures suits
`drawn-documentary` / `drawn-story-short`: sketch characters are people. An
explainer with evidence, maps and numbers "like Vox" suits `paper-documentary`,
or `paper-explainer-short` as a Short.

## Running a recipe

Every recipe has an **input**: `footage` (the default; it edits a recording), `none` (it builds the whole video from scratch: promo, whiteboard) or `optional` (it uses the project's clips when there are any, otherwise builds from scratch). `recipe.get` returns it. Run a `none` recipe in an empty project: if the current project already has clips, ask the user before creating a new one with `project.new`. From the home screen, picking a no-footage recipe offers **Start a new video**, which creates the empty project and opens it with the recipe ready. That project opens on an empty canvas at the recipe's aspect ratio; no step needs an existing clip. Narration can come first: `project.add-audio --transcribe=true` on a project with no clip keeps the words and puts them on the first clip you add (a `media.image-to-video` still or a `project.add-clip` video / rendered graphic), so captions work once the pictures are in.

```bash
# 1. Find one (filter by format when you know the destination)
pandastudio recipe.list --format=long --json

# 2. Read its blanks, fixed style and checklist
pandastudio recipe.get --id=product-demo-walkthrough --json

# 3. Fill the blanks. Omitted blanks use their defaults, and anything still
#    empty comes back as "(you decide this from the video: <label>)" with its
#    label in `agentFilled` — read the transcript or render a frame and choose
#    it yourself.
#    EXCEPTION: fields with `fromUser: true` (the idea behind a faceless or
#    whiteboard video, a product name, website or offer) must come from the
#    user. recipe.render FAILS until they're given ("needs your input first"):
#    ask the user, never invent them. Fields with `allowScript: true` take an
#    idea OR the user's finished script: for a script pass
#    values.<key> = the script and values.<key>Kind = "script"; it's appended
#    to the prompt and must be narrated word for word. They also take the
#    user's OWN recorded narration: values.<key> = the audio file's absolute
#    path and values.<key>Kind = "recording"; the run adds it where the
#    pack's STYLE.md puts the narration and times every scene to it (no
#    script, no AI voice): a pack whose narration IS the main track
#    (whiteboard-explainer = faceless-long board mode) takes it with
#    project.add-clip (an audio-only main-track clip) + transcript.transcribe,
#    never project.add-voiceover (a voice track over an empty main track is a
#    0 s edit with no words); a pack with pictures on the main track takes it
#    with project.add-voiceover. Fields with `withRecording` (narrator voice,
#    length) are then filled from the recording.
#    Fields with `type: "images"` take the user's OWN pictures: pass
#    values.<key> as a JSON array (or newline list) of absolute image paths.
#    Empty renders as "none": generate the images with media.generate-image
#    (user's Replicate / Higgsfield connector), or, when neither is connected,
#    ask the user for images. Unless the field is `optional`, render fails
#    until `minCount` paths are given. At most `maxCount` are used.
#    A `look` field (TV-style explainer, educator chapters, course lesson,
#    punchy talking head) colours the panels, cards and background: "Match my
#    footage" (default: render a frame, light panels + dark text for a bright
#    shot, dark for a dark one, accent from the shot if the recipe's clashes),
#    "Light", "Dark" or "My brand colours". Leave it at the default unless the
#    user named a look. `chapters` = "Auto" scales the count to the length
#    (about one per 1-2 min; under a minute, 2 sections at most).
pandastudio recipe.render --id=product-demo-walkthrough \
  --values='{"product":"PandaStudio","featureCount":"3"}' --json
# → { prompt, runContext, values, checklist, agentFilled }
```

```bash
# 4. Apply the fixed style (aspect ratio, the full caption look, speaker
#    background, framing, wallpaper, camera layout, grade). Deterministic: do
#    this BEFORE the content work. It replaces an earlier recipe's look.
pandastudio recipe.apply-style --id=product-demo-walkthrough \
  --values='{"product":"PandaStudio"}' --json
# → { applied: ["Aspect ratio 16:9", "Captions off"], failed: [], notes: [], warnings: [] }
```

What `style` holds, and who applies it:

| key | shape | applied by |
|---|---|---|
| `captions` | `{ enabled, templateId?, wordsPerLine?, positionY?, style?: { fontFamily, fontSize, color, backgroundColor, highlightColor, highlightBackgroundColor, strokeColor, strokeWidth, uppercase, highlightMode, emphasisColor, emphasisBackgroundColor, emphasisScale, emphasisItalic, emphasisFontFamily, boxRotation } }` | apply-style via `caption.set-look`: the whole look REPLACES the current one, so a recipe run after another never keeps the last one's position or overrides |
| `speakerBackground` | `{ mode: none\|blur\|remove\|image, image?, strength?, outline? }` | apply-style via `project.set-speaker-background` (whole video; `none` clears a previous recipe's). The legacy `background` key (remove / image only) is still read when this is absent |
| `framing` | `{ shortsLayout: full\|camera-corner }` | apply-style via `project.set-shorts-layout` (camera-only footage) |
| `broll` | `{ use: none\|ask\|generate\|user-images, layout?: full\|split\|card, notes? }` | you: the moments depend on what's said; follow the rule exactly (`ask` = ask before generating) |
| `graphics` | `{ family?, titleFont?, bodyFont?, accentColor?, textColor?, surfaceColor?, notes? }` | you: every title, callout and card uses these exact fonts and colours |

**The target look, as pictures.** Most starter recipes (and recipes learned
from a reference) carry `lookFrames`: 3 to 6 stills of the finished look at
its key moments, each with what it shows. The run context lists them; before
the first edit call `recipe.look-frames --id=<recipe>` (over MCP the images are
attached) and look at every one. Match the look (caption size and position,
framing, where and how big cards and titles sit, how B-roll shows), never the
content (their words, people, logos, topic). When the edit is done,
`project.render-frame` at the matching beats and compare each with its still;
fix visible differences in the look before reporting done. A recipe saved with
`recipe.save` can carry its own `lookFrames` (`[{ src: absolute image path,
shows, atMs? }]`, up to 8): the store keeps a copy, and `.pandarecipe` exports
embed them. Stills from a prepared reference study (`opening.jpg`,
`overview-NNN.jpg`, `ending.jpg`, or the `referenceFrame` stills
`reference.compare` returns) are accepted here and ONLY here: they are the
comparison target, never media. The recipe marks them `fromReference: true`,
its copies stay guarded like the reference (any other verb refuses them with
`REFERENCE_MEDIA`), and `recipe.export` leaves them out of the shared file (its
result has a `note` saying how many stayed on this computer). Reference paths
anywhere else in the recipe (style images, wallpaper, previews, field
defaults) are still refused. Without `lookFrames`, `recipe.save` takes three stills of the edit it
was saved from (20%, 50%, 80% of the edited length; `--id` = that project,
default the one open in the editor; `--stills=false` skips it). They are the
recipe's cover on Home and the look the next run matches, so save from the
finished edit. The result says `stills: N` (0 with a `note` when there was no
project or nothing rendered).

Never change a fixed value because another looks better on this footage: the
recipe is a copy of a reference style. If the user asks for a change, change
that one thing (e.g. `caption.set-style --positionY`) and say so.

A recipe's `style` can carry the whole screen + camera layout, and apply-style
sets all of it: `screen` (`padding`, `borderRadius`, `shadow`, `fill`: `fit` |
`cover`) and `camera` (`layout`, `crop`, `cx`/`cy`/`scale`, `shape`,
`cornerRadius`, `borderWidth`/`borderColor`, `shadow`, `faceCentred`). Camera
steps are skipped when the project has no camera video. `warnings` flags
recordings whose shape doesn't match the canvas (e.g. a 16:10 Mac recording in a
16:9 project); with `fill: "cover"` the screen is scaled to fill the frame
instead of leaving a strip of wallpaper. Pass each warning on to the user.

Example, faceless Short from the user's own script:

```bash
pandastudio recipe.render --id=faceless-short \
  --values='{"topic":"Every summer the Eiffel Tower grows...","topicKind":"script"}' --json
```

Then do the edit on the current project: follow `prompt` for the content-dependent work, do anything listed in the apply-style `notes` yourself, and before reporting done, verify each checklist item with `project.render-frame` or `project.read`. When the user pressed Run in the app, the app ran apply-style first; the run context lists what the project holds (read back after applying) and anything that is NOT in it. Set what's missing rather than redoing the rest, and never assume a part is applied because a recipe says so. Report anything you couldn't complete.

When the user runs a recipe from the app, the in-app agent receives the same `runContext` in its editor context for that turn, so the flow is identical.

## Saving and sharing

- **"Save this as a recipe" / "remember this style"** after an edit came out right → `recipe.save --recipe='<json>'`. A recipe that builds on pictures can declare an images blank: `{ "key": "images", "label": "Your own images", "type": "images", "optional": true, "maxCount": 12 }` and use `{{images}}` in the prompt (the app shows a file picker and which image connector would generate them otherwise). Turn video-specific values (language, colors, product name, topic) into blanks with sensible defaults; put everything that defines the look in `style` (the full caption look with every value you set, the speaker background, framing, the B-roll rule and the title fonts and colours), not only in the prompt; write 3 to 6 checklist items a frame can confirm. Set `format` to `short` for vertical output and `long` otherwise (it's inferred from `aspectRatio` when omitted).
- `recipe.export --id=<id>` writes a `.pandarecipe` file (no project data or footage; look frames taken from a reference video stay on this computer). `recipe.import --file=<path>` adds one. Users can do both from the app: Import sits at the top of the Recipes tab, and Export (plus Delete, for their own) sits in a recipe's detail view.
- `recipe.delete --id=<id>` removes a saved recipe; starters can't be deleted.

## Caveats

- Recipes are guidance for an agent, not a macro: content steps (which beats get graphics, what the B-roll shows) are decided from the transcript each run, so results vary with the footage.
- A recipe that asks for things the footage can't support (a Short recipe on landscape footage, chapters on a 40-second clip) should be flagged to the user before running.
- Recipes declare the footage they need (`footageKinds`: camera, screen, podcast, audio, none). An audio-only project (a WAV / MP3 episode with no video) takes only recipes made for audio: `recipe.pick` offers no others, and `recipe.apply-style` / `recipe.render` fail on a camera or screen recipe with "This recipe needs camera footage; this project is audio only" without changing anything.

## Make a video like a reference (Home → Start from a proven edit → "Don't see your style?")

PandaStudio 2.1.47+, CLI / MCP 1.265.0+. The user pastes a YouTube, TikTok,
Instagram or X link or uploads an MP4 / MOV / WebM. Curated creator references
(`reference.gallery`: signed list on writepanda.ai of real creators' posts, each
with a prebuilt `recipeId`) appear on Home as the first cards of "Start from a
proven edit" (the recipe list), with the creator's video and credit: when the
user names one of those creators' edits, run its `recipeId` with `recipe.render`
directly; prepare the reference (`--galleryId`) only to study or compare it.
Then, for a pasted or uploaded reference:

| Step | Verb | Notes |
| --- | --- | --- |
| Check a link | `reference.check-link --url` | No download. YouTube / TikTok / Instagram / X single-video links only. |
| Bring it in + study | `reference.prepare --url \| --file \| --galleryId` | Job. yt-dlp on this computer, 30-min cap, same evidence as `recipe.prepare-reference`. Registers the reference with the guard. |
| Setup | `reference.analyze --id [--analysis]` | Job on the user's model (contact sheets attached), or your own analysis. ≤5 slots, footage first; rebuild list with reference times. |
| The edit | `reference.render --id --slots [--mode learn\|recipe] [--recipeId] [--saveRecipe] [--projectId] [--note]` | Returns the prompt to follow and `missing` slots. |
| Only save the style | `reference.render --id --mode save [--recipeTitle] [--note]` | The study-and-save prompt: a new personal recipe, no video now. |
| Check a rebuild | `reference.compare --id --frame --atMs` → `reference.score --id --element --score --note` | Side-by-side vs the reference; scores 1-5, ≥4 to move on. |
| Remember | `reference.attach --id --projectId [--recipeId] [--clear]` | Writes `reference` on the project (metadata only). |

Slot fills: `{ "mode": "file", "path" }`, `{ "mode": "files", "paths" }`
(footage takes), `{ "mode": "text", "text" }`, `{ "mode": "agent" }` (you
decide from the user's transcript / brand kit, or leave it out; never from the
reference). Footage can't be left to you.

Guard: every verb except `reference.*`, `recipe.prepare-reference` and
`audio.describe` refuses a path that is the reference, a byte-identical copy
(content fingerprint) or anything under its study folder, with
`details.code = "REFERENCE_MEDIA"`; export refuses a project using one. The
reference teaches the edit; it never appears in it.

## Learn an editing style from a reference

The Recipes tab has **Learn editing style**: choose a local reference or
download a YouTube/video link, name the recipe, prepare evidence, then start
the agent study. Preparation does not import the reference into the current
project. The agent studies it and saves a personal recipe; running that recipe
on new footage is a separate action. This does not retrain a model.

CLI/MCP: `recipe.prepare-reference --file=<absolute-video-path> --title=<name>`
returns a jobId. Wait for the job. Its result supplies a manifestPath, overview
sheets spanning the reference plus opening/ending frames, dense motion sheets,
scene-change candidates and mixed-audio excerpts. Read the manifest's sampling
metadata before interpreting timestamps. Sampling is not exhaustive. Inspect
additional native-rate windows for ambiguous motion; candidates can miss fades
and can include changes that are not cuts. References are limited to 30 min.

Read the whole-video evidence and record timestamped observations with
confidence levels. Capture typography, palette, pacing, holds, camera framing,
B-roll grammar, motion, transitions AND sound texture, envelope and event
alignment. Include straight cuts and silence. Learn film burns and other effects
when the reference uses them; never add a generic pack of effects by default.
Reference audio is a mix: exact sound assets may be unknown. Map to supported
bundled sounds/transitions/FX, label substitutions and unverified audio honestly.
Do not carry source footage, brands, statistics or absolute timestamps into the
new recipe; make the rules portable and content-dependent. Save through
recipe.save, read it back and validate its defaults with recipe.render. Preserve
the user's current project throughout the study.

Review the recipe against evidence, fix the largest discrepancy and retain a
short findings ledger. Review actual rendered frames and decoded audio on the
next application, not only the plan. This evidence-first review approach is
informed by [Motion Video Kit](https://github.com/echris6/motion-video-kit),
particularly its motion vocabulary and render/critic/verification workflow.
Its launch-film pacing targets are not universal defaults for other genres.

### Chat references ("@" in the in-app chat)

In the in-app chat the user can type `@` to point at a recipe, a graphic
(template or catalog item), a brand asset, a file in the current project
(clip, overlay, audio track), another project, or a moment (the playhead frame
or a selected range). Their message keeps the `@Label` text; the turn's editor
context carries a "References the user picked with @" block, one JSON entry
per chip: `label`, `type`, `id`, `read` (`tool` = the MCP tool, `command` = the
CLI verb, `args` = valid arguments), optional `use`, `detail` (paths, edited
ms) and `image` (the attached poster or frame). Read each reference with its
tool before acting on it: `recipe_get`, `motion_list` (templates),
`motion_catalog_item`, `brand_list_assets`, `project_read`,
`project_render_frame` / `project_render_sheet` (moments). Moment and overlay
times are edited ms. Another project is a reference to learn from; edit it only
when the user asks.
