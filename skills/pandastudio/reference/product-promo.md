<!-- Part of the pandastudio skill. Read FIRST for any product promo, launch film, feature teaser or app ad without a speaker. -->

# Product promos: the scene kit, real footage, animated type

Read this before you make a **product promo**: a launch film, a feature
teaser, a "what's new" reel, an app ad, a Product Hunt or X launch video,
anything where the product is the star and nobody talks to the camera.
(A creator talking to the camera with graphics around them is
[talking-head-effects.md](talking-head-effects.md) instead.)

## The route: build the film as a 3D scene, not as HTML

A promo is one 3D scene placed over the whole timeline, built from the
**scene kit's shot blocks**, with the voiceover, music and sound cues on the
timeline and animated titles on top.

1. `motion.scene-kit` lists the blocks and a whole starter film
   (`starter: "launch-film"`). Start from the starter, then swap and re-time
   blocks to the script. The blocks: `desk-opener` (a photoreal desk, the
   product on a laptop and a monitor, the camera dives into the screen),
   `window-feature` (the app window floating, feature words woven through
   it, parts of the screen lifting out), `prompt` (a request typed into the
   app, the cursor clicks send), `assemble` (the screen arriving in paper
   pieces), `phones` (one to three phones fanning out), `word-roll`,
   `kinetic` (a word wall on a flat colour), `end-card`.
2. **Real footage in every screen.** Every screen slot of a block takes a
   picture or a video clip: a path ending in `.mp4` / `.mov` / `.m4v` /
   `.webm`, or `{ video, start }` to start `start` seconds into it
   (PandaStudio 2.1.101 and later). Put the product working on the screens:
   a screen recording in `window-feature`, the editor in `prompt`, finished
   Shorts playing in `phones`, the raw talking head on the desk monitor.
   Stills are a fallback, not the plan.
3. `motion.render-scene` (stills first: `motion.scene-stills` at 4 to 6
   moments), then `motion.place-scene` over the timeline.
4. Voiceover (`project.add-voiceover`), music (`project.compose-soundtrack`
   or a library track) and sound cues on the cuts (`project.add-sound-cues`).
5. Animated titles over the film where a line must land (below), then export.

**HTML is for one overlay, never the film.** A hand-written HTML film is the
weak version every time: flat cards, few cuts, no camera. Use
`motion.render-html` only for a single graphic the kit has no block for, and
place it as an overlay of the scene (`overlays` in the scene) or on the
timeline.

## Pace: cut like a launch film

Top launch films cut every 1 to 2.5 seconds. Hold to it:

- **Shots of 1 to 2.5 s**, 15 to 25 cuts in 45 s. One block can hold several
  beats (window-feature words, phones headlines), so count beats, not blocks.
- **Cut on the voice's nouns**: each feature name lands as its picture does.
  Read the narration's word times (`transcript.get` on the voiceover) and set
  block `from` / `to` on them.
- **The product working within 10 s.** No long logo intro.
- **End card at most 10 %** of the length, logo and one call to action.
- **Photoreal only where it pays**: the opener. Path-traced shots cost about
  10 s a frame, raster shots a few milliseconds. Say the render time
  (`estimate`) before a Final render; export in Draft unless the user wants
  to wait.

## Type: animated titles and the type we already have

Type is punctuation: a few words per beat, big, high contrast.

**Inside the scene** (moves with the camera): the scene's `texts` (a headline
masked in) and `text3d` (3D words in the set). On a light set use `solid`
dark ink with one accent word (`*word*`); `neon` only on a dark set. Never a
pale glow on a cream room: it washes out.

**Over the film**: the native **`title`** element (PandaStudio 2.1.101 and
later): `project.add-motion-element { type: "title", content: { text,
animation }, atMs, durationMs }`, 79 animations (full list in
[motion-elements.md](motion-elements.md)). Pick by the beat's job:

| Beat | Animation |
|---|---|
| The hook, the first words | `slam-zoom`, `swing-pop`, `center-burst`, `title-push` |
| A feature name | `flip-pop`, `card-turn`, `domino`, `door-swing`, `whip` |
| A list of features | `word-bars`, `word-stack`, `pill-type` (a shape grows with the words) |
| AI, code, data | `decode`, `binary-decode`, `alphabet-roll`, `glitch` |
| A premium, polished line | `glide-type`, `soft-wave`, `focus-type`, `rack-focus` |
| Energy, a beat drop | `pop-letters`, `rubber-letters`, `coin-spin`, `rain-type` |
| Night, neon, gaming | `power-up`, `flicker-type-glow`, `neon-flow` |
| The call to action | `pill-type`, `card-type`, `marker-type` (then `hold: "shine"` or `"glow-pass"`), or `word-bars` with `hold: "pop-through"` |
| Calm, documentary | `rise-words`, `fade-words`, `blur-words`, `typewriter` |

