# Paper films: a drawn story made of cut-out paper (PandaStudio 2.1.111+)

The look of a Vox explainer or an editorial collage: pieces cut out of paper with a cream rim and a real shadow, laid on a coloured sheet on the narrator's word, a red marker that rings, points and crosses out, torn sheets, maps, tape, big facts on paper strips. It is a second look of drawn stories: the same `drawing.*` verbs and the same steps as `reference/drawn-stories.md`. Read that first, then this. You still draw everything for the story itself; the app only gives you the paper.

**Pick it for** an explainer or documentary with an argument: how something works, why something happened, evidence, maps, numbers, objects, places, comparisons, history. **Pick the storybook look instead** when the film lives from a character's acting. In a series, vary the two.

## What is different from the steps in drawn-stories.md

- `drawing.start { ..., look: "paper" }`. Every shot's artist then gets this guide. A story started with `from` keeps its look.
- **The cast** is a palette of 5 or 6 flat colours, then one function per object, person and map that appears more than once, each drawn round (0, 0) with its size in the comment: `// pump(g): the iron pump, 300 x 620, its handle's joint at (0, -210)`.
- **The shot list** says for each shot: the sheet's colour, the two to four pieces, the word each one lands on, and what the marker does. Shots are 3 to 6 s. Change the sheet's colour when the subject changes, not every shot.
- **Words on screen** come from the style on top (`paper-long`; `paper-short` for a Short, 2.1.112+), as torn strips and big numbers: no letters in the drawing. Say in `draw` where the strip will go ("keep the top left third empty for a label"). It shows a label in about half of the shots.
- In the edit: the `paper-long` style, not `drawn-long`; for a 9:16 Short `paper-short`, not `drawn-short`.

## The paper kit

These come on top of the code guide: stage, pen, time, `keys`, `worldMap` and `body` all work.

- `s.board(color, { pattern: "plain" | "grid" | "print" | "speckle", seed })` first, right after `s.camera`: the sheet everything lies on. It reaches past the frame and puts paper grain over the finished picture. Every paper shot starts with it. "grid" for facts and plans, "print" for the past and the news, "speckle" for earth and sand.
- `s.cut(name, depth, g => {...}, { x, y, scale, rot, in, how, out, outHow, rim, lift, shake, pivot })`: **a piece cut out of paper.** Draw its art round (0, 0), without `t`. The rim, the shadow and the small stop-motion shake are made for you. `in` is the second it is laid down (put it on a word: `say("pump") - .1`), `how` it comes: "pop" (default), "drop" (slapped down from above), "left" / "right" / "up" / "down" (slides in from that side of the frame: "up" rises from below), "fade". Without `in` it is there from the start. `out` and `outHow` take it away. `rim` px of paper round it (7; 10 to 14 for a big hero; 0 for a sheet, which has its own edge). `lift`: 0 lies flat, 1, 2 floats near the lens.
- `s.cutLive(depth, g => {...}, {...})`: the same for art that moves by itself, drawn every frame: a pump handle, a paper person walking (`J.draw`), a turning wheel. `pivot` is the point it grows and turns about.
- `say("pump")` needs no comma or full stop. Many small marks (over 50 dots, bricks, windows) go into ONE path: `g.begin()`, all the `rect`s, one `fill`.
- One name = one drawing, laid as often as you like: 127 coffins are one `s.cut("coffin", ...)` in a loop, each with its own `x`, `y` and `in`. Two different drawings need two names.
- Marks that ride on a moving piece (dots on a map that slides or turns): give the piece `shake: 0` and draw them in an `s.live` with `g.at(x, y, rot, () => {...}, scale)`, the same numbers as the piece.
- A piece takes .42 s to land. `in: say("pump") - .1` starts it just before its word; for "drop", `- .25` so that it hits on the word. If the word is the line's last, start it one word earlier.
- A cut-out may move: `x`, `y`, `rot` and `scale` can use `t`. Use `twos(t)` in place of `t` for the look of stop motion (12 steps a second).
- `sheet(g, x, y, w, h, color, { edge, seed, rough })`: a torn sheet (x, y is its top left corner). Then `g.inside(() => {...})` prints on it: a map, `newsprint`, lines, dots. Lay it with `s.cut(..., { rim: 0 })`.
- `torn(points, seed, rough)`: the torn outline of any shape, for `poly(..., true)`: hills, ground, a cross-section of earth, water.
- `tape(g, x, y, rot, length)`, `pin(g, x, y, color)`: hold a photo or a map in place.
- `newsprint(g, x, y, w, h, { columns, line, color, alpha })`: lines of print too small to read.
- `halftone(g, x, y, w, h, color, { gap, from, to, angle, alpha })`: printed dots that grow along `angle` (0 to the right, `Math.PI / 2` down). Inside a shape it is the shade that makes it look like a cut-out photo: `g.curve(...).fill(coat).inside(() => halftone(g, ..., "#1d140e", { from: 0, to: .8, angle: .3 }))`. On a face only down one side, small and faint (`gap: 9, alpha: .3`, a darker skin tone), or it looks like a rash.
- **The marker**, in an `s.live(1, g => ...)` on top, `part` 0 to 1 how much is drawn (`keys(t, [[say("pump"), 0], [say("pump") + .5, 1, "inOut"]])`): `marker(g, points, part, color, width, { dash })`, `markRing(g, x, y, rx, ry, part, color, width)`, `markArrow(g, [x, y], [x, y], part, color, width, bow)`, `markCross(g, x, y, size, part, color, width)`. Its red is `MARKER` (evidence, danger, wrong); a tick is a `marker` in a dark green. The rim's paper is `CREAM`.

