# Motion Philosophy — the bar we author to

> **What changed (v1.32):** this file used to mix structural rules with strong
> aesthetic prescriptions ("dark-premium black canvas", "chrome-gradient
> headlines", "perspective grid + vignette + grain on every scene"). Those
> prescriptions made every output look the same and read as generic — they were
> the cause of the meh promo videos we kept hitting. The new contract is
> **brand-driven**: read the user's brand from the editor context (set in
> Settings → Connectors → Brand kit), and let the brand decide colors, type,
> mood. The rules here are about correctness and craft, not taste.

**Load this file BEFORE writing any motion graphic** — `motion.generate` with a
template, `motion.render-html` with custom HTML, lower-thirds, intros,
transitions. The rules below decide whether the result feels intentional or
defaulted.

> **The house standard.** How every promo and motion graphic MOVES (word-by-word
> blur reveals with ghost text, depth of field and rack focus, a camera that
> never stops, morph continuity, micro-interactions, sound on actions), the
> beat structure and the mandatory verification checklist live in
> [promo-and-mg-videos.md](promo-and-mg-videos.md), built on the `lf-kit.js`
> primitives in [saas-launch-film.md](saas-launch-film.md). This file is the
> engine contract and authoring discipline underneath it. Where an older rule
> here and the house standard disagree, the house standard wins.

