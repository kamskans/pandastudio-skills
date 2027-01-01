# Drawn stories: an animated film you draw in code (PandaStudio 2.1.109+)

A narrator tells a story and every shot is a moving illustration that YOU draw, as code, for that story: its characters, places and action. No picture model, no video model, nothing to buy. Nothing is premade either: the app gives you a pen, movement helpers, the time of every spoken word and a renderer.

Use it for "an animated story / documentary with no footage", history, nature, science, fables, journeys, long or Short. Not for: photoreal pictures or a slideshow (`project.add-narrated-scenes`), talking cartoon people with lip sync (`sketch.*`), a product film (3D scene).

**Before you start, tell the user two things:**
- **The model.** Drawing takes a strong model: Opus class draws best, Sonnet class is good with slightly stiffer figures. On a small or fast one (Haiku, mini, flash, nano, a small local model) say the film will look stiff and offer to go on after they pick a stronger one.
- **The time and the usage.** Each shot is a few hundred lines of drawing. A 30 to 60 s Short takes minutes; a 10 minute video is about 100 shots and a lot of the user's AI usage. For anything over 2 minutes, agree the length first, and show the first 3 or 4 shots before you draw the rest.

**Two looks.** `look: "storybook"` (the default) is this page: painted characters who act. `look: "paper"` (2.1.111+) is a collage of cut-out paper with maps and a red marker, like a Vox explainer: the same steps, plus [`paper-films.md`](paper-films.md). Pick paper for an argument with evidence, numbers and places; storybook for a story that lives from its characters. Making several films for one channel? Vary them.

## The steps

You are the director: you write the script and the characters and say what each shot shows. The app has the shots drawn side by side, so a film takes minutes, not an hour. Don't write the shots one after another yourself.

1. **Script and shot list.** One sentence or two per shot, 3 to 10 s spoken. A narrator says about 2.6 English words a second with the pauses (a 35 s Short is about 90 words; a year like 1838 counts as 4; a documentary full of dates and short sentences comes to about 2.1): count before you voice it, so it is voiced once. Languages with long words, such as Tamil or German, say fewer. For each shot write down: what we see, from how close, what MOVES and on which word. Facts must be true.
2. `drawing.start { scenes: [{ say }], title, aspectRatio, voice }` (job). The script is voiced as one take and every word is timed. `voice`, `model` and `language` are plain text beside `scenes` (`model: "kokoro", voice: "bm_george"`; Tamil: `model: "zonos3-local", language: "ta", voice: "voice-..."`; that engine speaks in a voice the user made, so take the id from `voice.list`, and with none ask them to add their voice or to record the lines themselves for `audioPath`). You get `drawingId` and, per shot, its seconds and `words: "octopus@1.24 ..."`. The local voice sounds out names it doesn't know; if one comes out wrong, `pronunciations: { "Nguyen": "win" }`. While it runs, write the cast.
3. **The cast and one shot, together.** `drawing.save { part: "cast", code }`: the palette, then a function for every character, prop and place used in more than one shot, each with a comment on how to call it: the artists see only this code. In the same turn save the shot that shows the main character best, then `drawing.look { drawingId, shot }`. Mend the cast if the character is wrong (one look more, not three): everything else stands on it.
4. `drawing.draw { shots: [{ shot, draw }, ...] }` (job) with ALL the other shots in one call. `draw` is your direction, two to five sentences: the view, the setting, who does what on which spoken word, something near and something far, and how it differs from the shot before. Each artist gets this guide, the cast, the script and your direction, runs its code and mends its own errors; what the checks found and it left comes back as `problems`. The result brings a sheet of every shot.
5. **Look once, mend once.** Read the shots in order, as the film plays (does each one lead to the next?), then go through the sheet with "What goes wrong" below and send everything that is really wrong back in ONE `drawing.draw` with `{ shot, change }`. That is the only round: a second one is for something plainly broken (a missing head, an error), never for polish. No look at a movement up close unless a shot's story depends on it.
6. `drawing.render` (job). The first render places every shot and the narration in the project. Later renders swap in only what changed. Each swap is one entry in the Changes list: `changes.undo` brings the old drawing back.
7. Then the edit on top: the `drawn-long` or `drawn-short` style (paper look: `paper-long`, or `paper-short` for a Short) for title, places, captions and score. Export as usual.

No AI connected in PandaStudio (`no_connected_ai`)? Write the shots with `drawing.save { part: "shot-N", code }`, several in parallel calls, or share them between helper agents if you can start them. `drawing.save { edits: [{ old, new }] }` is also the quickest way to change a colour or a number.

