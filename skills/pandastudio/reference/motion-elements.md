# Native motion elements

Editable, word-timed graphics the render engine draws itself: keyword
headlines, chips, stamps, counters, step lists, slams, words behind the
speaker, lower thirds, highlights, end cards, progress bars and icon pops.
The preview and the export run the same code, so what you see is what
exports, and nothing is rendered to a video file: change the text, the
colour or the timing and it updates instantly. They are the default for
keyword graphics on talking heads and Shorts. Reach for an HTML composition
only for bespoke work (see "When to use HTML instead").

Needs the app release after 2.0.2 and CLI / MCP 1.186.0+. Stored at
`editor.motionElements`.

## One call: `project.style-edit`

For a talking-head video or a Short, start here. One call styles the edit in
a house style:

```bash
pandastudio project.style-edit --id=<id> --dryRun=true          # read the plan first
pandastudio project.style-edit --id=<id> --applyFixes=true      # then run it
```

In the editor the same pass is **Graphics → Style this edit** (style picker, footage-fix and
music toggles). Moments with no English words come back in that card as "needs a keyword"
fields: when a user asks how to do it themselves, point them there.

It runs `project.inspect-footage` (with `applyFixes=true` it applies the
flat-footage grade / chroma key it suggests; when it keys out a green or
blue backdrop and the project has no background it also sets one, `--backdrop`
or the style's studio gradient, so the speaker never lands on flat black), `project.speech-map` (density
by `format`), places elements and zooms on the stressed moments, then
`project.compose-soundtrack` in the matching score style. Run it AFTER the
cuts (fillers, silences, retakes), because it anchors to words that must
already be in the edit.

| style | for | family | score |
|---|---|---|---|
| `bold-short` (default for 9:16) | Shorts / Reels / TikTok | bold | `short` |
| `editorial-long` (default for 16:9) | YouTube long-form talking heads | editorial | `talking-head` |
| `clean-tutorial` | tutorials, walkthroughs, courses | clean | `calm` |
| `paper-cut` | the Vox paper-cut look (Shorts or long-form) | paper | `calm` |

`paper-cut` also sets the LOOK (skip with `--look=false`): the bundled
newsprint backdrop `/wallpapers/paper-cream.jpg` (or `--backdrop`), the
speaker cut out with a white keyline for the whole edit (a `remove`
background effect with `outline`), and in a vertical frame the cut-out
bottom-aligned in the lower half so the strips own the top band. No zooms
(a punch-in would blow up the paper and keyline). Headlines go in the `top`
band, chips just under it (`{x:50,y:34}`). Its score gets paper foley
instead of synth whooshes: a page flick on every strip as it lands, a
marker squeak on each highlighter, a page turn on the end card.

Rules (first match wins, per moment):

| moment | bold-short | editorial-long | clean-tutorial |
|---|---|---|---|
| the first moment | keyword (hook) | keyword (hook) | keyword (hook) |
| a topic turn (pause + strength 2-3, 45 s apart, long format) | none | lowerThird | lowerThird |
| a number / range / currency | count | count | count |
| strength 3, an English statement inside non-English speech | slam | slam | keyword |
| other strength 3 | stamp, keyword (alternating) | keyword | keyword |
| code-switch key term (an English word in Tamil/Hindi...) | chip | chip | chip |
| other strength 2 | keyword | zoom only | zoom only |
| last 4 s | endCard (hook + hero line) | endCard | endCard |

Zooms on every strength 2-3 moment: 1.5x and 1.25x alternating, 1.8x (depth
3, the closest to 2x) on the single hero moment, placed silent (the score
carries the sound). Graphics never overlap each other or anything you placed.

Text: the engine draws every script, symbols (≤ → ✓ ★) and colour emoji, but
style-edit's automatic headlines are the English words the speaker used,
condensed to a headline (trimmed of "the / is / to..."): headline layouts are
tuned for Latin words. A moment with no Latin words gets a zoom only. For
non-Latin speech, pass keywords per word (any script works when you add
elements yourself):

```bash
pandastudio project.style-edit --id=<id> --texts='{"clip-1:w12":"One big thing","clip-1:w40":"Trust takes years"}' \
  --endCard='["Depth beats reach","Follow for part 2"]'
```

`--accent` / `--highlight` colour every element (default: the brand kit).
Word ids come from the dryRun plan (`plan.skipped` lists moments that got no
graphic, with the reason) or from `project.speech-map` (`moments[].wordId`).

Re-running replaces only what the previous style-edit placed (elements and
zooms carry `origin: "style-edit"`). An element you edit (in the editor or with
`project.update-motion-element`) becomes yours and a re-run leaves it alone.

After it runs: `project.render-sheet --fromMs --toMs --count=8` across the
video and look, then `project.render-sheet --sampling=overlays` over each
stretch with elements to see their entrances and exits. Adjust single elements with `project.update-motion-element`.

## The verbs

```bash
pandastudio project.add-motion-element --id=<id> --type=keyword --content="Ship it today" --wordId=clip-1:w42
pandastudio project.add-motion-element --id=<id> --type=count --content='{"value":"20-30","label":"minutes"}' --atMs=12400
pandastudio project.add-motion-elements --id=<id> --elements=@elements.json    # all or nothing
pandastudio project.update-motion-element --id=<id> --elementId=el-3 --style='{"accent":"#ff5a36"}'
pandastudio project.remove-motion-element --id=<id> --elementId=el-3
pandastudio project.list-motion-elements --id=<id> --catalog=true
```

Timing: `wordId` (a transcript word id; the element starts as the word is said
and follows it through later cuts) or `atMs` (edited ms), plus `offsetMs`
(may be negative). Length: `durationMs`, else `endWordId` (runs to the end of
that word), else the type's default. A word cut from the edit removes its
element, like zooms. `anchor: "free"` pins an element to the timeline instead.

Update: pass only what changes. `style` merges (a field set to `null` goes
back to the brand default); `zone` / `layer` / `sound` / `zIndex` `null` reset.
`atMs` / `wordId` move it and keep its length. `project.remove-region
--regionType=motion-element` and `project.duplicate-region
--regionType=motion-element` work too.

Saved graphics ("My graphics"): a graphic the user reuses across videos (a
show ticker, a branded lower third, a subscribe card) is saved once with
`graphics.save --id=$ID --regionType=motion-element --regionId=el-3
--name="Show ticker"` and added to any project with `project.add-graphic
--id=$ID --graphic="Show ticker" [--atMs=12000]`. It keeps every setting and
its text; change the text after with `project.update-motion-element`. One
that ran the whole video when saved covers the whole video when added. When
the user mentions "my ticker" / "our usual lower third", check
`graphics.list` before building one from scratch. `graphics.rename` and
`graphics.remove` tidy the library.

Errors name the field and what it accepts, e.g. `element 1: endCard content is
{ lines: [string, string] }: lines must be exactly two strings`.

## The 29 types