> **Authoritative engine docs.** PandaStudio's motion-graphic pipeline is
> [Hyperframes](https://hyperframes.heygen.com/) (HeyGen's open-source HTML→video
> renderer). The composition / determinism / timeline rules in this file mirror
> their published guides — when in doubt, those win.
>
> - [Examples gallery](https://hyperframes.heygen.com/examples) — the aesthetic
>   minimum every motion graphic must clear
> - [Prompting guide](https://hyperframes.heygen.com/guides/prompting)
> - [Common mistakes](https://hyperframes.heygen.com/guides/common-mistakes)
> - [Hyperframes core SKILL.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/SKILL.md)

If you don't know what "good" looks like, the floor is: **static text fading in
on a flat background is the lowest tier of motion graphics, in any style.** The
bar is the launch-film grammar in promo-and-mg-videos.md.

---

## Approach

Every motion-graphic job follows the same five steps. Don't skip any.

### Step 1 — Discovery (for exploratory briefs only)

For specific requests ("add a title card with this exact text", "fix the timing
on scene 3", "regenerate scene 2 with a different stat"), skip this step and go
to Step 2.

For open-ended requests ("make me a product promo", "create something for the
intro"), understand intent before picking pixels:

- **Audience** — who watches this? Developers? Executives? General consumers?
- **Platform** — where does it play? YouTube, Shorts/TikTok/Reels, a hero on the
  landing page, an internal demo loop?
- **Priority** — what matters most: motion quality, content accuracy, brand
  fidelity, speed of turnaround?
- **Variations** — does the user want options to choose from, or a single best
  shot?

Ask two or three of these and wait. Don't ask five at once — the user gets
fatigued and stops engaging. For exploratory briefs you may **offer 2–3
variations** that differ meaningfully (different pacing, different energy levels,
different structural approaches — not just color swaps). Don't mandate this;
it's a tool, not a rule.

### Step 2 — Brand kit

**Read the brand kit from the editor-context snapshot** (the one you receive at
the top of every turn). It carries:

- `name`, `tagline`
- `colors`: `primary`, `accent`, `ink`, `background` (any subset may be set)
- `typography`: `display`, `body` (any subset may be set)
- `voice`: one of `minimal | bold | editorial | casual | corporate | playful`
- `logoPath`: an absolute path; pass it via `motion.render-html --assets` when a
  scene needs the logo on screen

> **Use these values verbatim.** Don't invent hex codes, don't substitute fonts.
> If the brand says `primary: #6B4FFF`, that purple is the dominant accent. If it
> says `display: Bricolage Grotesque`, use Bricolage Grotesque — not Inter.

**When the brand kit is empty** (or missing fields like `colors.accent`), the
editor-context block tells you so. **Do not invent a default look.** Three valid
moves, in priority order:

1. **Ask the user inline** for the missing field (`"Quick — what's the brand
   color? Drop a hex code, or 'use default'."`).
2. **Fall back to the neutral house-style defaults** in [house-style.md](./house-style.md).
   Load that file when at least one brand field is missing AND the user said "just
   pick something."
3. **Refuse** if the user explicitly asked for branded content (e.g., "make the
   outro with my logo") and the brand has no `name`/`logoPath`. Surface the
   blocker before authoring.

`voice` is the most powerful single field. It drives motion energy and copy
tone, not specific recipes. See [house-style.md](./house-style.md) §"Voice → motion
defaults" for what each voice typically implies — those are STARTING points, not
mandates.

### Step 3 — Plan

Before writing HTML, think at a high level:

1. **Story** — what should the viewer experience? Identify the narrative arc, the
   key moments, the emotional beats.
2. **Structure** — how many scenes? Which are full-bleed scenes (cover the frame),
   which are companion graphics (overlay a talking host)? **For anything with 3
   or more distinct beats (typical promos, explainers, anything ≥10s total),
   plan to render each scene as a SEPARATE motion graphic and add each as a
   sequential clip on the timeline** — not one monolithic 30s MP4. See
   "Multi-scene authoring" below for the why and the how.
3. **Rhythm** — declare the scene rhythm before implementing. Which scenes are
   quick hits, which are holds, where does energy peak? Name the pattern:
   `fast-fast-SLOW-fast-shader-hold`. Pacing is *track-aware* — see §"Pacing" below.
4. **Timing** — total duration, where transitions land, which clips drive the
   length.
5. **Layout** — build the end state first (see "Layout Before Animation" below).
6. **Animate** — only now add motion using the rules below.

**Build what was asked.** A request for "a title card" is not a request for
"a title card + 3 supporting scenes + ambient music + captions." Every scene,
every element, every tween earns its place. If something additional would
genuinely improve the piece, **propose** it — don't add it.

For small edits (one color tweak, one timing adjustment, one element added),
skip directly to the rules.

### Multi-scene authoring (the default for promos)

If the brief is multi-scene (intro + problem + demo + CTA, or any explainer
arc with ≥3 distinct beats), **render each CHAPTER as its own motion graphic
and add each as a separate clip on the timeline.** Don't build one big 30s
HTML composition. A chapter is a stretch the camera and the morphs must keep
continuous (hook, miss-to-reveal-to-logo, one demo, the montage, the end
card): keep that stretch in ONE composition so the morph and the camera move
never cut. Chapter boundaries are where the standard allows a cut.

```bash
# From-scratch promo (no host footage): scenes become MAIN TRACK clips via
# project.add-clip. NOT add-motion-graphic — that's for graphics layered on
# top of existing footage (lower thirds, callouts), and there's no footage
# here. Overlays on an empty main track have nothing under them: the
# editor shows its empty canvas and the export has no length, because
# overlays compose ON the main track.
for SCENE in intro problem demo cta; do
  JOB=$(pandastudio motion.render-html --htmlPath="/tmp/$SCENE.html" \
    --durationMs=6000 --json | jq -r '.data.jobId')
  RESULT=$(pandastudio job.wait --id="$JOB" --timeoutMs=600000 --json)
  OUTPATH=$(echo "$RESULT" | jq -r '.data.job.result.outputPath')
  # Add as a primary clip on the main track. add-clip ffmpeg-probes the
  # MP4 duration; clips append at the end by default (or pass --atIndex).
  pandastudio project.add-clip --id="$PROJECT" --media="$OUTPATH"
done
```

(When the brief is "add a lower third over this recording," the host
video already sits on the main track — use `project.add-motion-graphic`
to layer the graphic on top instead. The verb choice is the entire
distinction between the two flows.)

Why this is the default for promos:

- **Targeted re-renders.** User says "scene 3 needs to be brighter" → you
  re-author and re-render that one scene (~30-60s) and swap the clip on the
  timeline. Versus a 30s monolith where one tweak forces a full 10-min redo.
- **The editor's primitives apply per-clip.** Each scene gets its own trim,
  speed region, FX, zoom, layout-transform. A single combined MP4 wastes
  all of that.
- **Reordering is a drag.** Literally. The user moves scenes around on the
  timeline; you don't need to rebuild a unified HTML.
- **Render time.** `motion.render-html` renders up to 10 minutes, but renders
  over 20 s capture on a single worker (frames stream into the encoder, so
  length costs time, not disk). Six 5-second renders finish sooner than one
  30s render.
- **Smaller renders are more reliable.** Each short scene renders well within
  the engine's memory/capture ceiling. NOTE: renders are **serial** — a
  single-render mutex means only one `motion.render-html` runs at a time (a
  second concurrent call returns `RENDER_BUSY`). Fire one, `job.wait`, repeat.
  The win over a single long render is reliability + reorderability, not
  parallelism.

When you DO want a single combined MP4 (e.g., user explicitly says "give me
one file I can post directly"), use `motion.concat` to stitch the scene MP4s
together — lossless, sub-second, no re-encode. But the timeline-first path
is the default; concat is the escape hatch.

**Single-scene graphics** (a lower third, a title card, a stat reveal, a
chapter divider) stay a single render → single clip. The multi-scene
pattern is only for compositions with multiple named beats. They follow the
same grammar: a word-by-word blur reveal instead of a fade, a slow push, a
rack focus between the parts.

### Step 4 — Layout Before Animation

Position every element where it should be at its **most visible moment** — the
frame where it's fully entered, correctly placed, not yet exiting. Write this as
static HTML+CSS first. **No GSAP yet.**

**Why this matters:** if you position elements at their animated *start* state
(offscreen, scaled to 0, opacity 0) and tween them to where you think they
should land, you're guessing the final layout. Overlaps stay invisible until the
video renders. By building the end state first, you can see and fix layout
problems before adding any motion.

The process:

1. **Identify the hero frame** for each scene — the moment when the most
   elements are simultaneously visible. That's the layout you build.
2. **Write static CSS** for that frame. The `.scene-content` container fills the
   full scene using `width: 100%; height: 100%; padding: Npx;` with
   `display: flex; flex-direction: column; gap: Npx; box-sizing: border-box`.
   Padding pushes content inward — never `position: absolute; top: Npx` on a
   content container. Absolute-positioned content containers overflow when the
   content is taller than the remaining space. Reserve `position: absolute` for
   decoratives only.
3. **Add entrances with `gsap.from()`** — animate FROM offscreen/invisible TO the
   CSS position. The CSS position is the ground truth; the tween describes the
   journey to get there.
4. **Add exits with `gsap.to()`** only on the final scene (see §"Scene
   transitions" below). All other scene-to-scene exits are handled by the
   transition.

```css
/* RIGHT — flex + padding fills any scene size deterministically. */
.scene-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  height: 100%;
  padding: 120px 160px;
  gap: 24px;
  box-sizing: border-box;
}

/* WRONG — hardcoded dimensions and absolute positioning. */
.scene-content {
  position: absolute;
  top: 200px;
  left: 160px;
  width: 1920px;
  height: 1080px;
  /* breaks when aspect or size changes; content overflows; not portable */
}
```

```js
// Animate INTO the resting positions.
tl.from(".title",    { y: 60, opacity: 0, duration: 0.6, ease: "power3.out" }, 0);
tl.from(".subtitle", { y: 40, opacity: 0, duration: 0.5, ease: "power3.out" }, 0.2);
tl.from(".logo",     { scale: 0.8, opacity: 0, duration: 0.4, ease: "power2.out" }, 0.3);
```

### Step 5 — Author

Write the HTML. Add the GSAP timeline. Set `data-duration` to the slot length.
Anchor the timeline with the no-op tween (see Rule 1 below). Verify with the
quality checks in §"Quality" before claiming done.

---

## Rules (non-negotiable)

These are about correctness, not taste. Violating any one of them produces a
broken composition — black-frame flashes, time-wobble, dropped scenes, off-by-
frames.

0. **Load GSAP via `<script src="_shared/gsap.min.js"></script>` — nothing else.**
   This is the single most common reason a custom composition renders as a
   **frozen, static frame with no animation at all.** The @hyperframes engine
   does NOT provide `gsap` as a global; your HTML must load it. The renderer
   **inlines the bundled library wherever it sees a gsap `<script src>`** — so
   reference it the way the templates do: `<script src="_shared/gsap.min.js">`.
   Do **NOT** use a bare `<script src="gsap.min.js">` (sits in no directory the
   render sandbox serves), a relative `../gsap.js`, or a CDN URL (the headless
   shell often has no network) — a dead `<script src>` fails **silently**: `gsap`
   is undefined, `gsap.timeline()` throws, nothing registers on
   `window.__timelines`, and the producer emits a static end-frame. The render
   "succeeds" and looks completely still. If you ever see a static render, check
   this FIRST. (The renderer now also fails loudly when a composition uses `gsap`
   with no inlined library, but `_shared/gsap.min.js` is the contract — use it.)

1. **Duration comes from `data-duration`; anchor the timeline to the full slot.**
   The bundled engine is **`@hyperframes/[email protected]`** (verified live, June 2026).
   The render length is taken from the root `data-duration`. **Include the
   `tl.to({}, { duration: SLOT }, 0)` anchor** so the timeline's own length spans
   the whole slot and the scene holds cleanly through its hold — every bundled
   template does this. Without it a timeline whose tweens end early can leave the
   seek mapping short. Treat the anchor as part of the boilerplate, not optional.

   ```js
   const tl = gsap.timeline({ paused: true });
   tl.to(...);   // entrances / motion (see Rule 12 for entrance patterns)
   tl.to({}, { duration: SLOT }, 0);      // anchor — extends timeline to the full slot
   window.__timelines["scene-id"] = tl;   // register so the engine can seek it
   ```

2. **Determinism is absolute.** No `setInterval`, `setTimeout`,
   async/await, or Promise-driven side effects in the render body.
   HyperFrames seeks deterministically frame-by-frame — every read must be
   reproducible. Drive everything off the paused timeline. The render makes
   your own `Math.random()` a seeded generator and `Date.now()` /
   `performance.now()` read the composition time (PandaStudio 2.1.93+;
   render-html warns that it did; older builds reject them). So random
   positions drawn while the scene is built are the same in every frame, but
   values drawn per frame are noise, not motion: compute motion from the
   timeline.

3. **No `repeat: -1`.** Infinite loops break the capture engine. Calculate the
   exact count from slot duration:
   `repeat: Math.ceil(SLOT / cycleDuration) - 1`.

4. **`{ paused: true }` on every timeline.** The player controls playback. Never
   call `tl.play()` / `tl.pause()` / `tl.seek()` from your code.

5. **Register every timeline.** Even single-scene compositions must do
   `window.__timelines["<composition-id>"] = tl`. Sub-compositions in
   sub-composition files do the same. Framework auto-nests sub-timelines — do
   NOT add them by hand.

6. **Synchronous construction.** Build the timeline at module top-level, not
   inside `async`, `setTimeout`, or `Promise.then`. The capture engine reads
   `window.__timelines` synchronously after page load. Fonts are embedded by
   the compiler — no need to wait.

7. **GSAP animates visuals only.** `opacity`, `x`, `y`, `scale`, `rotation`,
   `color`, `backgroundColor`, `borderRadius`, transforms. Do NOT animate
   `visibility`, `display`, or call `video.play()`/`audio.play()` from a tween.

8. **One animator per property.** Never animate the same property on the same
   element from multiple timelines simultaneously.

9. **Muted + playsinline on `<video>`.** Audio is always a separate `<audio>`
   element. If you need a video's audio, declare both elements.

10. **Use `tl.set(selector, vars, time)` for clip-scoped initial states**,
    never top-level `gsap.set()` on later-scene elements. Later scenes don't
    exist in the DOM at page load.

11. **No `<br>` inside flowing body text.** Forced breaks don't account for
    rendered font width — text that wraps naturally + a `<br>` produces an
    unwanted extra break and overlap. Use `max-width` and let it wrap.
    Exception: short display titles where each word is deliberately on its own
    line ("THE / IMMORTAL / GAME" at 130px).

12. **Entrances: animate from a hidden CSS base with `tl.to(...)` (the template
    pattern).** The engine seeks the paused timeline frame-by-frame; a completed
    tween HOLDS its end state for the rest of the timeline (standard GSAP — the
    anchor in Rule 1 keeps the timeline long enough to hold through the slot).
    So the proven, bullet-proof entrance is:
    - Give the element a **hidden CSS base** — `opacity: 0; transform: translateY(20px)`.
    - **Reveal it with `tl.to(...)`** to the visible state at a staggered offset:
      `tl.to('.title', { opacity: 1, y: 0, duration: 0.5 }, 0.3)`. Before its
      offset it's hidden (CSS base); during the tween it animates in; after, it
      holds visible. This is exactly what every bundled template does.

    ```css
    .title { opacity: 0; transform: translateY(20px); }   /* hidden base */
    ```
    ```js
    tl.to('.title', { opacity: 1, y: 0, duration: 0.5, ease: 'power3.out' }, 0.3);
    ```

    - **`gsap.from`/`fromTo` are also fine** — they define the hidden start
      explicitly and hold the end. Use whichever reads cleaner.
    - **Continuous motion** (camera push, drift, gradient sweep, an always-running
      waveform/EQ) is a full-`data-duration` tween — it carries life through the
      hold so a scene never feels frozen after its entrances finish.

    > **If a scene renders STATIC or flickers, it is almost never the entrance
    > style — it is GSAP failing to load (Rule 0) or a JS error in the timeline
    > IIFE (which stops registration on `window.__timelines`).** Check those
    > first. (Earlier skill versions blamed a "0.7.17 seek model that reverts to
    > CSS"; that was a misdiagnosis from a test where GSAP never loaded. There is
    > no such reversion — completed tweens hold normally.)

12b. **Never animate (or even render) a giant `box-shadow`.** The classic
    spotlight/dim trick — a small element with `box-shadow: 0 0 0 9999px rgba(...)`
    to darken everything around it — makes the frame-capture renderer rasterize a
    ~20,000px shadow every frame. It **exhausts the GPU and crashes the app**
    (especially when animated, and worst with a `backdrop-filter` in the same
    scene). To dim-except-a-region: use a **flat full-bleed scrim** (`inset:0;
    background: rgba(8,8,12,0.5)`, rasterized once) with a **bright ringed
    highlight** on top (`box-shadow: 0 0 0 3px <accent>, 0 0 46px <glow>`). Keep
    any box-shadow spread bounded (tens of px, not thousands). And animate
    **transforms** (`x`/`y`/`scale`), never layout properties (`left`/`top`/
    `width`) — layout animation forces per-frame relayout + repaint.

13. **One transform tween per element, ever.** Rule 8 generalized: never put two
    concurrent tweens that both touch transform (`x`/`y`/`scale`/`rotation`) on
    the same element, even from the same timeline — GSAP composes them onto one
    matrix and they fight. Combine into a single tween, or animate a wrapper
    element for the second motion.

14. **Transforms are a no-op on inline elements.** `x`/`y`/`scale`/`rotation`
    silently do nothing on an inline `<span>` or auto-width element. Give any
    transformed element `display: inline-block` / `block` (or a width) so the
    transform applies. Common trap with per-word kinetic typography.

---

## Scene Transitions

There are TWO valid transition models. Pick the one that matches your
authoring mode:

#### Multi-clip on the timeline (default for promos)

Each scene is its own MP4 clip on the timeline. Transitions live as editor
regions between them.

1. **Each chapter's HTML is reveal + hold, and the hold still moves.** Every
   element animates IN; after the reveal completes the chapter holds its
   final composition under a slow camera push for the remainder of
   `data-duration` (`LF.clock` or the `tl.to({}, { duration: SLOT }, 0)`
   anchor fixes the timeline length).
2. **No emptying exits.** No `gsap.to(..., { opacity: 0 })` on elements one
   by one, no scale-to-zero. The only exit is the chapter transition itself
   (the whole frame racking out of focus or dollying away), so the frame is
   full until the cut.
3. **Chapter cuts are rack focus, a whip or a camera move, authored in the
   compositions** (the outgoing chapter blurs or dollies out in its last
   0.2-0.4 s, the incoming one sharpens in). An editor transition region
   (`project.add-transition`) is the fallback when a chapter is re-used; a
   plain crossfade is the weakest option.
4. **Closing fade** (if any) — the LAST scene may fade out to black at
   its end via a tween; the editor doesn't need a region for that.

#### Single combined render (single-clip path)

One monolithic HTML composition with multiple GSAP-orchestrated scenes,
rendered to a single MP4 that lands as one clip on the timeline. Use when
the brief is short (≤10s) or when you need a transition technique GSAP
can do that the editor can't (motion-blur whip-streak between scenes, a
WebGL shader transition, etc.).

In this mode:

1. Same entrance-on-every-scene rule.
2. **The transition IS the exit** — implement the whip-streak / wipe /
   shader between scenes IN the GSAP timeline. The outgoing scene's
   content must still be fully visible at the moment the transition
   starts.
3. **No bare exit tweens** on intermediate scenes — they fade out by
   being COVERED by the transition, not by emptying themselves first.
4. Only the final scene may fade elements out.

```js
// RIGHT (single-clip path) — entrance only, transition handles the exit.
tl.from("#s1-title",    { y: 50, opacity: 0, duration: 0.7, ease: "power3.out" }, 0.3);
tl.from("#s1-subtitle", { y: 30, opacity: 0, duration: 0.5, ease: "power2.out" }, 0.6);
// NO exit tweens here.
tl.from("#s2-heading",  { x: -40, opacity: 0, duration: 0.6, ease: "expo.out" }, 8.0);

// WRONG — empties the scene before the transition can use it.
tl.to("#s1-title", { opacity: 0, y: -40, duration: 0.4 }, 6.5);
tl.to("#s1-subtitle", { opacity: 0, duration: 0.3 }, 6.7);
// Transition then fires on an already-empty frame.
```

---

## Composition contract — engine internals

Most of our renders are single standalone scenes (one root, one timeline) and
never touch this. Reach for it when you build ONE composition with multiple
timed clips, or split a scene into sub-composition files. All of the below is
verified against the bundled `@hyperframes/[email protected]` runtime.

### Tracks and clips (timed children of one composition)

A clip is any element that should appear and disappear at a specific time
within a single composition.

- **Mark it `class="clip"`** (omit on `<video>`/`<audio>` — media is handled
  separately). Without `class="clip"`, the element stays visible for the whole
  composition, ignoring its timing.
- **Time it with `data-start` (seconds) + `data-duration` (seconds).** A clip is
  visible on `[data-start, data-start + data-duration]`.
- **`data-track-index` is TEMPORAL, not visual.** Clips on the same track must
  NOT overlap in time (the runtime treats a track as a serial lane; overlap is
  undefined). Visual stacking is plain CSS `z-index` — not the track index.
  (`data-layer` is the old name for this attribute and is gone in 0.6.53; emit
  `data-track-index`.)
- **Clips must be DIRECT children of the composition root.** Wrapping them in a
  layout `<div>` breaks timing discovery.
- **Relative timing:** `data-start="intro + 2"` references another clip by id
  (start 2s after the `intro` clip). Useful for crossfade overlaps. No cycles.

### Sub-compositions (splitting a scene into its own file/element)

- The host slot carries `data-composition-src` (or `data-composition-file`) and
  its OWN `data-width`/`data-height`. Pass values in with `data-variable-values`.
- A sub-composition file's root MUST be wrapped in
  `<template id="<composition-id>-template">` — the runtime clones the
  `<template>` contents by that exact id. **Anything in `<head>` is discarded;**
  put every `<style>`, `<script>`, and bit of markup INSIDE the `<template>`.
- The host's `data-composition-id`, the sub-comp's internal root
  `data-composition-id`, and its `window.__timelines[...]` key must all be the
  SAME string (no `-mount`/`-slot` suffix; the `-template` suffix is only on the
  `<template>` element's `id`).
- **Don't `master.add(childTimeline)` by hand.** The framework auto-nests
  registered sub-timelines; manually adding them double-seeks and desyncs.

### Variables

Declare `data-composition-variables` on `<html>` (typed) and read them at
runtime with `window.__hyperframes.getVariables()`. This is how a single
template renders with different text/numbers per use without editing the HTML —
relevant if we ever parameterize a bundled template instead of string-replacing.

### Media placement (the black-frame trap)

- **A `<video>`/`<audio>` must be a DIRECT child of its host composition root.**
  Nested inside a wrapper `<div>` or a sub-comp `<template>`, it renders black.
- **A sub-composition cannot drive host media.** Animate media on the main
  timeline at global time.
- **Fades animate the `volume` property on the timeline** (not a CSS opacity on
  the media element). Trim the source in with `data-media-start`. (`data-has-audio`
  is a newer-engine attribute — NOT in 0.6.53, don't emit it.)

---

## Animation guardrails

Aesthetic guidance, not law. Break them when the brand or brief justifies it,
but justify it.

- **Offset the first animation 0.1–0.3s** (not t=0). A scene starting with
  motion on frame 0 reads abrupt because the prior transition is still
  resolving in the viewer's eye.
- **Eases by role, not by variety.** `expo.out`/`quint.out` for arrivals,
  the kit's `whoosh` eases for camera dollies, `linear` for slow pushes, a
  slight `back.out` only on small pops (icons, chips, pills). No elastic or
  bouncy eases on big elements.
- **Don't repeat an entrance pattern within a scene.** If the headline slid up,
  the subtitle slides from a different direction or scales rather than slides.
- **Avoid full-screen linear gradients on dark backgrounds.** H.264 bands them
  visibly. Use radial gradients or solid + localized glow.
- **Type sizing for rendered video.** Headlines 60px+, body 20px+, data labels
  16px+ at 1920×1080. Smaller reads fine on a monitor and illegible in a
  thumbnail.
- **`font-variant-numeric: tabular-nums`** on number columns and any animating
  count-up so digits don't jitter horizontally.
- **Entrances longer than exits, eases mirrored.** An element should arrive
  slower than it leaves (e.g. 0.5s in / 0.3s out) — arrivals invite the eye,
  exits get out of the way. And the direction matters: `ease: "*.out"` for
  entrances (decelerate into rest), `ease: "*.in"` for exits (accelerate away).
  Getting these backwards is the single most common motion tell. See
  [easing.md](./easing.md).
- **Speed encodes weight.** Pick duration by the feeling, not a habit:
  0.15–0.3s = urgent/snappy, 0.3–0.5s = professional default, 0.5–0.8s =
  weight/gravity, 0.8–2s = cinematic. Within a scene, the slowest beat should be
  ~3× the fastest — uniform timing reads as mechanical.
- **Stagger by importance, and keep it tight.** When revealing N items, the
  whole stagger should resolve in under ~500ms regardless of N (longer and the
  viewer waits). Order the reveal by importance, not DOM order. Prefer GSAP's
  built-in `stagger: { each: 0.06, from: "center" }` over N hand-delayed tweens —
  it's one tween, seek-stable, and `from: "center" | "edges" | "end"` gives the
  reveal a shape.
- **Every scene has a build / breathe / resolve arc.** Roughly: first ~30% of
  the slot brings elements in, the middle ~40% holds with micro-motion (the
  "breathe" — see below), the last ~30% sets up the exit/transition. A scene
  that's all entrance feels rushed; one that's all hold feels dead.

### Pacing

Different surfaces want different pacing. Pick by what the graphic is *for*:

| Surface | Beat length | Notes |
|---|---|---|
| **Hero / promo scene** (full-bleed, dominant on screen) | ~1.2–1.8s per beat | The viewer is watching the graphic. Move fast. |
| **Talking-head companion** (lower-third, side panel, stat callout) | 3–8s per beat | The viewer is split between voice and graphic. Hold longer. |
| **Outro / CTA / logo hold** | 4–6s held with micro-motion | Earned stillness; never frozen. |
| **Title card / chapter divider** | 2.5–4s | Reveal + breathe + transition. |

The `voice` field in the brand kit also nudges pacing — `bold` and `playful`
sit at the fast end of each range, `minimal` and `corporate` at the slow end.

### Motion on holds: the camera push

Every held beat keeps moving, and the house way is the camera: a slow linear
push of 2-5% across the hold (`LF.camera` keys with `ease: "linear"`), plus
the drifting ground blobs. Not a looping breathing scale or a pulsing glow:
those read as filler.

```js
const cam = LF.camera("#lens", "#world", [
  { t: 0.3, ...LF.frame(960, 540, 1.0) },
  { t: 3.0, ...LF.frame(960, 530, 1.04), ease: "linear" }, // the hold still moves
]);
```

---

## Typography

- **Built-in fonts:** write the `font-family` you want in CSS — the compiler
  embeds supported fonts automatically (Inter, Geist, JetBrains Mono, and the
  common Google Fonts faces).
- **Custom fonts:** if the brand specifies a font that isn't built-in, the user
  must place `.woff2` files in a `fonts/` directory in the project. Warn before
  authoring if missing.
- **OpenType features.** Enable `font-feature-settings: "ss01", "cv02", "tnum"`
  (or whatever the chosen font supports) for an extra production-value bump on
  long-form copy. Restrained but effective.
- **External media:** add `crossorigin="anonymous"`.

---

## Assets

When a scene needs a real image or clip (the brand logo, a product screenshot,
a screen recording), stage it with `--assets`: a JSON array of absolute file
paths, used together with **inline** `--html`. Each file is copied next to the
composition and referenced by its **file name**:

```bash
pandastudio motion.render-html --html="$(cat /tmp/scene.html)" \
  --durationMs=5000 --assets='["/Users/me/brand/logo.svg","/Users/me/shots/app@2x.png"]'
```

```html
<img src="logo.svg" alt="" class="hero-logo">
<img src="app@2x.png" alt="" class="app-shot">
```

`--assets` works with `--html` and `--htmlPath` (with a path they are staged
beside the file for the render and removed after; an existing different file of
the same name is never overwritten). A local file the HTML references that
doesn't exist comes back in `warnings`: read them, a broken image renders blank.
This is strictly better than base64-inlining images (smaller HTML, cleaner
caching, the renderer can pre-decode).

---

## Quality

Before claiming done, run the verifiable checks below — not vibes-based "looks
good in my head."

### The engine verifies mechanics; the human verifies taste

Two automatic gates (app >= 1.60) own the MECHANICAL failure modes, so
you never ship them and never spend tokens checking for them:

- **Pre-render lint** — contract violations bounce in milliseconds
  (unpaused timeline, repeat:-1, missing
  __timelines registration, ms-vs-s duration confusion, shadow/blur
  radii > 500px). Fix exactly what the error names.
- **Post-render static gate** — a clip frozen for >=90% of its duration
  with less than ~0.15s of real motion and no cut fails with STATIC_RENDER
  instead of returning (a short entrance followed by a long hold passes; a
  mask that shows and hides boxes with tl.set passes). The app then loads
  the page again and says WHY: the exact script error it threw, GSAP not
  loaded, no timeline registered, or the selectors that matched nothing.
  Fix exactly that. A composition whose timeline animates nothing (a hold
  card, a mask) is kept as a still with a warning: pass still: true for those.

What the gates CANNOT judge is design: depiction (is the feature shown
or merely headlined?), variety (are adjacent scenes distinct?), brand
fidelity, text clipped by the frame, timing and sound sync. Those are yours:
run the **mandatory verification checklist** in
[promo-and-mg-videos.md](promo-and-mg-videos.md) (screenshots at every reveal,
a render sheet of the whole film, text inside the frame, timing, sound sync,
loudness) before handing anything over.

The brand checklist (run mentally before `motion.render-html`):

- Every hex code in the HTML appears in `brand.colors` (primary /
  accent / ink / background) or was explicitly derived from one.
- Display + body fonts match `brand.typography`. No substitutions.
- Motion energy matches `brand.voice`. Bold → snappy + decisive;
  minimal → restrained + breathing; corporate → calm + smooth, etc.
- Logo on screen comes from `brand.logoPath` via `--assets`, not a
  guessed file.
- Tagline (if used in an outro) is the verbatim `brand.tagline`.

### Verification tools

`motion.screenshot` (one frame of a composition, before rendering) and
`motion.verify-frames` / `project.render-sheet` (frames of a render or the
assembled film) are part of every authoring pass, not only for user
requests. Read their `previewPath` images.

### 3. Run the timeline-duration diagnostic

If a scene ever flashes black mid-render, `data-duration` and `timeline.duration()`
diverged. Re-check the law-#1 anchor `tl.to({}, { duration: SLOT }, 0)`.

### 4. Walk the brand checklist

- Every hex code in the composition appears in the brand kit (or was explicitly
  derived from one).
- Display + body fonts match the brand's `typography`. No substitutions.
- The motion energy matches the brand's `voice`.
- If the logo is in scene, it's the file from `brand.logoPath` (not a guess).
- If the brand has a tagline, the outro uses it verbatim.

Mismatch on any of these = re-author. The brand is the contract.

---

## Anti-patterns

The shortest list of things that produce generic / "meh" output:

- **Defaulting to a dark canvas because "dark looks premium."** If the brand
  isn't dark, don't go dark. (This was the v1.31 failure.)
- **Adding chrome gradients / halos / vignettes because the previous graphic
  had them.** Depth comes from the grammar (blurred far layers, drifting brand
  blobs, grain against banding), not from decoration.
- **Fading flat text in on a flat background.** That's the floor; clear it.
- **Using "Inter Bold 96px" as the only type move on every scene.** Type is a
  character — vary scale, weight, emphasis, treatment.
- **One-second hold timing on a companion graphic over a talking host.** They
  haven't finished reading the first word.
- **`repeat: -1` anywhere.** Capture-engine kill.
- **`Math.random()` per frame for "natural-looking" variation.** The render
  seeds it, but a value drawn in every frame is still jitter. Draw the
  variation once when the scene is built, then animate it on the timeline.
- **Skipping the static-CSS layout step.** Animation-first hides layout bugs
  until render time.
- **Using PandaStudio's own green/cyan editor UI color in a creator's brand
  graphic.** That's *our* product color, not theirs.

---

## References (load on demand)

These live alongside this file. Load only the ones the current job needs.

- **[house-style.md](./house-style.md)** — neutral defaults when the brand kit
  is partial or absent. Voice-to-motion defaults table. Three named "tracks"
  (creator-bright, dark-premium, product-clean) presented as starting points,
  NOT mandates.
- **[examples.md](./examples.md)** — concrete recipes (faux-cursor click,
  parallax-zoom, grid-pixelate-wipe, three.js scene). Adapt patterns; don't
  copy-paste.
- **[easing.md](./easing.md)** — easing dictionary by purpose (entrances,
  decisive moves, settles, micro-motion).
- Hyperframes upstream — link table at the top of this file.

---

## TL;DR

Read the brand. Pick the look from the brand, move it with the house grammar
(promo-and-mg-videos.md, lf-kit.js). Build the hero frame in static CSS, then
animate INTO it. Anchor every timeline at the slot duration. Screenshot every
reveal, review the render sheet, re-author until it passes the checklist.

If the brand kit is empty, **ask** — don't invent.