```js
// cast
const NAVY = "#1d2e4b", TEAL = "#1f6d6c", SAND = "#e8dcc4";
// jug(g): a clay jug, 260 x 340, standing on y = 170
const jug = g => { g.begin().curve([[-60, -170], [60, -170], [70, -120], [130, 20], [80, 170], [-80, 170], [-130, 20], [-70, -120]], true)
  .fill("#b4532e").inside(() => halftone(g, -130, -170, 260, 340, "#3a170a", { from: 0, to: .85, angle: .4 })); };

// shot
shot((s, t, { dur, say, W, H }) => {
  s.camera(W / 2, H / 2, 1 + .05 * t / dur);
  s.board(SAND, { pattern: "grid" });
  s.cut("field", 1, g => { sheet(g, -420, -300, 840, 600, TEAL); }, { x: 640, y: 560, rot: -.03, rim: 0, in: .05, how: "left" });
  s.cut("jug", 1, jug, { x: 640, y: 540, scale: 1.5, rim: 10, in: say("jug") - .1, how: "drop" });
  s.live(1, g => markRing(g, 640, 540, 260, 320, keys(t, [[say("old"), 0], [say("old") + .5, 1, "inOut"]])));
});
```

## What good looks like on paper

- **One idea, laid out like a page.** Two to four pieces, one of them the hero: it fills half the frame's height or more. The empty sheet around it is part of the design, so leave one calm area on purpose, not many small gaps.
- **Flat, bold shapes.** Cut with scissors: simple outlines, two or three flat tones, `halftone` for shade, few or no ink lines. Never soft glows, never shiny gradients. Real detail makes it good: the right hat, the right windows, rivets, a pump's spout.
- **Colour blocks.** The hero stands out from the sheet in hue and in lightness. Red belongs to the marker and to one thing that matters.
- **It lands on the word.** Something is laid down, slides, is ringed or crossed out every 1 to 2 s, each time on the word that names it. The setting is there at 0 to .2 s, so a shot never opens on an empty sheet.
- **Overlap.** Pieces lie over each other and run out of the frame: ground, a street or a crowd reaches 200 px past the edge. A slight tilt (`rot` up to .05) on papers, none on buildings and people.
- **The marker does the arguing**: a ring round the evidence, an arrow from cause to effect, a cross through the wrong idea. One or two marks a shot, drawn in .4 to .7 s, then they stay.
- **Vary the page**: hero alone; two things face to face; a row of the same thing (a count); a map; a cross-section of the ground; a pinned photo with a ring; very close on one detail. Never the same page twice in a row.
- **People are paper dolls**: a clear outline from hat to shoes, a simple face (two dots, brows, a nose, a moustache), clothes that say who they are. Half figures cut at the waist by the frame's lower edge are fine. Move one thing: an arm, the head.
- **Counts are honest**: 30 graves are 30 marks. For big numbers say in the cast what one mark stands for.
- The camera drifts a little (zoom 1 to 1.06). A push to 1.3 is for the one shot that finds something.

## Tall pages (a 9:16 Short, 1080 x 1920)

- **Three bands.** Strip or calm sheet from y 150 to 420, the hero from 420 to 1420, captions from 1490 to 1660: nothing that matters lies under the captions or below them, only the sheet, ground or a piece that runs off the page.
- **One hero, 700 to 1000 px wide**, a little out of the frame if it likes. Two things are compared **one above the other**, never side by side at half size. Three pieces are the most a tall page carries.
- A world map doesn't fit a tall page: show the part the line is about (`span` 60 to 140), or lay a wide map tilted and let the camera or the sheet slide along it.
- Slide pieces in from the sides and drop them from above; stack them so that a later one half covers an earlier one.
- A new thing every 1 to 1.5 s, and the first shot has its hero down at 0 s, on a page that is odd enough to stop a thumb.

## What goes wrong on paper

Look for these on the sheet, in this order:

1. Magenta or the edge of a ground sheet inside the frame: make it wider.
2. A piece is cut off by a mistake: its art isn't round (0, 0), or it stands half out of the frame without a reason.
3. The hero doesn't stand out: same tone as the sheet. Change the sheet's colour.
4. Everything is small and evenly spread, like icons on a slide: make one piece twice as big and let others overlap it.
5. A ring or an arrow misses its target: aim it with the same numbers as the piece.
6. A piece lands late or early, or nothing new happens for 2.5 s.
7. The rim shows inside the art: two shapes don't touch. Overlap them.
8. The place for the label is covered. The lowest eighth stays calm for captions.
9. An object nobody would recognise: draw the one feature that names it, bigger.