| type | content | default length | sound (auto) | use it for |
|---|---|---|---|---|
| `keyword` | `{ text }` (or a bare string) | 2.2 s | whoosh | the headline of a beat: 1-4 words rise from a mask in turn, the last in the emphasis colour |
| `chip` | `{ text, glowEdge?, glowColors?, look?: glass, icon?, button?, arrow?, cursor?, pressAt? }` | 1.8 s | pop | a small label: a term, a tool name, a tag. `button: true` (PandaStudio 2.1.101 and later) = a large call-to-action button that fills its box (a taller box than a label chip; widen it with `zone.w`): a lit gradient, a coloured shadow, an arrow after the label (`arrow: false` drops it); `cursor: true` = a big pointer glides in and presses it at `pressAt` (ms from the start, default 1320): the button sinks, springs back, rings out a ripple and catches a light sweep, and the element's sound plays on the press. Use it for "try it free", "download", "sign up" in a product promo, with `glowEdge` for the lit edge. `look: "glass"` = a small dark glass chip (translucent smoky plate over the blurred picture, a hairline rim, corners a quarter of its height, white text); `icon` = a line icon (a Lucide name such as `heart`, `target`, `zap`, `brain`, a common word, or an emoji) in a thin ring at its left, any look; `glowEdge` = a neon capsule (2.1.101 and later): a black plate, the label in white as written, a crisp rim in a slowly turning pink-violet-blue gradient (`glowColors`: 2 to 4 hex colours) with a wide soft halo, traced in from the left end. With `button: true` it is the lone big button of a product promo: put it alone on a dark or black screen, `zone.w` about 40-50; it has no arrow unless `arrow: true` |
| `stamp` | `{ text }` | 1.8 s | hit | a verdict: "FREE", "NO", "DONE"; slams in rotated, shakes |
| `count` | `{ value, to?, prefix?, suffix?, label?, decimals?, look?, headline? }`; `value: "20-30"` is a range; `look`: `roll` (default) \| `odometer` (every digit a wheel on its own plate, rolling to its place, the rightmost spinning most); `headline` (up to 80 characters) = a line in a geometric face beside the number (below it in a tall box): "Counter + headline" | 2.5 s | tick roll | a number that matters: rolls up to it, label under it |
| `steps` | `{ items[] (1-8), cues?, images? }` or `cueWordIds` | 5 s | pop per item | a list said out loud: each item on its word, latest highlighted. Without cues every item, the last one too, gets the same time on screen before the exit; end the element at least 1.5 s after the last cue word (a later cue is pulled in so the item still holds). With `images` (one absolute path or null per item) it becomes a card carousel: each image lands as a tilted card on its cue, earlier cards slide aside and dim, the item's label under the card (paper family: polaroids with tape). `rail: true` (with images) puts every card on a tilted conveyor rail instead, the whole rail moving one slot up per step, the active card in the middle. Give it a roomy zone (`center` or `{x,y,w}`) |
| `slam` | `{ text }` | 1.5 s | hit (hero) | THE line: huge type lands with a camera kick. Once or twice per video |
| `behind` | `{ text, look?: glow \| chrome, kicker?, cues? }` | 3 s | none | a big word behind the speaker (layer behind). Default: an outline/solid word, the letters rising. `glow`: the word as written (lowercase stays lowercase, Inter 800 unless `style.font`) filled in `style.accent` with a soft bloom, whipped in from the left with a motion streak, flaring as it lands, streaking out to the right. `chrome`: condensed caps (Anton unless `style.font`) in polished silver (a bright top, a dark horizon band, a light floor reflection), rising from a mask, a glint crossing it. `kicker` (up to 40 characters) = a few small context words set just over the big word, each fading up on its own cue (white unless `style.secondary.color`; `style.secondary.scale` sizes them). `cues` (or `cueWordIds`) = one per kicker word, then the big word landing; fewer are the LAST ones (a single cue = the landing, the earlier kicker words paced before it); without cues the kicker words come 240 ms apart and the word lands after them. Pin it `front` with a `lower` zone for the key word over the body. A name card: `kicker` "name is Sam" over "Rivera" |
| `lowerThird` | `{ title, subtitle?, look?, typeSpeed? }`; `look`: `plate` (default) \| `plain` \| `typewriter`; `typeSpeed` = the typewriter's pace in characters per second (5-80, default about 22) | 4 s | whoosh (soft) | name + title, a chapter, a source. `plate` = card + accent bar wiping in; `plain` = the text alone; `typewriter` = typed letter by letter in JetBrains Mono (unless `style.font`) with a blinking cursor; without `typeSpeed` typing fits in the first 55% of the element, with it the pace is kept up to the exit (a slow pace on a short element finishes just before it fades). The subtitle can be a sentence or two (up to 320 characters, wraps to 3 lines). With `style.size` set the title keeps that size on every card and wraps onto a second line when long (shrinking only past two lines), so a set of cards matches; without it the title shrinks to fit one line |
| `highlight` | `{ text }` | 2.5 s | none | the phrase with a marker drawn under it as it is said |
| `endCard` | `{ lines: [a, b], logo? }` | 5 s | bell | the two-line takeaway at the end, with a timer bar. `logo` (image path or `"@speaker"`) = a logo tile at the card's left that pops in first: a logo reveal end card (drop it on the person with a follow to sit it beside them) |
| `progress` | `{ label?, fromMs?, toMs? }` (edited ms; default its own span) | 10 s | none | a chapter / countdown bar |
| `iconPop` | `{ emoji }` or `{ icon }` | 1.5 s | pop | an icon burst: check, cross, plus, arrow-up, arrow-down, clock, star, heart, fire, bolt, bulb, warning, dollar, percent, question, exclamation (emoji map onto these). `look: "prop"` draws it as a hero object instead: large (a custom zone's `w` sets its width, default 60% of a vertical frame), no disc or rays, complete on its first frame with a soft floor shadow and a slow push-in, no exit (end it on a hard cut); any colour emoji makes a drawn prop (✉️ 🧊 🔒 🚪 🗑️ 🖨️), bundled icons draw in the accent. `look: "tile"` (PandaStudio 2.1.101 and later) draws a dark glass tile lit by the accent (neon rim, glow round it), the icon in white, rising out of a blur: a symbol on a dark beat |
| `frame` | `{ look: viewfinder \| selection \| corners \| pointer \| letterbox, label?, aspect?, color?, vignette? }` | 4 s | none | a frame around the speaker: `viewfinder` = camera-viewfinder overlay on the whole frame (corner brackets, blinking REC or `label`, running timecode, exposure readouts, battery); `selection` = a design-tool selection box around the speaker (handles, `label` name tag, W × H size pill; accent defaults to design-tool blue); `corners` = accent corner brackets around the speaker; `pointer` = a small box on content (a phrase on a screen capture: thin accent outline, faint tint, corner handles, drawn on left to right), placed with a `{ x, y, w, h }` zone (`h` sets the box height); `letterbox` (PandaStudio 2.1.101 and later) = bars cutting the whole frame to a picture of `aspect` (width / height, 0.5-2.4, default 1: a square) in `color` (default #111111), `vignette` 0-1 inside the window; give it the whole edit |
| `sticker` | `{ image: transparent PNG path or "@speaker", label?, twin?, look?: cutout \| torn, drift? }` | 2.5 s | pop | `image: "@speaker"` = the speaker cut out of her own live shot (head and shoulders, needs the person matte); `twin: true` = a mirrored pair in the two lower corners (twin stickers). A cut-out image as a die-cut sticker: a white border that follows the image's own outline, a soft shadow, a tilted pop and a gentle float; `label` adds a strip of black label tape under it. Make the image with `media.generate-image --transparent=true` (Replicate or Higgsfield connector), or use the user's own PNG; without a connector ask the user for images |
| `ticker` | `{ text, label?, speed?, full? }`: one story per line (up to 2000 characters), `label` = the box on the left ("BREAKING", "LIVE"), `speed` px/s at 1080p (40-600, default 160) | 12 s | none | a news ticker: a band at the bottom (or `zone: "top"`) with the stories scrolling across in a loop. Band height follows `style.size`; `zone: { x, y, w }` sets its length and position |
| `credits` | `{ title?, entries }`: `entries` = `[{ role?, name }]` or strings `"Role: Name"` (up to 200) | 15 s | none | rolling credits: the title, then each role (small, the secondary line) above its name, rolling up through the frame over the element's length (lengthen it for a slower roll) |
| `crawl` | `{ title?, text, tilt?, turn? }`: paragraphs up to 6000 characters, `tilt` 0-80 degrees (lean back, default 60; 0 = a flat roll), `turn` -60..60 degrees (twist left / right) | 20 s | none | an opening crawl: the text scrolls up and away on a plane in true perspective, shrinking toward the horizon and fading in the distance. Colour = `style.text`, else the highlight colour. Over footage with captions, `project.hide-captions` over its span (same for credits) |
| `cardStack` | `{ title?, subtitle?, items: ({ text, tag? } \| "Tag: headline")[] (1-8), cues? }` or `cueWordIds` | 8 s | pop per card | a news recap: a heading pill (`title`, brand accent), a date / counter pill (`subtitle`), then one card per item (a small tag chip in the brand primary on ink, a bold headline up to 3 lines) landing on its word; earlier cards stay. Default box = the middle third (a full-height column on 16:9, the middle row on 9:16, where the cards go two across): the panel of a `podcast-three-column` section. One headline size for every card, shrunk until the stack fits. `style.surface` = the card colour, `style.highlight` = the heading pill |
| `chapter` | `{ title?, date?, index?, total?, noun?, label?, align?, look? }` (a title or a counter); `look: "stepper"` = numbered dots joined by a line (`index` of `total`, the line drawing up to the current dot), a big accent numeral for the current step and the title beside it, good at a person's waist (a follow) | 6 s | whoosh (soft) | a chapter tracker: a counter pill (`"<noun> <index> of <total>"`, noun default `Chapter`, e.g. `Decision 1 of 3`; or `label` with `{n}` / `{total}` for other languages: `"Kapitel {n} von {total}"`) in the brand accent, beside a pill with the date (dimmed) and title in the brand primary (`style.surface`). Slides in from the left; home = a top-left badge (else bottom-left, clear of the face); `align: "center"` centres the row in its box |

### Creator effects (PandaStudio 2.1.47 and later, CLI / MCP 1.264.0+)

Short-form effects built around the speaker. Every picture slot (`images`,
`image`, a list row's `image`) takes an image path or `"@speaker"`: the
speaker's own shot, live, as the viewer sees it framed (inside any baked-in
letterbox bars). Picture types with no `images` show `"@speaker"` in every
slot; fewer images than slots repeat in turn.

| type | content | default length | layer | use it for |
|---|---|---|---|---|
| `reelWall` | `{ images?, count? (4-24, default 12) }` | 3 s | behind | reel wall: the wall behind her turns into a grid of tiles of her own shot, popping in from the centre out; she stands in front |
| `cardFan` | `{ images?, count? (3-9, default 5), pivot?, cues? }` | 3 s | behind | card reveal: photo cards rise from behind her shoulders and fan out in an arc over her head (with `cues`, each card rises on its own cue). `pivot`: `left` \| `right` \| `bottom` = the cards on a wheel pivoted off that edge of the box (the person's box when following), turning one slot per cue, the front card lit |
| `orbit` | `{ images?, count? (2-12, default 3 or one per label), labels?, motion?, cues?, focus? }` | 4 s | around | cards circling her on a tilted ring, behind her on the far side, in front on the near side. `labels` = text pills orbiting instead of pictures ("orbit pills": her topics, tools); `motion: "step"` turns the ring one card to the front per cue (`cues` or `cueWordIds`, one per card; the front one lit); `focus`: `open` (opens on one big picture that shrinks onto the ring) \| `close` (gathers into one) \| `both` |
| `polaroids` | `{ images?, count? (2-8, default 5), captions?, arrange?, exit?, order? }` | 3.5 s | around | polaroid pile: snapshots drop in one by one, scattered around her, every other one tucked behind; `captions` = handwritten words on the bottom border. `arrange: "stack"` drops them one by one onto a neat stack beside her; `exit`: `unstack` (they leave one at a time, the top first) \| `pileLeaves` (the whole pile slides away); `order: "reverse"` starts complete and empties one at a time |
| `mediaRig` | `{ look: ring \| orbitBurst \| columns \| trail \| flicker \| toss \| grid \| tiles \| corridor \| curvedWall \| dive \| tunnel, images?, count?, cues?, focus?: open \| close \| both, speed? (0.25-4), mode?, tube?, rampTo? }` | 4 s | around (per look) | one 3D picture engine (cards projected with perspective, sorted by depth): `ring` cards on a tilted ring round her, spinning or stepping on `cues` (`mode: step`); `orbitBurst` an orbit that spirals in, bursts and settles into a collage round her; `columns` three columns of cards scrolling up and down behind her; `trail` cards popping along a figure-eight path in front, then falling (`mode: fall`) or shrinking away (`hold`); `flicker` one picture at a time cut fast behind her, `rampTo` speeding the cuts up (or slowing them below 1); `toss` cards thrown in arcs from the sides, hanging round her, then dropping (`drop`) or piling up (`pile`); `grid` a grid that bursts out and swings in 3D; `tiles` rows of tiles sliding in opposite directions behind her; `corridor` cards lining both walls of a corridor the camera pulls back through; `curvedWall` a wall of cards curving round her; `dive` the camera diving through a field of cards (`stream`) or panning across it (`drift`); `tunnel` cards lining a tunnel the camera flies through, `tube: round \| square \| hex`. Count ranges per look: ring 3-12, orbitBurst 4-14, columns 6-18, trail 4-16, flicker 3-24, toss 3-12, grid 6-24, tiles 4-24, corridor, curvedWall, dive and tunnel 6-24. `focus: open` starts on one picture filling the box and pulls out into the look, `close` ends on one, `both` does both. Layer: columns, flicker, tiles, corridor draw behind her; trail in front; the rest split near / far round her. With `follow.frame` (body heights) it fits that box, centred on her: about ring 1.6x1.1, orbitBurst 1.8x1.4, columns 2.2x1.6, trail 1.8x1.2, flicker 1.0x1.2, toss 1.8x1.6, grid 2.2x1.5, tiles 2.4x1.8, corridor 2.6x1.4, curvedWall 2.6x1.6, dive 2.2x1.8, tunnel 2.2x2.2 |
| `wordWall` | `{ text, rows? (3-14), background?, items?, logo?, sway?, look?: wall \| marquee }` | 3.5 s | behind | word wall: one word or phrase repeated in rows ("• word wall •") scrolling in alternate directions on a dark wall behind her. A persistent background, not a transition. `items` = a tag wall (tags on pills sliding past in rows, up to 24); `logo` = one picture tile held in the middle; `sway: true` = a slow camera sway. Following a person it fills the person's box (rounded) instead of the frame |
| `neon` | `{ text, flicker? (default true) }` | 3 s | front | neon sign: thin glowing tube letters (colour `style.accent`, default hot pink) that stutter on and hum |
| `bloom` | `{ text }` | 2.5 s | front | colour bloom: italic serif letters blooming in one after another, each in a soft rainbow colour, out of a glow (`style.accent` + `highlight` replace the rainbow) |
| `scrapbook` | `{ text }` | 2.5 s | front | scrapbook text: ransom-note letters, each on its own scrap of paper (colour, typeface, tilt, ragged edges), popping on in turn |
| `keycaps` | `{ text (up to 24 letters) }` | 3.5 s | front | keys falling: a keycap per letter rains down, tumbles, bounces and settles into a row along the bottom that spells the word |
| `keystroke` | `{ text: "Cmd+K, Enter" }` or `{ strokes: [{ atMs, keys } \| { atMs, text, times? }] }`, `platform?` (mac \| windows \| linux), `hidden?` | 2 s | front | the keys pressed, as keycaps on a plate (⌘ K, Ctrl Shift P, a running line of typed text), each stroke on its own time; look / position / size come from `project.set-keystrokes`. Made by itself from recordings with "Show keystrokes" (2.1.94+) |
| `productCard` | `{ title, subtitle?, price?, image? (default "@speaker"), button? ("Add to cart"), done? ("Added") }` | 4 s | front | add to cart: a shop card slides up below the face; its button is tapped at 45% (press, ripple) and flips to "Added ✓". Only for a product or offer the speaker names |
| `scrollList` | `{ title?, items: (string \| { title, subtitle?, image? })[] (up to 30), look?: playlist \| feed, activeImage?, cues? }` | 4 s | front | scroll overlay: a phone app list on a frosted dark panel down the side away from her face, scrolling steadily up (square artwork for a playlist, round avatars for a feed). `activeImage: true` = a big picture of the active row over the list, the rows advancing one per cue (`cues` or `cueWordIds`, one per row) |
| `splitScreen` | `{ panels?: 2 \| 3, images?, zooms? (1-4 each, default 1, 1.35, 1.75) }` | 3 s | front | three scenes: the frame splits into stacked panels (side by side on 16:9), each her shot at its own zoom (wide, medium, close) or a given picture; panels slide in from alternating sides |
| `field` | `{ pattern: grid \| dots \| wave \| floor \| ribs \| sunburst \| rings \| checker \| stripes \| spot, beam? (ribs, 0-1), color?, glow?, ink?, inkOpacity?, colors?, centerX?, centerY?, rays?, angle?, spin?, spread?, grain?, spacing?, size?, driftX?, driftY?, major?, rulers?, waveY?, waveAmp?, wavePeriodS?, vignette?, image? }` | 6 s | front | moving background drawn by the engine (preview = export): `grid` a drafting sheet drifting by (driftX, driftY) px/s (-15 = up; every `major`th line heavier, `rulers` adds ruler ticks and construction circles), `dots` a drifting dot grid, `wave` a still dot lattice whose dots exist only below a travelling wave line (faint just under it, full again deeper), `floor` a perspective dot floor running toward you (`image` underneath: a lit ground), `ribs` fluted (ribbed) glass: vertical ribs 60 px apart (`spacing`), each lit at its left edge and falling into shadow, darker toward the bottom, with a translucent pane of diagonal light (`beam`, 0-1, default 0.5; 0 = none) behind a thin bright edge (`color` the ground, `ink` the light, `inkOpacity` the rib light, default 0.12: a dark glass room for cut-away beats). Poster grounds (PandaStudio 2.1.101 and later): `sunburst` rays from a centre (`rays` 4-96, `spin` deg/s), `rings` concentric rings (`spacing` = ring width, `driftY` moves them outward), `checker` a checkerboard (`spacing` = square, `angle` tilts it), `stripes` diagonal bands (`angle`); each cycles through `colors` (2-6 hex), centred on `centerX`/`centerY` (0-1 of the box). `spot` is a seamless backdrop: `color` lit by a soft round `glow` at the centre (`spread` its radius). `grain` (0-1) adds a still print texture to any pattern. Put a poster ground `layer: "behind"` with the speaker cut out (background remove) to stand them on a poster. Box = its `{ x, y, w, h }` zone, else the whole frame; phase follows the edit's clock so it never jumps at a cut; no fade (it cuts with its scene). `layer: "background"` puts it under the speaker over the canvas (a ground she stands on wherever she is placed). Draws under everything on its pass; put `zIndex: -3500` to sit under pictures too |
| `link` | `{ nodes: [{ label?, icon?, image?, x?, y?, atMs? }] (1-8), lines?: [{ from, to, atMs?, style?: solid \| dotted \| dashed, curve? }], sends?: [{ line, atMs, back? }], flow?, layout?: row \| column \| chain \| hub \| free, drawMs?, look?: tiles \| notes }` (node `kicker?` with look notes) | 4 s | front | things and the lines between them: tiles (picture, icon or initials) with names, each line drawing from its first node to its second in 0.4 s with an accent dot on the tip, sends running a dot along a line and lighting the node it reaches, `flow` keeping dots travelling. `chain` = a process (each line draws as the next step lands), `hub` = many sources in a row feeding node 0 below. x / y are fractions of its box |
| `cursor` | `{ look?: arrow \| hand \| dot, moves: [{ x, y, atMs, action?: move \| click \| drag \| hover }], from?, carry?: { w, h, image?, label? }, on? }` | 3 s | front | a pointer acting on what is on screen: glides to each point on its time (ms from the start), presses with an accent ripple on `click`, carries `carry` (a selection-framed box) from the previous point on `drag`, settles on `hover`. `dot` = a translucent tap dot. With `on` (a picture overlay id or a sticker element id) the points are fractions of that picture and follow it; else of the frame |
| `mark` | `{ look: highlight \| outline \| box \| underline \| strike \| circle, box: { x, y, w, h }, on?, drawMs? }` | 2 s | front | a mark on part of a picture: a marker sweep, a rounded outline, a selection box with handles growing left to right, an underline, a strike, a hand-drawn circle. With `on` the box is in fractions of that picture (as in the file, top-left origin) and follows its crop, position, enter animation, tilt and fade; it hides while the picture is off screen |
| `hud` | `{ look: wave \| globe \| radar \| dial \| network, value? (dial 0-100, default 70), icon? (network, default user), count? (network 3-14, default 10) }` | 4 s | behind | thin-line HUD drawings behind the head that draw on in about 0.7 s and keep moving: `wave` three sine strands flowing across (one bright with a glow), `globe` a dotted sphere turning on a tilted axis, `radar` a ticked ring with a sweep wedge going round and blips flashing as it passes, `dial` a gauge arc over the head with ticks whose lit band (an arrow tip at its end) swings to `value`, `network` an icon in a lit accent ring with more popping in on two dotted orbits and a dot circling. Lines `style.text` (default white), lit parts `style.accent`. Zone `upper` around the head by default |
| `ribbon` | `{ form?: spiral \| sweep \| halo \| arc \| beam \| none, veil? (0-0.9), spheres? }` | 4 s | behind | glass ribbon: a luminous 3D glass band (translucent colour `style.accent`, bright rims `style.highlight`) drawn on with a glowing leading edge, then turning slowly (glass colour: any `style.accent`; with no `style.highlight` the rims are the accent lifted toward white, so one colour drives the whole ribbon): `spiral` coils around her (a hook), `sweep` is one diagonal beam, `halo` a tilted ring round the head, `arc` a thin arch overhead, `beam` a hairline arc of light (put it `front` over a full-frame field for an empty stage), `none` no band (the room grade and spheres alone, for speaker scenes between ribbon moments). `veil` darkens the room behind her toward a deep tint with a warm glow behind the head (her cut-out stays bright: it needs the person matte); `spheres` floats lit glass spheres around her. It draws under the other elements on its layer, so cards and words behind her sit on top of it. Spiral and sweep fade out below the chest, clear of hands and mics |
| `prop` | `{ name \| svg \| src, size?: s \| m \| l, tone?: light \| dark \| field, flat?, push?, beats?: [{ at, do, part, ... }] }` | 3 s | front | a drawn hero object whose named parts act the sentence out (the Prop Room pack's props): one of 22 bundled props (`envelope`, `printer`, `tank`, `cloche`, `cassette`, `train`, `gate`, `clock`, `iceberg`, `door`, `bulb`, `battery`, `folder`, `funnel`, `magnet`, `trophy`, `rocket`, `laptop`, `phone`, `padlock`, `shredder`, `gauge`; parts and the beats that suit each in electron/assets/props/README.md) or your own SVG drawn to electron/assets/props/STANDARD.md (`src`: an .svg path, read into the project; it is checked: viewBox from 0 0, parts as `<g id>` with no transform). On screen whole on its first frame (arrives from 0.85, then a slow push-in on 2 of 3), a soft warm shadow (`tone` dark: black, field: faint), centred in its box at 0.68 of the box width. Beats at ms from the start, about 12 frames each, no overshoot: `show` (how pop \| slide \| grow \| land \| fade), `hide` (fade \| pop \| away), `move` (dx, dy, rotate, scale, sx, sy about the part's data-pivot; ease out \| inOut \| slow), `fill` (to 0-1: a level rises or drains), `draw` (strokes draw on; ease sweep for a wedge), `spin` (until a `stop: true` spin), `swap` (to another part), `recolor` (color), `pulse` (a ring), `badge` (kind check \| cross \| text, text, big, on a part's corner). In a style pack the beats land on words |
| `kineticText` | `{ text (up to 16 words; rich text), look?: roll \| clones \| land \| select \| board (default land), cues? (one per word) }` | 3.5 s | front | kinetic type, each word on its cue (`cueWordIds`, one per word): `roll` = the lines (or `\n` blocks) roll round their long axis onto a faint grid, sliced so the curve squashes them; `clones` = one word at a time steps on and outlined copies step out to both sides, fading; `land` = words land one under another from 5x, the view framing each word then pulling back to the phrase; `select` = typed in under a caret, then a pointer clicks the end and drags a selection back across the words (`style.highlight` = the selection); `board` = a board headline (up to 32 words, `\n` starts a line) written word by word as it is said, left aligned in bold type at one size, `*accent*` words in the em face, `{mark:words}` = a rounded highlighter bar (`style.highlight`) swiped behind them, `{circle:word}` = a hand-drawn ink ring; when the lines outgrow the box the block glides up a line at a time, and it glides away at the end (the Cream Board pack) |
| `title` | `{ text (up to 24 words; rich text; `\n` breaks lines), animation?: a text animation id (default `swing-pop`), hold?: a loop or emphasis id of the same unit layered while it holds, accent? (hex: what colour bands, tints and glows run toward; default `style.accent`), align?: left \| center \| right, uppercase?, weight? (100-900), sequence?: "lines", cues? }` | 3 s | front | **Animated title** (PandaStudio 2.1.101 and later): one block of type set in motion by any of 79 text animations, letter by letter, word by word or line by line. The library, by family: **kinetic** (words / letters that move: `swing-pop`, `word-swing`, `letter-vortex`, `center-burst`, `pendulum`, `spin-pop`, `domino`, `flip-pop`, `card-turn`, `slam-zoom`, `orbit`, `fan-deal`, `whip`, `rubber-letters`, `pop-letters`, `drop-swing`, `coin-spin`, `converge`, `roll-in`, `door-swing`, `title-push`, `perspective-lines`), **sweep** (typing under a band of colour: `glide-type`, `soft-wave`, `light-sweep`, `ember-type`, `molten-edge`, `focus-type`, `tumble-type`, `flap-down`, `drop-swell`, `rain-type`, `sunset-shrink`, `boomerang`), **depth** (`rack-focus`, `stand-up`, `strata`, `spotlight`, `ripple`), **type on a shape** (a shape grows with the type: `pill-type`, `card-type`, `word-bars`, `word-stack`, `marker-type`, `card-erase`), **emphasis** (one pass while it holds: `colour-sweep`, `glow-pass`, `wave-pass`, `pop-through`, `shine`, `marker`, `outline-pass`), **blink** (`word-blink`, `power-up`, `flicker-type`, `flicker-type-glow`, `word-flicker`, `colour-flash`), **loop** (the whole time: `neon-flow`, `rainbow`, `gradient-flow`, `jitter`, `float`, `flicker`, `breathing-wave`, `shimmer`), **characters** (`decode`, `binary-decode`, `alphabet-roll`, `glitch`), **classic** (calm: `fade-words`, `fade-letters`, `rise-words`, `rise-lines`, `slide-up`, `blur-words`, `typewriter`, `scale-words`, `letter-spacing`). Entrances stagger faster on long text so they always finish in the first 45 % of the span; most also have their own exit, the rest fade out. `sequence: "lines"` makes each line of the text its own beat, revealed one after another (the span split evenly, or `cues` ms per line), every line at the longest one's size: with `light-sweep` each line is revealed by a band of light in turn. In a title `*word*` is the italic serif face and `{accent:word}` the accent colour. `hold` must move the same unit (word holds: `pop-through`, `strata`; letter holds: the other emphasis and loop ids); it adds a loop or emphasis on top: `{ animation: "swing-pop", hold: "pop-through" }` (word with word), `{ animation: "decode", hold: "shimmer" }` (letter with letter). |
| `wordDrum` | `{ items (2-12), look?: wheel \| drum \| cloud (default drum), cues? (one per item), highlight? }` | 4 s | front (cloud: around) | words turning one per beat (`cueWordIds`, one per item): `wheel` = words on the rim of a huge wheel, the middle word lit beside a pointer; `drum` = a vertical drum, the middle line big and sharp, the others small, dim and squashed by the curve; `cloud` = words scattered round her popping in on their beats and drifting, the far ones behind her. `content.highlight` = the lit word's colour |

### Data, comparison and device graphics

Every list here lands item by item on the words that say it: give
`cueWordIds` (one transcript word id per item, spoken order; up to one per
item, the rest are paced) or `content.cues` (ms offsets from the start).
`panel` (chart, table, compare, diagram) sets the surface: `none` (straight
on the frame), `solid` (a graphite card in `style.surface`) or `glass`
(frosted over the picture). Text and numbers come from the speech or the
user's own pictures; never invent a figure, a result row or a screenshot.

| type | content | default length | use it for |
|---|---|---|---|
| `chart` | `{ kind?: line \| bars \| tiers \| meter \| pie \| pictogram, title?, points: ({ label?, value, display?, image? } \| number)[] (2-12; pie 1+; pictogram exactly 1), prefix?, suffix?, max?, limit?, highlight?, xLabel?, yLabel?, panel? }` | 4.5 s | numbers that move: `line` draws a smooth curve point by point (soft area, dots popping, the lit point glowing); `bars` grow from the axis, the lit one in the accent, values counting up; `tiers` are benchmark bars of falling width (white, grey, accent) with a small label over each and `display` typed in ("Above 1.5%"); `meter` is value bars on a card filling to value / max as the number counts, red at `limit`; `bars` with an `image` on every point is a height comparison: each picture (a cut-out building, a mast) is revealed from the ground up to its value's height on a plot as tall as the box, its value over a dashed rule; `pie` is wedges sweeping in on a paper card, the rest hatched, `max` the whole (default the sum), `xLabel` the caption ("1/4 RENTED"); `pictogram` is `points[0].value` (1-200, whole) figures popping onto a grid, `points[0].image` the figure (default a drawn person), `title` a date pill above, `xLabel` the key ("EACH FIGURE = 38 MEN"). `bare: true` (line only, PandaStudio 2.1.101 and later) draws the line alone: straight segments edge to edge of its box with a neon glow, no grid, axis, labels or dots (a crash line bleeding off the frame: give it a zone wider than the frame) |
| `table` | `{ look?: grid \| prices \| ranks, title?, columns?, rows: ({ cells, mine? } \| string[] \| "a \| b")[] (1-8), total?, climb?, panel? }` | 5 s | `grid`: a card with its title on an accent bar, rules, heavy row headers and each row's cells typed in on its word; `prices`: one strip per row, the price right, `"~$49~ $19"` strikes the old price with a red marker, `total` lands last in an accent tile; `ranks`: numbered rows, the `mine` row lit and, with `climb`, rising to the top on the last cue while the others step down. `~struck~` works in any cell |
| `compare` | `{ look?: panels \| faceoff \| wipe \| swap, title?, left, right (each { label?, text?, image?, icon?, value?, color? }), winner?, flow?, token?: people \| dots \| coins, full?, panel? }`, cues `[left, right, verdict]` | 4.5 s | two sides of a claim: `panels` slide in from either side under label tabs (`value` fills a bar; on glass they tilt toward each other); `faceoff` flies two discs in from beyond the edges to meet with a "vs", then on the verdict a stream of people (dots, coins) pours from the `flow` side into the other, which swells, or the `winner` grows with a ring and a check; `wipe` fills the card with the before side and a handle wipes the after side over it to the middle (`full`: all the way on the verdict; else the before side greys with a cross); `swap` strikes the old pill and raises the new one in the accent |
| `device` | `{ look?: phone \| laptop \| browser \| window \| code \| terminal \| player, image?, title?, lines?, tracks?, scroll?, spot?: { x, y, r? }, zoom? }` | 4.5 s | a capture inside the thing it came from: a phone (metal rim, island), a laptop, a browser (`title` = the url) or a window; a tall capture `scroll`s; `spot` dims the screen around a circle from its cue and `zoom` pushes the camera into it. `code` types `lines` in an editor (line numbers, colouring, caret), `terminal` types `"$ "` commands and shows the output lines; `player` plays the picture with a progress bar, or with no picture shows waveform `tracks` lighting as the playhead crosses |
| `document` | `{ look?: doc \| pages \| news, title?, sections?: ({ label, lines?, text? } \| string)[] (1-5), pages?, images?, glow? }` | 4.5 s | `doc`: a script card (italic serif heading, sections on a dotted connector, placeholder lines); each section lights in the accent on its cue and its `text` types in; `pages`: a grid of pages (the user's page pictures, else plain placeholder pages) rising in, on a frosted panel with `glow`; `news`: an old newspaper front page laid down a little crooked on the frame (newsprint, masthead rules, `title` as the banner headline in caps, `sections[0].label` the dateline under it, `images[0]` the front-page photo in greyscale, text columns as grey lines); pair it with a `stamp` ("OPENED") over it |
| `diagram` | `{ look?: hub \| satellites \| flow \| link \| route \| cycle \| tour \| journey, title?, center?, image? (hub / satellites: the hub picture; route: the map), token? (journey), nodes: ({ label, icon?, image?, action?, place? } \| string)[] (1-8; link 2), panel?, stationLook? }` (`stationLook: "card"`, journey / tour: a picture card, the node's `image`, blooms at each station as it lights; its icon on a plate without one) | 5 s | how things connect: `hub` tiles round a hub disc with connectors drawing out; `satellites` pills slowly orbiting a glowing hub (far ones behind it; `image`, PandaStudio 2.1.101 and later, puts a picture in a round plate as the hub: a path, or `"@speaker"` for the speaker's own shot); `flow` a chain where every step waits greyed and lights on its word, packets running along drawn links; `link` two tiles, a line drawing between them and a check; `route` stops along a dashed route over a map grid with a token travelling to each (`image`: a map picture, an old map, laid as a sheet under the route instead of the grid, the plate taking the box's shape; each stop at `place: { x, y }`, fractions 0-1 of the map, else along an S curve; stop pills in the accent); `cycle` steps round a ring, curved arrows drawing on each cue, the arrow back to the first closing the loop and a pulse circling it (`center` labels the middle: a feedback loop, a flywheel, a routine); `tour` a longer process (4-8 steps) on a winding path across a big canvas, the camera gliding and zooming to each step on its cue and pulling back to the whole path at the end; `journey` a process told as a motion-graphic animation: `token` (the icon of the thing being worked on: `file-text`, `lightbulb`, `package`) pops out, hops along a winding path with a trail and dives into one station per step on its word; the station gulps it, a ring and sparks burst, its line icon draws itself stroke by stroke and then acts the step out (`action`: `spin` a gear, `scan` a magnifier, `stamp` a check, `write` a pen, `fill` a store, `send` a message, `grow` a chart, `shake` a bell, `bounce`, `pulse`; picked from the icon when unset); a check lands on each station the token leaves, the camera leads it and pulls back to the whole path at the end. Icons are any Lucide name (`file-text`, `list-checks`, `settings`, `eye`, about 300 bundled) or a plain word (`gear`, `document`, `ai`). A spoken process (steps in order, input to output, a loop) is a `journey`, `flow`, `tour` or `cycle`, never a numbered list; prefer `journey` when the steps act on one thing |
| `card` | `{ look?: glass \| solid \| light \| phone, title, accent?, text?, icon?, rows?: ({ text, icon? } \| string)[] (up to 5), glint?, badge? }` (`badge` up to 16 characters: a version pill over the title, `"v2.4"`, a release notes card) | 4.5 s | an information card: a title with its `accent` words in heavy italic, an icon tile popping on the corner, rows sliding in and checking off (the latest lit in the accent); the card grows to fit each row as it lands; `glint` runs a spark round the glass rim. `look: "phone"` (PandaStudio 2.1.101 and later) is a frosted glass phone: a squiggle, the title's lead words small, the `accent` words large and bold, then a round `icon` badge on its right edge (fixed timings, rows not drawn); put it `layer: "behind"` behind the speaker's head |
| `assistant` | `{ look?: answer \| search \| chat, app?, prompt?, rows?: ({ text?, sub?, mark?: check \| strike \| lit \| ad } \| string)[] (up to 8), messages?: ({ text, from?: me \| them } \| string)[], light?, collapseTo? }` | 5 s | someone asking an app: `answer` types the prompt, rings the field, pulses thinking dots, then the rows land (checked, struck, lit, sponsored; a row with no text is a grey placeholder); `search` is a search bar and result rows; `chat` bubbles land on their words (typing dots before theirs) and the thread scrolls |
| `socialCard` | `{ look?: comment \| thread \| post \| bubbles \| notice, platform?: youtube \| instagram \| x \| threads, author?, handle?, avatar?, text?, highlight?, image?, counters?: { replies?, reposts?, likes?, views? }, messages?: ({ from?: me \| them, text, reaction?: heart \| like \| laugh \| emphasis \| question } \| "> text")[] (up to 10), notices?: ({ app, title?, body?, icon? } \| "App: body")[] (up to 6), comments?: ({ author, text, likes?, avatar? } \| "Name: text")[] (up to 8), cues?, dark?, verified?, time? }` (`{}` draws sample content) | 5 s | social-media UI cards that build themselves, original generic layouts (avatar disc, name, handle, verified dot, counters, drawn icons; `platform` only hints colours and arrangement, never a logo): `comment` pops the avatar, slides the name in, reveals the words in turn, sweeps a highlighter over `highlight` and ticks the likes up until the like lights; `thread` is a column of comments joined by a thread line, the view travels down it on the cues and lands on the last one (lifted on an accent plate, its likes ticking); `post` unfurls (header, words, an optional `image`), the counters roll and the heart bursts; `bubbles` is a text conversation: typing dots before their messages, tails, tapbacks, Delivered then Read under your last message, the thread scrolling; `notice` drops phone notification banners one by one, each pushing the earlier ones down. After `vfx.follow` it is drawn inside the follow box, centred, and rides beside them; otherwise its zone (default `center`). Use the speaker's real words or a real comment they read out; never invent engagement numbers presented as real |

Layers: `around` is for `orbit`, `polaroids`, a `wordDrum` cloud and `mediaRig`
(their default; a behind-only `mediaRig` look draws behind, `trail` in front);
pin one to `front` or `behind` to draw every card on one side. `neon`, `bloom`,
`scrapbook` (and `slam`, `keyword`) read best `behind` only when the shot has
headroom (the top of the head below about 25% of the frame); on a tight crop
leave them in front, where `zone: auto` puts them above the face. Behind and
around elements and speaker stickers use the person matte: the preview shows
"Preparing background" while it computes, the export runs it itself. Run
`project.detect-face` (or `project.set-focal-point`) first so the cards,
walls and panels centre on the face.

### When a creator effect fits (one effect, one moment)

Creator effects are not only for the "everything my editor can do" reel.
Any edit can use one where a spoken moment asks for it, the way it would use
a zoom or a keyword. Pick the effect from what is SAID on that line, anchor it
on the word (`--wordId`), and leave it out when no line fits: a clean cut
beats a decorative effect.

| effect | the moment it fits | needs | not when |
|---|---|---|---|
| `reelWall` | the speaker talks about their own output or reach: posting every day, "I made 300 videos", their channel, "this is all me" | person matte, a medium shot with wall visible around them | a tight close-up (no wall to tile), two people in frame |
| `cardFan` | a reveal of a set: "here are the five thumbnails", "these were the options", results or examples you have pictures of (`images`) | person matte, headroom above the head (top of head below ~25% of the frame) | no headroom; nothing to show (don't fan five copies of the speaker for a reveal of things) |
| `orbit` | things around them: their tools or stack, clients, the people in their circle, "everything revolves around..." (`labels` for words, not pictures) | person matte | a list longer than 12 (use `scrollList`) |
| `polaroids` | memories and the past: "back in 2019", "when I started", a story with moments, with their own photos and `captions` | person matte | invented or generated photos presented as real memories |
| `mediaRig` | a run of pictures, clips or results the speaker moves through: "look at all of these", a portfolio, a year in pictures, a fast montage (`flicker`, `rampTo`), a world of ideas round them (`tunnel`, `dive`, `curvedWall`); `focus: close` to land on the one that matters | person matte for the around / behind looks; the user's own pictures, or her own shot | one or two pictures (use `cardFan` or a picture overlay); more than one rig in a Short |
| `sticker` twin (`image: "@speaker"`, `twin: true`) | two sides of the speaker: "part of me thinks... the other part", me vs me, a debate with themselves | person matte | an actual second person is in the frame |
| `wordWall` | the one word the video is about, a mantra or an obsession: "consistency, consistency, consistency" | person matte; one word or a 2-3 word phrase | a sentence; more than once per video |
| `neon` | a name, a brand or the hook word; a late-night or "vibe" line | headroom for `layer: behind`, else front | long text (keep it to 1-3 words) |
| `bloom` | a warm or emotional word: dream, love, beautiful, finally | nothing special | serious or bad news |
| `scrapbook` | a playful, DIY or "secret" phrase, a collage or crafts topic | nothing special | a sober business point |
| `keycaps` | typing, writing, code, a shortcut, a password, a short word they spell out | up to 24 letters | a long phrase |
| `keystroke` | the exact shortcut pressed in a tutorial ("press Cmd Shift P") | a few chords | decoration (use keycaps) |
| `productCard` | ONLY when the speaker names a product or offer with a price or a call to buy | the real name and price from the speech | inventing a price; anything that isn't for sale |
| `scrollList` | a long list said quickly: tools, songs, channels, accounts, "and a hundred more" | the items from the speech | 1-3 items (use `steps` or `card`) |
| `splitScreen` | three versions or angles: "three ways to...", before / during / after, wide-medium-close for drama | a steady shot (it zooms the speaker's own frame) | a shaky or moving camera |
| `hud` | a technical or "how it works" beat on a talking head: a signal or rhythm (`wave`), the world or reach (`globe`), searching or scanning (`radar`), a level, score or progress (`dial`), people or a community (`network`) | headroom behind the head, person matte | more than one at a time |
| `ribbon` | the hook or a premium hero line, the open of a polished Short | person matte for `veil` | more than two in a Short |
| `kineticText` | a punchy phrase said word by word: a slogan (`land`), a repeated word (`clones`), a list of short lines (`roll`), "delete this", "select all", an edit or a correction (`select`), a whole sentence written on a board as it is said (`board`) | the words from the speech, `cueWordIds` one per word | a sentence over 16 words |
| `title` | a hook, a headline, a promo line, a feature name, a call to action: any line of type that should arrive with character (pick the animation for the feel: kinetic = energy, sweep = polish, classic = calm, characters = tech, blink / loop = neon and nightlife) | a short line of the script | a phrase said word by word on its words (`kineticText`), a word behind the speaker (`behind`) |
| `wordDrum` | a set of alternatives or qualities said in a row: "faster, simpler, cheaper" (`drum` / `wheel`), topics around them, "people call me..." (`cloud`, person matte) | 2-12 short words from the speech, `cueWordIds` one per item | a single word |

**Where they work.** They are built for vertical video of one person on
camera. Behind and around effects (`reelWall`, `cardFan`, `orbit`,
`polaroids`, `mediaRig`, twin stickers, `wordWall`, `behind`, `hud`, `ribbon` with `veil`) cut
the speaker out with the person matte: camera footage only, never a screen
recording, and not while two people share the frame (podcast pair or grid
layouts: use them on a solo section only). They need a steady camera: on a
handheld shot stabilize first or pick a front effect. Run
`project.detect-face` first so they centre on the face. On 16:9 long-form,
`neon`, `bloom`, `scrapbook`, `keycaps`, `productCard` and `scrollList` sit
fine beside the speaker; the behind effects need the speaker large in frame.

**How many.**
- A Short (15-60 s): 2-4 creator effects, never the same one twice, never two
  in a row without at least 4 s of plain speaker between them, and none
  stacked on a zoom, a slam or another graphic on the same beat.
- Long-form (16:9, minutes long): 0-2 in the whole video, only at a real peak
  (the hook, a chapter's big reveal). A talking-head explainer with none is
  normal.
- The "everything my editor can do" reel (`creator-effects` pack /
  `creator-effects-short` recipe) is the one exception: an effect on almost
  every beat, by design.
- A style pack plans its own: inside a pack edit, don't add more on top.

### The creator-effects reel, one call per effect

| effect (as in the "everything my editor can do" reels) | one call |
|---|---|
| wipe text | captions with `caption.set-template --templateId=clipWipe` |
| reel wall | `reelWall {}` |
| text slam above the head | `slam { text }` (`layer: behind` with headroom) |
| color bloom | `bloom { text }` |
| card reveal | `cardFan {}` |
| twin stickers | `sticker { image: "@speaker", twin: true }` |
| orbit | `orbit {}` |
| carousel (3 cards at the bottom) | `steps { items: [a, b, c], images: ["@speaker", "@speaker", "@speaker"] }` |
| kinetic title | `keyword { text }` |
| word wall | `wordWall { text }` |
| call to action | `endCard { lines: [ask, line] }` |
| green screen | `project.set-clip-chroma-key` on green-screen footage; otherwise `project.add-background-effect --mode=image --backgroundImage=<studio>` |
| neon sign | `neon { text }` |
| polaroid pile | `polaroids {}` |
| 3D picture ring, tunnel, wall, fly-through | `mediaRig { look }` |
| add to cart | `productCard { title, price? }` |
| text behind you | `behind { text }` |
| scrapbook text | `scrapbook { text }` |
| background blur | whole video: `project.set-speaker-background --mode=blur` (replaces any earlier whole-video background); one stretch: `project.add-background-effect --mode=blur` |
| three scenes | `splitScreen {}` |
| keys falling | `keycaps { text }` |
| scroll overlays | `scrollList { title, items }` |
| rolling text blocks | `kineticText { text, look: "roll" }` |
| an animated title (any of 79 text animations) | `title { text, animation: "slam-zoom" }` |
| a word stepping out in copies | `kineticText { text, look: "clones" }` |
| words landing big, one under another | `kineticText { text }` |
| a typed line selected by a pointer | `kineticText { text, look: "select" }` |
| a sentence written on a board as it is said, a word highlighted | `kineticText { text: "it is about {mark:design}", look: "board" }` |
| words on a turning wheel | `wordDrum { items, look: "wheel" }` |
| a turning drum of words | `wordDrum { items }` |
| words popping in round the speaker | `wordDrum { items, look: "cloud" }` |

The `creator-effects-short` recipe puts them together with variety rules
(never the same effect twice in a row, picture / word / scene effects in
rotation, one full-frame takeover per 6 s at most).

Text limits: 160 characters per field (a lower-third subtitle 320; a ticker
2000, a crawl 6000, credits 200 entries); keep headlines to 1-4 words, a slam
to one short statement. Any script, symbols (≤ ≥ → ✓ ★) and colour emoji draw
in the preview and the export.

Timing: `durationMs` / `endWordId` on add; `project.update-motion-element
--elementId --atMs --durationMs` to retime one (annotations and arrows:
`project.update-region --startMs --endMs`). The editor has
typed Start / Length fields (0.1 s steps) for elements and annotations, so a
short arrow can show for exactly 0.5 s.

## Style

`style: { family, accent, highlight, text, surface, font, size, outline, opacity, secondary, faces, lineFit }`,
every field optional. Defaults come from the workspace brand kit (`workspace.get-brand`):
accent = brand primary, highlight = brand accent (else gold), fonts from the
brand when the engine has them (else the family's bundled face).

`surface` is the colour of the element's own plate: the lowerThird plate, the
chip pill, the endCard band, the ticker band. Want a dark lower third with
white text? `style: { surface: "#0B1220", text: "#FFFFFF" }` (highlight is the
emphasis colour, not the plate). Without `surface` the family picks it
(`clean` = the brand's light card, `bold` = accent); text left unset picks a
readable ink for the plate, and a `text` colour the family plate can't carry
(white on the clean light card) swaps the plate for a dark one instead of
drawing invisible words. `look: "plain"` on a lowerThird drops the plate
altogether (the text alone, with its shadow).

| family | look |
|---|---|
| `bold` | Poppins, heavy, accent plates, big motion (Shorts) |
| `editorial` | Inter, restrained, shadowed type, thin rules (long-form) |
| `clean` | Inter, light cards, gentle motion (tutorials) |
| `playful` | Poppins, pills, bouncier motion |
| `paper` | Vox paper-cut: Playfair Display in ink on torn newsprint strips that slap on one by one (slightly crooked, soft shadow, grain), a yellow highlighter swipe on the emphasis word, JetBrains Mono label strips (chips, subtitles, count labels). Made for a paper backdrop + keyed-out speaker (`style-edit --style=paper-cut` sets that up) |

Paper strip layout: headlines of 7 words or fewer stay on two strips with
balanced breaks (never a lone word on the last strip); longer ones use three.

`size`: xs | s | m | l | xl (0.6 to 1.55). Text elements size their type by
it; cards, charts, tables, devices, diagrams, social cards, pictures and the
other graphics are scaled whole about their centre (growing only while they
stay on the frame); a cursor sizes its pointer. It does nothing for field,
mark, reelWall, ribbon and splitScreen (the editor hides it there) or vfx (its
own content.size). `outline: true` gives slam / behind an outline
look. `font`: any bundled face (Inter, Poppins, JetBrains Mono, Playfair
Display, Bebas Neue, Anton, Great Vibes, Archivo, Archivo Expanded, DM Sans,
Monocraft, Instrument Serif, EB Garamond, PT Serif, Caveat Brush) or a font the
user imported.

### Rich text: one line, several faces (2.1.82+)

The text of `keyword`, `chip`, `highlight` and `lowerThird` (title and
subtitle) can set single words in their own face, so a heavy sans headline
carries an italic serif accent word ("the RISK of *trust*"):

- `*words*`: the "em" face, by default the italic serif (Instrument Serif,
  a touch larger).
- `{name:words}`: a named face. Built-ins: `serif`, `garamond` (EB Garamond
  italic 700), `playfair` (Playfair Display italic), `script` (Caveat Brush),
  `mono`, `light` (300), `regular` (400), `heavy` (900), `italic`, `accent`
  (accent colour), `highlight`, `gold` (Playfair Display 700 filled with a
  gold gradient: "{gold:Legacy}"), `gradient` (highlight-to-accent gradient).
- `style.faces` defines or overrides faces: `{ "em": { "font": "EB Garamond",
  "italic": true, "weight": 700, "scale": 1.13, "color": "accent" },
  "of": { "font": "Instrument Serif", "italic": true, "scale": 0.6 } }`.
  Fields: `font`, `weight` (100-900), `italic`, `color` (a colour or
  `accent` / `highlight` / `text`), `scale` (0.3-3, shares the baseline),
  `letterSpacing` (em), `baselineShift` (em, + = down), `gradient`
  (`["#FFE9A8", "#C8892B"]` or `accent` / `highlight` / `text`: the word
  filled top to bottom with the two colours; wins over `color`; 2.1.94+).
- A face covers whole words; `\*` and `\{` are literal. The engine shapes each
  word in its face, so wrapping, centring and plates use the real widths and
  preview = export.

`style.lineFit: "width"` (keyword) sets every line of a stacked headline to
the same width, short lines bigger (lines balanced, or break them with `\n`);
`"line"` sets the whole text on one line fitted to the width (a big word). `content.motion:
"slide"` (keyword) slides each line in from off frame, alternating sides
(`slideFrom`: the first line's side, default `left`), decelerating hard, and
on out the way it came, instead of the word-by-word rise. `style.shadow:
false` sets the text flat (no drop shadow); `style.weight` (100-900) sets the
main text's weight over the family's; `style.stack: true` (keyword) breaks
each paragraph into a balanced stack of lines (two for 2-4 words).
`text`: the main text colour (it also wins over a lower third's plate ink).
`opacity`: the main text (0-1).

### Kinetic title options (2.1.94+)

Options on the text elements for social-reel titles. All optional; leave
them out for the usual look. Following a person (an element with `follow`
and a `frame`) each draws inside / centred on the person's box and rides
them.

| type | option | what it does |
|---|---|---|
| `keyword` | `motion: "reveal"` | the first word lands big in the middle, then the view pulls back to the whole headline while the other words slide in |
| `keyword` | `motion: "sweep"` | each line revealed left to right by a band of light crossing the letters |
| `keyword` | `tilt3d: true` | (slide) each word slides in from alternating sides with a tilt that settles, on an uneven beat |
| `keyword` | `whip: true` | (slide) a motion-blur streak while the type travels; the accent words set in italic and whipped in last |
| `keyword` | `look: "poster"`, `kicker?` | editorial poster: a small spaced kicker line (or the text's first line), thin rules drawing across, big width-fitted words rising between them |
| `keyword` | `look: "billing"`, `kicker?` | (PandaStudio 2.1.101 and later) vintage playbill: the words on one line in tall condensed type (`style.font`, e.g. Bebas Neue, stretched 1.12x) with a hard drop shadow and a dark keyline, the kicker above in small-caps serif in `style.highlight`; one colour unless `accent` names words; a stepped drop-in |
| `keyword` | `look: "quote"`, `veil?` | a pull quote: a short accent rule draws in, the text sits left under it and its words land one after another over the element's span (paced like speech), accent words (`accent`, rich text faces) in the accent face; `veil: true` blurs and darkens the whole frame behind it while it holds. Give it a long span (the sentence being said) and a `{ x, y, w, h }` zone |
| `keyword` | `blocks: true` | each line on its own solid block (accent / ink in turn) wiping in, then a rule drawn under them |
| `keyword` | `look: "tag"`, `kicker?`, `note?` | paper collage: one big serif word rising in (the style font, a faint lighter top), `kicker` on a torn cream paper tag laid over its right end, `note` on a tag under it ("it was a" / Race / "for the sky") |
| `count` | `look: "tag"` | the same paper collage title for a number: it counts up big, `headline` on the tag above, `label` on the tag below ("they had" / 410 / "days to build it") |
| `sticker` | `look: "torn"` | a photo (any picture, not a cut-out) on cream paper with torn, ragged edges, sliding up into place with a slight tilt: street strips and sky panels in a collage. Not with `"@speaker"` or `twin` |
| `sticker` | `drift: -50..50` | drifts sideways that % of the frame width over its time on screen (a cloud crossing the sky); works with both looks |
| `highlight` | `look: "brush"` | a painted brush stroke behind each line instead of the marker bar |
| `highlight` | `glow: true` | a soft glow round the letters |
| `chip` | `glowEdge: true` | a neon capsule: black plate, white label, a lit gradient rim with a soft halo, traced in |
| `chip` | `button: true, cursor: true` | a large call-to-action button pressed by a big pointer (sink, spring, ripple, light sweep; the sound on the press) |
| `ticker` | `rows: 2-4`, `settle?` | stacked marquee rows of the items in big type, alternating direction (solid / outlined); `settle`: they race, then each eases to a drift at its own moment |
| `ticker` | `enter: "scatter"` | the letters fly in from scattered places and settle into the scrolling line |
| `ticker` | `path: "wave"`, `waveAmp?` | one giant line riding a sine wave across (`waveAmp` 0.1-2 x the letter height, default 0.6) |
| `ticker` | `full: true` | (the one-row band) the text already spans the band as it wipes in, so it reads as a tape label crossing the frame (`style.surface` the tape colour, `style.text` the letters, a `{ x, y, w: 100, h }` zone) |
| `wordWall` | `look: "marquee"` | one row: the text in glowing caps (core = `style.text`, else the accent lifted toward white; glow = `style.accent`) streaking in with motion blur, racing, then drifting sideways and repeating in a band near the top (about 22 % down, 6.6 % of the height tall) behind the head; `background` = the band's shade fading down from the top edge. A `{ x, y, w, h }` zone sets the row instead. Not with `rows`, `items`, `logo` or `sway` |
| `link` | `look: "notes"`, node `kicker?` | small dark note cards in a row (centred in the box): a node's `kicker` in accent caps over its label (rich text: `*words*` in the accent face), each card rising in on its arrival, accent arrows drawing from one card to the next on their lines' times (`lines` from i to i+1). `style.surface` = the card colour. Layout row only; no flow |
| `crawl` | `mode: "push"`, `snapFlat?` | each line drives in on the tilted plane, pushing earlier lines back up it; `snapFlat` swings the block flat to camera at the end |
| `lowerThird` | `lines: [...]` | (typewriter) after the title each line types in word by word; the caret sweeps a line away before the next, the last one stays |
| `lowerThird` | `caretGlow: true` | (typewriter) a glowing caret and a band of light trailing it as it sweeps |
| `lowerThird` | `frame: true` | (typewriter) a frame round the typing that grows with it |
| `assistant` | `collapseTo: "Searching 40 sources"` | (search) after the query is sent the prompt pill collapses into a compact status pill with that line (no card when there are no rows) |

Combinations the parser refuses (fix the call, it says why): `tilt3d` / `whip`
with a motion other than `slide` (left out = slide); `look: "poster"`,
`"billing"` or `"tag"` with `blocks`; poster, billing, tag or blocks with a
`motion`; `kicker` without poster, billing or tag, `note` without tag;
sticker `look: "torn"` with `"@speaker"` or `twin`; highlight `brush` with `bar`;
ticker `path: "wave"` with `rows`; ticker `full` with `rows`, `enter` or `path`;
`look: "quote"` with `blocks` or a `motion`; `veil` without look quote; wordWall
`look: "marquee"` with `rows` / `items` / `logo` / `sway`; link `look: "notes"`
with a layout other than row; `snapFlat` without `mode: "push"`;
lower-third `lines` / `caretGlow` / `frame` with look plate or plain;
`collapseTo` with a look other than search. Example, a gold word behind the
speaker: `{ type: "keyword", content: { text: "Built to {gold:last}",
motion: "reveal" }, layer: "behind" }`.

`secondary: { size, opacity, color }` styles the element's smaller line on its
own: a count's label, a lower third's subtitle, a ticker's label box, credits
roles. `size` is relative to the default (0.4-2.5), so a count with a big
number and a small, faint label is
`style: { secondary: { size: 0.8, opacity: 0.6 } }`, and a louder label is
`secondary: { size: 1.6, color: "#FFD23F" }`.
Mix families only on purpose: one family per video reads as designed.

## Where it sits: zones

`zone: "auto"` (default) puts each type in its home and keeps front elements
off the face (face tracking / the clip focal point): 9:16 = a band above the
face, else the top 8-30%; 16:9 = beside an off-centre face, else the top band,
else the lower band; lower thirds and progress bars have their own homes.
Named bands: `top`, `upper`, `center`, `lower`, `bottom` (still nudged off
the face). Exact: `{ x, y, w? }` in PERCENT of the frame (0-100, not 0-1:
`{x:50,y:34}` = centred, a third down), (x, y) = the element's CENTRE, w = its
width. Dragging an element on the canvas sets this.

Elements on screen at the same time never cover each other (same layer;
`frame` and `behind` excepted). The one added first keeps its spot; a later
one whose spot is taken stacks right under or over it, else moves to the next
free band, else steps down in size, still off the face and the caption band.
An exact `{ x, y }` element never moves (the others dodge it). When no free
spot exists (two exact elements on one spot, or too many tall blocks at once)
`add-motion-element` / `add-motion-elements` / `update-motion-element` return
`warnings` naming the overlapping elements: tell the user, then shorten, move
in time or remove one.

## Layers: in front of or behind the speaker

`layer: "front"` (default) draws over the video. `layer: "behind"` (the
default of `behind`, `reelWall`, `cardFan`, `wordWall`) draws behind the person: with a chroma key or a
"remove" speaker background it sits under the transparent video; otherwise
PandaStudio cuts the person out with the person matte and draws
[video] → [element] → [person], so the head passes in front. Check with
`project.render-frame` that the word still reads around the head. Any type can
go behind (a count behind the speaker, a keyword), not just `behind`.
`layer: "around"` (`orbit`, `polaroids`, `mediaRig` only, their default) splits the
element: the cards on the far side of the speaker draw behind her, the rest in
front.

Front elements are part of the foreground stack with media overlays and
annotations: position = group base + `zIndex` (B-roll 0, media overlays 1000,
annotations 2000, front elements 3000), higher on top, so by default an
element draws over every picture and title on screen with it. `zIndex` on an
element (default 0) orders it among elements and, past 1000, across groups:
`-2500` puts it under the default overlays. Behind elements stay under the
person whatever their `zIndex` (it orders them among themselves).

## Sound roles

`sound`: auto (the type's role, table above) | none | pop | whoosh | hit | tick
| bell. Elements make no sound by themselves: `project.compose-soundtrack`
reads each role and scores it at the element's start (steps: every item's cue,
slam: a hero hit), so call it LAST. Paper-family elements on `auto` get
paper foley instead (library sound cues in the group `paper-sfx`, replaced on
re-run), timed to each strip's impact. Set `sound: "none"` on an element that
should stay quiet.

## Recipes

**Short (9:16, 15-90 s)**: `project.style-edit --style=bold-short` covers it.
By hand: a keyword hook in the first second, one element per 3-4 s beat
(count for numbers, chip for terms, stamp for verdicts, one slam on the hero
line), zooms between them, an end card, `compose-soundtrack --style=short`.
Captions can stay on (`caption.move` them clear of the top band) or go when the
keywords carry the meaning.

**Long-form talking head (16:9)**: `project.style-edit --style=editorial-long`.
By hand: a keyword on the claim of each section, a lower third per chapter,
count for the key numbers, at most one slam, sparse (one element per 10-20 s),
`compose-soundtrack --style=talking-head`.

**Tutorial**: `clean-tutorial`: chips for tool / menu names, steps for
sequences (`cueWordIds` on each item's word), progress for a countdown, no
slams or stamps, `compose-soundtrack --style=calm`.

**Code-switched speech (Tanglish, Hinglish)**: the speech map already flags
English statements and key terms. Pass `texts` with an English keyword for
the hero moments in the other language; English phrases are used as spoken.

## When to use HTML instead

Native elements cover keyword graphics. Use an HTML composition
(`motion.render-html`, custom-html.md) when the graphic is bespoke: a chart,
a diagram, a UI mock, a logo animation, a scene that isn't text, a layout no
type expresses.
Both can share a video: native elements for the words, HTML for the one
illustrated moment.