To change a finished film: `drawing.get { drawingId, part }`, `drawing.save` with edits (or `drawing.draw` with `change`), `drawing.look`, `drawing.render`. A changed script: `drawing.start { from: <drawingId>, scenes }` voices it again and keeps the cast and every shot whose line is the same, in a NEW project (the old one stays as it was; delete it if the user doesn't want it). `from` is also how a second episode keeps its characters.

## The code

Plain JavaScript. No imports, no network, no files. The top-level names of `cast` are visible in every shot.

```js
// cast
const INKY = "#1b1a2a", SEA = tone("#2d7f95");
function diver(g, J) { J.draw(g, () => { /* draw on the joints */ }); }

// shot-1
const swim = floating({ x: t => 300 + t * 90, y: t => 480 + 14 * wander(t), tilt: 60, kick: 1 });
shot((s, t, { dur, say, W, H }) => {
  s.camera(W / 2 + 60 * t / dur, H / 2, 1 + 0.06 * t / dur);
  s.still("water", 0, g => g.begin().rect(-300, -300, W + 600, H + 600)
    .fill({ from: [0, 0], to: [0, H], stops: [[0, "#2d8aa3"], [1, "#0b2c44"]] }));
  s.live(1, g => diver(g, swim(t)));
});
```

- `t` is seconds into the shot, `dur` its length. The frame is `W` x `H` (1920 x 1080, or 1080 x 1920 for a Short), y down. Angles are radians unless said otherwise. A point is always `[x, y]`: joints, `toScene`, `at(lon, lat)`, `line()`.
- `say("coin")` is the second that word is spoken; `say("it", 2)` its second time. **Put every action on a word.** It fails with the shot's words if the word isn't in the line.
- **A frame depends on `t` only.** Nothing kept between frames, no `Math.random()` (use `rng(seed)`), no clock. Set up things that don't change (`body()`, `floating()`, seeded layouts) above `shot(...)`.

### The stage `s`, back to front

- `s.camera(x, y, zoom, rot)` first: the point in the middle of the frame. Layers at depth 1 move and grow fully with it. Depth 0 stays put but still grows a third as much as the zoom; for something that must fit another layer (a view through a telescope), use the same depth for both.
- `s.still(name, depth, g => {...}, { x, y, scale, rot, opacity, blur, blend, box, ends })`: art that never changes (rock, a ship, a town). Drawn once per name in a shot (names in other shots are separate), so it can hold thousands of shapes. No `t` inside; no `g.inside()` in one of more than 120 shapes (a rock or roof function from the cast that uses it counts each time you call it). `ends: true` says it is meant to stop inside the frame, so the edge check leaves it alone.
- `s.live(depth, g => {...}, { opacity, blur, blend })`: art that moves. Up to about 1,500 shapes a frame.
- `s.dark(color, strength, [{ x, y, r, color, strength, depth, beam: { angle, spread }, haze }])`: night or deep water over everything drawn so far, with lamps cutting through it. For a lamp somebody holds, use the joint: `J.toScene(J.nearArm.holdAt)`. Draw a character's rim light or anything that glows after it.
- `blend`: "screen" for light, "multiply" for shade.

### The pen `g`

- Paths: `g.begin()` then `M(x,y) L(x,y) Q(cx,cy,x,y) C(...) Z()`, or `rect(x,y,w,h,r)`, `ellipse(x,y,rx,ry,rot)`, `arc(x,y,rx,ry,a,b)`, `poly(points, close)`, `curve(points, close)` (smooth through the points: the best way to draw living shapes).
- `g.fill(ink, alpha)`, `g.stroke(ink, width, alpha)`, `g.body(ink, line, width)` (a fill with an outline round it).
- `g.merge(ink, line, width, [() => g.ellipse(...), () => g.curve(...)])`: several shapes as ONE body, no line where they meet.
- An ink is "#rrggbb", or `{ from: [x,y], to: [x,y], stops: [[0, "#aabbcc", alpha], [1, "#..."]] }`, or `{ at: [x,y], r, stops }`.
- `g.at(x, y, rot, () => {...}, sx, sy)` draws moved, turned and scaled (`sy` is `sx` when left out, so a mirror image is `-1, 1`). `g.inside(() => {...})` keeps what follows inside the current path (shade, patterns).
- Colours: `tone(hex)` gives [base, shade, light] (pale cloth goes grey: `tone("#efe6d2", 0.18)`); `mix(a, b, 0-1)`, `lighter(c, k)`, `darker(c, k)`; `INK` is the default line.

### Time and movement

- `keys(t, [[0, 10], [say("turns"), 10], [say("turns") + .6, 80, "out"]])`: a value over time. Eases: linear, in, out, inOut, back, bounce.
- `wander(t, seed)`: -1 to 1, slow and never repeating: breath, sway, drift. `smooth(a, b, v)`, `clamp(v, a, b)`, `mixN(a, b, k)`, `turn(x, y, angle)`.
- `swarm(t, { n, box: [x,y,w,h], vx, vy, sway, rate, size: [min,max], seed }, (x, y, size, life, i) => ...)`: bubbles, rain, snow, sparks, leaves, a shoal. `bubble(g, x, y, r)`.
- `scatter(n, seed, (random, i) => ...)`: the same tufts, stones or cracks every frame. `blob(x, y, rx, ry, seed, rough, n)`: points of an uneven shape for `curve`.

### Limbs and creatures

- `limb([[x,y], ...], { from, to, curl, curlLength, wrap: { x, y, r, a0, a1 }, wave, phase, waves, pinned, grow, taper })`: a tentacle, tail, trunk, neck or rope through points; it curls at the tip, wraps round a thing, grows out, and a wave runs down it (`phase: t * 2`). `from` / `to` are half-widths.
- `trail(x, y, { length, angle, curl, wave, phase, from, to })` hangs from a root: `angle` in radians (0 points right, `Math.PI / 2` straight down), `curl` how many radians it has turned by the tip (0.3 to 1 for cloth; past 3 it rolls into a lump), `wave` radians of sway (0.1 to 0.4). `reach(x0, y0, x1, y1, { bow, wave, phase, from, to })` ends exactly on a point.
- Draw them with `drawTube(g, ribs(points), tone("#c4472f"), { line: 4, open })`: `line` is the outline's WIDTH (its colour is INK), `open` leaves the far end flat. `along(points, u, side)` is a spot on one, as `{ x, y, w, angle }` and not `[x, y]` (for suckers, stripes, a held thing). To grow limbs out of a body without seams: tubes first, `g.merge` the body over their roots.
- `bend(ax, ay, tx, ty, len1, len2, dir)` is an elbow or knee: `{ j: middle joint, b: end }`; for a limb reaching right, `dir` -1 puts the joint below the line, 1 above it. `tube(a, j, b, w0, w1, w2, bulge)` is a two-bone limb for `drawTube`; `tubePath(g, tube(...)).fill(color)` is the same limb flat, without an outline.
- `eye(g, x, y, r, { look: [-1..1, -1..1], lid: 0-1, skin, iris, pupil, white, size, tall, shape: "round" | "slit" | "bar" })`: the pupil always stays inside.
- `spline(points, n)`: even points along a smooth line, for something travelling a path.

### People

- `body({ x, y, scale, facing, mood, does: [{ do: "walk", to: 900, atMs: 0 }, { do: "point", at: "up", atMs: 2000 }] })` returns `at(t)`, the joints of a person 520 px tall at scale 1 whose feet are on `y`. `facing` is "left" or "right". `to` (walk, run, jump) is a scene x. `near` / `far` hold a hand on a scene point over time, whatever the body does (`t => [x, y]`, null to let go): an oar while seated, a rope, a telescope, the side of a boat it pushes. At scale 1 a hand reaches about 170 px from its shoulder; standing hips are 268 px above `y`, sitting hips 152 (put the seat there). They can: stand walk run jump kneel sit lie fall get-up pick-up put-down hold-out hold-up point wave talk listen think shrug cheer recoil cry laugh read drink eat call dig push bow look (`at`: ahead, up, down, back, viewer). Moods: calm happy sad afraid angry surprised curious tired determined.
- `floating({ x, y, scale, facing, tilt, kick, rate, near, far, mood })`: the same person swimming, drifting or falling. (x, y) is the hips; x, y, tilt (degrees) and kick (0-1) can be functions of t; `near` / `far` as above.
- `J = at(t)` has `hip neck head headRoll lean`, `nearArm` / `farArm { shoulder, elbow, hand, angle, holdAt }`, `nearLeg` / `farLeg { hip, knee, ankle, footAngle }`, `face { yaw, gx, gy, open, smile, blink, brow, worry }` (`yaw` degrees the head is turned: 0 at us, 90 in profile; `gx`, `gy` where the eyes look, -1 to 1, ahead and down; `blink` 0 open, 1 shut; `open` 0-1 the mouth; `smile` -1 down to 1; `brow` up 1, down -0.5; `worry` 1 inner ends of the brows up, -1 a frown). **It draws nothing: you draw the character on the joints**, far limbs first, inside `J.draw(g, () => {...})`. Limbs: `drawTube(g, tube(a.shoulder, a.elbow, a.hand, 19, 15, 11, .1), suit)`. Inside `J.draw` everything is in the body's own px: the feet are y 0, up is negative, it faces right (turning is done for you), and the joints are at their own numbers; `head` is the middle of a head about 46 px in radius. `J.toScene(point)` gives a joint's place in the scene, `J.toLocal(point)` a scene point inside `J.draw`. Where the person is now: `J.toScene(J.hip)`.

### Water

- `sea({ y, height, length, speed, seed })`: a rolling sea from the side. `.line(t, x0, x1)` is the surface as points: `g.begin().poly([...w.line(t, -200, W + 200), [W + 200, H + 200], [-200, H + 200]], true)`. `.at(x, t)` is `{ y, angle }` there: put a boat on it with `g.at(x, y, angle, ...)`, and draw a nearer sea over its hull.

### Light, smoke, maps

- `glow(g, x, y, r, color, alpha)`: soft light (don't stretch a big one with `g.at`: its edge shows). `cloud(g, x, y, { r, age: 0-1, color, light, alpha, t, seed, angle, jet, puffs })`: smoke, ink, dust, steam, a rain cloud. Never draw those as outlined circles. It is one soft mass: for a sky of clouds, draw flat overlapping shapes (`blob`, long ellipses, two tones) in stills at different depths.
- `worldMap({ center: [lon, lat], span: degrees across, x, y, width })` has `at(lon, lat)`, `land(g)`, `country(g, "Italy")` (then `.body(...)`), `route([lon,lat], [lon,lat], part)` (points for `poly`). (x, y) is where `center` lands. Use it for every real map; never draw a coast from memory. Islands smaller than about 200 km are not in it: mark one yourself at `at(lon, lat)` with a small `blob`, big enough to see.

## What good looks like

- **A storybook documentary**: confident dark outlines on what matters, two or three tones per form, one clear light, a palette of 5 or 6 colours for the whole film, rich settings. Soft pale layers far away, dark shapes close to the camera.
- **Three depths in every shot**: something near, the subject, something far; a slow camera so they slide past each other.
- **Different framing every shot**: wide, medium, close on a face, a hand, an eye; from above, from behind. Never the same view twice in a row. The subject is big: it fills at least a third of the frame, except in one or two wides.
- **Acting**: a small move the other way first, then the action, then it settles. Eyes go before the head, the head before the body. Two things never move in step. Nothing slides or only bobs.
- **One thing happens per shot**, with at most one camera move. Two actions are two shots.
- **Feelings are something to see.** Don't direct "she is afraid": say where she looks, how she breathes, what her hands do, and one small change in the face.
- **News needs a beat.** After a line that changes things, hold: the face first, the reaction a moment late. Whoever is listening has something to do meanwhile.
- **Keep sides.** Somebody on the left stays on the left while a scene lasts, and someone travelling right keeps travelling right.
- **The picture tells the line**: what the narrator says is what happens, on that word. If the line is an idea, draw the thing it is about.
- **No text in the drawing** (letters are not available): titles and captions go on top in the editor. Keep the lowest fifth calm for captions; in a Short also the top tenth.
- **Tall frames**: stack the depth (sky, subject, ground), stay close, let things rise and fall. Plain water, sand or floor under the subject takes a fifth of the frame at most: bring the subject down and make it bigger, or put something in front (a wave crest, rocks, grass, a rail).
- **Spray, foam and dust** are many small drops and streaks of different sizes that fly one way, never a few big round dots.

## What goes wrong

Look for these on the sheet, in this order:

1. Magenta or a straight edge at the side: the background ends inside the frame. Draw it 300 px past every side, more under a moving camera.
2. Floating parts: a hand not on the thing it holds, feet off the ground, a head beside its neck. Place things from joints (`holdAt`, `toScene`), never by eye.
3. A line across a joint (limb over body): use `g.merge`, or draw the root under the body.
4. Too dark to read: keep the subject two steps lighter or darker than what is behind it, light it, keep `s.dark` under 0.85.
5. A checked "frozen" stretch or "jump": give it breath, or spread the change over 0.3 s.
6. The character looks different between shots: draw it from `cast`, never again in a shot.
7. A tiny subject in a big empty place: go closer.
8. Cut off: a head through the top of the frame, a ship half out of the side, a body that ends in mid-air above the bottom edge.
9. Something left over: a piece still floating after the thing it belonged to has broken up or gone; a person facing away from what they are doing.

The checks find errors, frozen stretches, jumps and bare edges. They cannot see any of the above: only you can, on the sheet.
