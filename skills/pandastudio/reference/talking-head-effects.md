# Talking-head edits from the effects library (PandaStudio 2.1.93+)

A talking-head video (one person to camera, long-form or a Short, also a
screen recording with the presenter's camera) edited the way a good human
editor does it: reach for what PandaStudio already draws well, and spend your
own effort only where the viewer needs something explained.

Three kinds of graphic, in this order of preference:

1. **The library** (no rendering, editable on the timeline, preview = export):
   native motion elements and their looks, creator effects, VFX presets that
   ride the person, and the prebuilt motion-graphic templates.
2. **A library piece you configure**: the same elements given real content
   from the speech (a `diagram` journey with the speaker's own steps, a
   `chart` with the number they said, a `compare` of the two options they
   weigh). Most "explain this" beats end here.
3. **Your own animation** (`motion.render-html`, keyframed): only for an
   explanation no library piece can show (a mechanism, how a system's parts
   move, a cause and its effect, a picture of an idea). 1-3 per long video,
   0-1 per Short.

Never rebuild in HTML what the library already draws (a keyword, a list, a
number, a chart, a lower third, a comment card, a process).

## When this playbook runs

- The user asks for a talking-head edit "with effects", "make it engaging",
  "use the effects library", "edit it like a YouTuber", or names this
  playbook.
- A full polish of a talking head or a camera + screen recording when the
  user did not pick a style pack or recipe and does not want one.
- Inside a style pack edit it does not run: the pack places everything
  (SKILL.md "Style packs"). Don't mix the two in one project.

## The order of work

1. **Clean-up** (SKILL.md "The default edit pipeline" steps 1-6): transcribe,
   fillers, misheard names, retakes, silences, tidy-cuts, Enhance voice in the
   background. Graphics come after the cuts: they anchor on words.
2. **Base layer**: captions (16:9 `classic`, 9:16 `hormoziEmphasis`, or the
   user's), `project.detect-face` (every behind / around effect and VFX
   preset centres on it), and on a camera + screen recording the layout
   (below).
3. **Beat map**: `transcript.get --format=text`, then a list of beats: time,
   the words, the kind of beat (table below), the strength (1 a passing
   mention, 3 the line the video is about). Keep the strongest beat in every
   30 s of runtime (every 5-6 s on a Short), demo stretches included, plus
   any other strength-3 line: an 8-minute video keeps 16-20 beats. The rest
   of each window stays the plain speaker.
4. **Choose one treatment per kept beat** from the table, varying as you go
   (rhythm rules below). Fetch the menus once, not per beat: `vfx.list`
   (presets), `motion.list --aspect=<16:9|9:16>` (templates),
   `project.list-motion-elements --catalog=true` (element types and looks).
5. **Place** them all in one `project.add-motion-elements` batch (plus the
   VFX presets and templates the beats chose), each anchored on its word
   (`wordId`, or `cueWordIds` for lists). Zooms on the strong lines left
   without a graphic.
6. **Author** the 1-3 explainers that need it (below).
7. **Density check and review** (below), fix, then write the title,
   description and chapters without asking (`llm.generate-title`,
   `llm.generate-description`, `llm.generate-timestamps`).

In a written plan (`plan.propose`), the effects step says what it will do in
numbers ("about 18 moments: 6 restaged chat replies, 4 step titles, 3 lists,
a comparison, a hub diagram, 2 kinetic phrases, the end card"), so the user
sees the scale before pressing Start.

## Beat → treatment

First choice in bold; alternatives after it. "16:9" and "9:16" mark the
format a choice suits; no mark = both. For more options on a beat, or a beat
the table lacks, `library.find --moment=<beat> --id=<project>` ranks the whole
library for it (format from the project's aspect; `explain` / `scene` /
`concept` come back `decision: "author"`: the section "Your own animation").

| beat | what the speaker says | reach for |
|---|---|---|
| **Hook** (first 3-10 s) | the promise, the problem, the surprising claim | **`project.add-title-behind`** (1-3 words behind the head, needs headroom) · VFX `title-reveal` / `gold-serif-behind` / `editorial-poster` · `keyword` with `motion: "reveal"` · `project.add-3d-captions` for a 5-20 s hook (locked medium shot) · `ribbon spiral` (9:16) |
| **Name / intro** | "I'm Kamal, I build…" | **`lowerThird`** (look plate or typewriter `lines`) · VFX `nameTag` effect |
| **Topic / chapter turn** | "First…", "Now let's talk about…" | **`keyword`** `look: "poster"` with a `kicker` ("Part 2") · `project.add-title-behind` (16:9, once per chapter at most) · the `chapter` tracker pill for a chaptered long video |
| **Key term** | the word the point turns on | **`keyword`** on the stressed word (`tilt3d`, `whip`, `blocks` for variety) · `highlight` `look: "brush"` · `neon` / `bloom` / `scrapbook` by mood |
| **A punchy phrase said word by word** | a slogan, "delete, rewrite, ship" | **`kineticText`** (`land`, `clones`, `roll`, `select` for an edit / correction) |
| **Alternatives or qualities in a row** | "faster, simpler, cheaper", "people call me…" | **`wordDrum`** (`drum`, `wheel`; `cloud` around the person) |
| **A list of 2-6 steps or points** | "three things", "step one…" | **`steps`** with `cueWordIds` · VFX `step-sequence` / `step-trail` / `steps-list` · `card` with rows |
| **A long list said fast** | "tools, songs, channels…", "and a hundred more" | **`scrollList`** · `ticker` (`rows`, `path: "wave"`) · VFX `cascading-ticker` |
| **A number that matters** | "300 videos", "40% faster" | **`count`** · `chart` (`bars`, `line`, `meter`) when there are several numbers · VFX `number-counter` |
| **Before / after, A vs B, old vs new** | "most people do X, I do Y" | **`compare`** (`panels`, `faceoff`, `wipe`, `swap`) |
| **A process, input → output, a loop** | "you record, it cuts, it captions, you post" | **`diagram`** `journey` (steps acting on one thing), `flow`, `tour` (4-8 steps), `cycle` (a loop) · `link` `chain` · never a numbered list |
| **How things connect** | "it talks to Gmail, Slack and Stripe" | **`diagram`** `hub` / `satellites` · `link` `hub` · `orbit` with `labels` around the person |
| **Someone asks an app / an AI** | "I asked it to…", "you type…" | **`assistant`** (`answer`, `search`, `chat`) · VFX `ai-chat` / `ask-anything` / `prompt-typewriter` |
| **Proof from people** | a comment, a review, a DM they read out | **`socialCard`** (`comment`, `thread`, `bubbles`, `notice`) with the real words · VFX `comment-card` / `comment-thread` |
| **A product, an app, a site** | "this is the app", "go to the site" | **`device`** (`browser`, `laptop`, `phone`, `window`) with a real capture (`style.capture`, the user's picture, or a frame of the recording) · `productCard` only with a named price |
| **Code, a command, a shortcut** | "run this", "press command K" | **`device`** `code` / `terminal` · `keycaps` (up to 24 letters) |
| **Their own output, reach or set of things** | "I've made 300 videos", "here are the five options" | creator effects: **`reelWall`**, `cardFan`, `mediaRig`, `polaroids` (their own photos), `orbit` (see motion-elements.md "When a creator effect fits") |
| **Two sides of themselves** | "part of me thinks…" | twin **`sticker`** `{ image: "@speaker", twin: true }` |
| **Mood shift, aside, "imagine…"** | a story turn, a flashback | **`project.add-adjustment`** (one look per meaning) · `project.add-freeze-frame` on the turn |
| **A mechanism or an idea no element shows** | why something happens, how the parts move | **your own animation** (below) |
| **Call to action / ending** | "subscribe", "link below", the takeaway | **`endCard`** · `card` with the three takeaways · VFX `logo-ending` |

Every text, number, quote, comment and capture comes from what the speaker
says or the user's own material. Never invent a statistic, a review, a
follower count or a product screen.

## One look across the video

Choose it once, before placing anything: the brand kit
(`workspace.get-brand`) if there is one, else one accent colour that suits the
footage and one family. Pass the same `style.accent` (and `style.highlight`)
on every element and VFX preset, and use the same accent in authored HTML.
One entrance family for cards (`motion: { enter: "blur-rise" }` or `settle`)
so they read as one set. Different element types are fine; different colour
schemes on every beat are not.

## A screen recording with the presenter's camera

Frame it the way the Screen walkthrough style does, so the two look like one
product: the screen edge to edge, the presenter big in a tall card at the
side, never the recording's small corner bubble. Two kinds of stretch:

- **Demo stretches** (they click, type, show a result; usually most of the
  video): the walkthrough card, one region per stretch,
  `project.add-clip-transform-region --preset=custom --startMs --endMs
  --webcamCx=0.16 --webcamCy=0.5 --webcamScale=2.9 --webcamCropX=0.3
  --webcamCropY=0 --webcamCropWidth=0.4 --webcamCropHeight=1` (the portrait
  middle of the camera frame, card on the left third). Where the card would
  cover what they are showing, the mirror: `--webcamCx=0.84`. The effects go
  on the other side of the frame (`zone` `{x: 66, ...}` with the card left,
  `{x: 34, ...}` with it right), clear of the action.
- **Talk stretches** (they explain, tell a story, react or turn to the viewer,
  and the screen shows nothing new): face to face, the whole camera frame,
  `project.add-clip-transform-region --preset=cam-full --startMs --endMs`
  (with `framing` for a face-sized crop). The talk beats from the table
  happen here. The card comes back when they start doing something on screen.

Some camera files carry black borders baked into the picture (a camera
captured through another app). Render one frame of a face-to-face stretch:
if the camera sits inside black edges, crop to the picture inside them with
the section's `--webcamCropX/Y/Width/Height` (the same edges on the card and
on the full-frame sections), never the whole camera frame `0,0,1,1`.

Open on face with the name lower third if the recording starts on camera,
else on the card. A demo is not a graphics-free zone: a viewer can't read
small UI text on a phone. Restage what matters on screen, on the word that
names it, on the free side of the card and away from where the action is:
  - an AI's reply, a chat or a prompt they type → `assistant` (`chat` with
    the real messages, `answer` with the real rows);
  - a list of options, settings or permissions they go through → `card` rows
    or `steps`, ticking off as they are chosen;
  - a notification, an email, a comment that arrives → `socialCard`
    (`notice`, `comment`) with the real text;
  - who does what, a hand-off between people or tools → `diagram` (`hub`,
    `flow`) or `link`;
  - each new step of the demo ("now let's set up the routine") → the
    `chapter` pill (`noun: "Step"`, `index` / `total`, the title beside it);
  - a click that matters → a callout (`project.add-annotation
    --type=callout`). The recording's cursor zooms already follow the clicks:
    don't add your own zooms in a demo.

  Over a screen, every piece needs its own plate: an app screen is light and
  busy, so bare type (`steps`, `keyword`, `kineticText`, `wordDrum`) vanishes
  into it. Use the plated pieces in a demo (`card`, `assistant`,
  `socialCard`, `chip`, `compare` / `diagram` / `chart` with `panel: "solid"`
  or `"glass"`), or give the element a dark
  `style.surface`; keep bare type for the talk stretches, where the presenter
  is behind it. Keep it clear of the caption band (`caption.move
  --whileRegionId` when they meet).

Plan the split on the beat map before placing graphics, merge stretches
shorter than about 6 s into their neighbours, and keep the switches on
sentence boundaries. What a camera + screen recording can't do: VFX presets
and effects track the people in the clip's main video (the screen), so they
cannot follow the presenter's camera; use native elements and creator effects
on the talk stretches instead. Behind and around effects need the person
matte of the camera (`cam-full` on a camera with a matte); check the frame,
and fall back to a front element when the speaker isn't cut out.

## Your own animation (explainers)

For a beat the table sends here, or a library piece that can't carry the idea
after you tried one:

- **Script it first**: one sentence of what the viewer should understand,
  the 2-4 visual states that show it, and the word each state lands on.
- **Layout**: 16:9 graphic on the left with the speaker in a portrait card,
  `project.add-clip-transform-region --preset=cam-right-portrait` for the same
  span; 9:16 graphic in the top half, `cam-bottom-half`. Full frame only for a
  short, dense moment.
- **Build**: `motion.render-html` with inline HTML (GSAP from
  `_shared/gsap.min.js`, CSS keyframes, SVG), 6-12 s, states timed to the
  word times (`transcript.get --format=compact` gives edited ms), the video's
  accent and family, transparent where the speaker card sits. Follow
  `reference/custom-html.md` and `motion-philosophy.md` (motion that means
  something: a thing travels, grows, splits, connects; never a slide of
  bullets).
- **Check**: `motion.screenshot` at each state before placing, then
  `project.add-motion-graphic --fromJob --atMs --durationMs`.

## Rhythm

| | long-form (16:9) | Short (9:16, 15-60 s) |
|---|---|---|
| graphic moments | one every 20-40 s on average, closer in the hook | one every 3-6 s |
| plain speaker (no graphic) | at least half the runtime | at least 30% |
| creator effects | 0-2 per video, at real peaks | 2-4, never the same twice |
| VFX presets | 0-3 per video | 1-3 |
| authored explainers | 1-3 | 0-1 |
| title behind the head | 1 per chapter at most | 1 (the hook) |
| zooms | on the strong lines without a graphic | on the strong lines without a graphic |

- One thing changes at a time: no zoom, graphic and freeze on the same beat;
  at least 3 s between graphics on long-form (1.5 s on a Short).
- Never the same element type on two beats in a row; rotate the looks of the
  ones you reuse (a `keyword` reveal, then a `highlight` brush, then a
  `kineticText` land).
- Text stays on screen long enough to read (about letters / 15 + 1 s).
- A beat with nothing that fits gets nothing. A clean cut beats a decoration.

**Density check, before the review.** `project.timeline-summary` (no
window) returns `coverage`: graphic moments against the target (long-form one
per 30 s, a Short one per 6 s), the kinds used, and `bareStretches` (every
stretch over 60 s, or 10 s on a Short, with no graphic, with its first words).
`met: false` lists what is short. Go back through the beat map for each bare
stretch (demo stretches first), give it its moment, and add them in one more
`project.add-motion-elements` batch before you look at frames. The richer
pieces count most where a line fits (`kineticText`, `wordDrum`, `socialCard`,
`assistant`, `compare`, `diagram`), not only keywords and chips.
`plan.update-step` refuses `done` on the effects step of a playbook edit while
it is far below (under 75% of the moments, two kinds short, or a stretch over
twice the limit with nothing), and names the bare stretches. A stretch with
truly nothing to show stays the plain speaker: say so in the step result.

## Review before you show it

- `project.render-sheet --count=24` over the whole edit, then
  `project.render-frame` at the midpoint of each graphic you are unsure of.
- Check every frame: text inside the frame and off the face, captions clear
  of lower thirds and cards (`caption.move --whileRegionId`), behind effects
  actually behind the head, the accent the same everywhere, nothing stacked.
- Fix what you find, then look again. Report what you placed by beat
  (time, words, treatment) and which beats you left plain on purpose.