**Colour and holds.** In a title, `*word*` sets the word in the italic serif
face; `{accent:word}` colours it in the accent (match the scene's green
accent words this way). A `hold` must move the same unit as the animation:
word animations take `pop-through` or `strata`; letter animations (the
sweeps, `pill-type`, `card-type`, `marker-type`, `decode`) take `shine`,
`glow-pass`, `wave-pass`, `colour-sweep`, `shimmer` or `neon-flow`. A
mismatched hold is refused.

One family per film, two at most: a film that uses ten animations looks like a
template sampler. Keep the brand accent in `style.accent`; the colour bands,
glows and tints run toward it.

**Lines in turn**: `title { text: "Record it once\nEdit by talking\nPost
everywhere", animation: "light-sweep", sequence: "lines" }` reveals one line
per beat under a band of light; any animation works with `sequence`.

**Finding a piece for a beat**: `library.find --moment=<hook | stat | list |
cta | product ...> --format=<short | long>` searches every library at once;
`explain` / `scene` / `concept` beats are authored.

**Type we already have** (use these before writing any HTML type):
- Native elements: `kineticText` (`land`, `clones`, `roll`, `select`, `board`),
  `keyword` looks (`poster`, `billing`, `tag`, `quote`, `slide` with `whip`),
  `behind` (`glow`, `chrome`), `wordDrum` (`wheel`, `drum`, `cloud`), `slam`,
  `endCard`, `chip` with `glowEdge` (a neon capsule: black plate, white label, a lit
  pink-violet-blue rim with a soft halo, traced in; as a label it is a "new"
  badge. The promo's call to action is `chip` with `button: true,
  glowEdge: true, cursor: true`, `zone.w` about 45, ALONE on a dark or black
  screen: a big neon button a pointer presses, the click sound on the press,
  2.1.101+. Without glowEdge the button is a lit solid-colour plate with an
  arrow, for a light scene. Never hand-build a CTA button in HTML), `ticker` (`path: "wave"` a big line riding
  a wave across; `enter: "scatter"` letters flying in as it scrolls; `rows` +
  `settle` racing rows), `lowerThird` typewriter with `lines` + `caretGlow`
  (lines typed under a glowing caret, each swept away), `diagram` look
  `flow` (step badges joined by a line drawing from one to the next),
  `scrollList` with `activeImage` (a list scrolling one row per item with a
  big picture of the active row).
- Catalog templates (`motion.catalog` with `query: "type"`, mounted in a
  `motion.render-html` overlay): `headline-slam`,
  `kinetic-center-build`, `kinetic-type-swap`, `per-word-rise`,
  `per-word-crossfade`, `text-stagger`, `text-shimmer`, `typewriter`,
  `typed-prompt`, `streaming-text`, `morph-text`, `type-match-cut`,
  `rgb-glitch-text`, `particle-text-dissolve`, `variable-axis-type`,
  `wordmark-tiles`, `titlecard-lockup`, `titlecard-calm`, `mk-emphasis-type`,
  `caption-kinetic-slam`.

## Check it like a viewer

- **Stills** at the hook, a feature beat, the call to action and the end
  card (`motion.scene-stills`). The critique flags `flat` (lifted blacks,
  a washed-out frame), clipped type and type over busy screens: fix every
  one. Device screens show the footage's exact pixels; a grey screen means
  someone set `lit: true` (leave it unset).
- **In motion**: render a strip of the export (`project.render-sheet`) and
  count the cuts against the pace rules above. Stills cannot show a slow film.
- **The first second**: the opening frame is the thumbnail on most feeds.
  It must be sharp, high contrast and already moving.

## Checklist

- [ ] Built from scene-kit blocks, real footage in the screens
- [ ] 15 to 25 cuts in 45 s, each feature on its noun
- [ ] Product working by 10 s, end card at most 10 %
- [ ] Titles: one animation family, dark ink on light sets
- [ ] Voiceover, music, sound cues on the cuts, levels at -14 LUFS
- [ ] Stills critique clean (no `flat`), strip checked for pace
- [ ] Render time said before any Final render
