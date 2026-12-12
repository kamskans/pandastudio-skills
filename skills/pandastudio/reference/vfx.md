# VFX that follow a person (PandaStudio 2.1.94+)

The editor's VFX section, for agents. An effect (or any layer) follows one
person in the video: it rides a body part, grows and shrinks with the
person's size on screen, and is drawn behind and / or in front of them.

## How it works

- **People tracking.** Each source file is tracked once on this computer
  (MediaPipe pose, 33 body points per person, every 66 ms; about 0.2 to 0.4 s
  per second of video) and cached per file. `vfx.add` and `vfx.follow` start
  it when needed (their job reports "Tracking people"). People keep one id
  through a clip; after a hard cut to another shot the same person can get a
  new id.
- **The follow.** The chosen body part's path over the layer's span is baked
  onto the layer (`follow`: clip, person, anchor, offset, samples). Preview,
  `project.render-frame` and export place it through the same source-to-frame
  mapping as the video, so a zoom, reframe, crop or layout change made later
  carries it along. Where the person is not seen, it fades.
- **Behind / in front.** Effects drawn behind need the person cut out. A clip
  with a baked matte (or a removed background) gives clean edges; without one,
  aura and outline fall back to a soft glow.

## Presets

`vfx.add --preset=<id>` adds a ready-made social graphic that rides the
person: a native element (the same one `project.add-motion-element` makes)
with good defaults, laid out in a box sized in body heights on its own body
part (`follow.frame`), at its own spot beside it (`follow.offset`), drawn
behind the person where it suits (titles behind, rings around). Fill it in:
`--text` (headline / title / prompt / first line), `--items` (the list: steps,
pills, words, comments, messages, notifications, rows, code lines),
`--images` (photo slots; omit = the shot itself in each card), `--logo`,
`--avatar`. Everything else (colours, fonts, timing) is the element's own:
change it after with `project.update-motion-element`. `vfx.list` returns the
full catalogue (id, category, what it does, element type, body part, box,
what to fill in).

| category | presets |
|---|---|
| titles | gold-serif-behind, outline-behind, brush-glow, italic-whip, script-condensed, counter-geometric, editorial-poster, split-blocks, caption-key-word, orbit-pills, word-cloud, gradient-word, title-reveal, title-sweep, title-push-3d, glow-pill |
| steps | step-sequence, steps-list, stacked-list, connected-steps, number-counter, words-wheel, list-drum, dynamic-list |
| photos | carousel, media-orbit, card-rail, card-fan, scatter-cards, image-trail, flicker |
| stacks | stacking-cards, unstacking-cards, tumble, toss |
| walls | grid-3d, tiled-gallery, card-corridor, curved-wall, tag-wall |
| flythrough | dive, media-tunnel, spawn-cards |
| type | prompt-typewriter, typewriter-frame, glow-typewriter, sliced-roll, split-clones, kinetic-land, cursor-select, perspective-type, cascading-ticker, scatter-marquee, wave-marquee |
| social | comment-card, comment-thread, social-post, bubble-thread, notice-stack, ai-chat, ask-anything, code-window, release-notes |
| logo | logo-ending |

Recipes:

- A hook title behind her as she walks in:
  `vfx.add --preset=gold-serif-behind --text="Most editors never finish" --atMs=0 --durationMs=3000`
- A how-to stepper at his waist:
  `vfx.add --preset=step-sequence --text="Plan your first hook" --atMs=4000`
- Her photos orbiting her: `vfx.add --preset=carousel --images='["/abs/1.jpg","/abs/2.jpg","/abs/3.jpg"]'`
- A comment as proof beside him: `vfx.add --preset=comment-card --text="This saved my channel"`
- A different size: `--box='{"w":2,"h":0.6}'` (body heights), or scale the
  whole graphic with the element's Size: `project.update-motion-element
  --elementId=el-3 --style='{"size":"s"}'` (xs 0.6, s 0.75, m 1, l 1.25, xl 1.55;
  bigger only where the frame has room: a preset box always keeps 6% of the
  frame's width clear at each side, so on 9:16 the default already fills it).

## Effects

| effect | look | drawn | default anchor |
|---|---|---|---|
| aura | soft glow hugging the outline | behind | body |
| outline | neon rim running through colours | behind | body |
| fire | flames rising off the body | both | body |
| lightning | arcs crackling around the body | both | body |
| sparkles | glitter trailing the movement | front | body |
| halo | glowing ring above the head | both | aboveHead |
| orb | orb with satellites at the chest | front | chest |
| spotlight | stage light, the rest dimmed | behind | body |
| nameTag | name label above the head (`text`, `subtitle`) | front | aboveHead |
| shockwave | rings bursting out (an entrance, a beat) | behind | body |
| hearts | hearts floating up by the head | front | head |
| speedLines | streaks while moving fast | behind | body |

Content: `color`, `color2`, `intensity` 0..2, `size` 0.3..3, `amount` 0..2, `steady` (aura only: the glow holds still instead of breathing; with `amount` 0 it is a clean rim light with no motes, PandaStudio 2.1.101 and later).

Anchors: head, face, aboveHead, chest, waist, leftHand, rightHand (the
person's own hands: their left hand is on the picture's right), feet, body.

## Recipes

- A name tag that follows the guest for 5 s:
  `vfx.add --effect=nameTag --text="Dana Ruiz" --subtitle="Founder" --atMs=2000 --durationMs=5000`
- Fire on the person on the right:
  `vfx.add --effect=fire --point='{"x":75,"y":50}' --atMs=8000`
- An emoji overlay that rides her hand:
  `vfx.follow --layerType=overlay --layerId=<id> --anchor=rightHand`
- Follow until 12 s, then hold: `vfx.set-follow --layerId=<id> --untilMs=12000`
- Blend a sticker in: `vfx.set-look --layerId=<id> --matchColour=true --motionBlur=auto --grain=0.15`

## Camera lock

`vfx.lock-camera` turns a person's body path into the clip's reframe track
(source "person"): steady (smooth, a small dead band) or locked (glued),
strength (how far it moves toward them), zoom (punch-in over the widest crop).
It works for a 9:16 cut of a landscape shot and, with zoom above 1, on a
landscape project. It replaces `project.auto-reframe`'s track on that clip and
vice versa. Effects that follow the person stay on them because they ride the
same mapping.

## Caveats

- The follow is baked for the span it was planned on: after moving or
  lengthening the layer, run `vfx.follow` again.
- A layer that follows someone is not also pinned to motion
  (`project.pin-to-motion`); following replaces a pin.
- Tracking needs the person reasonably visible (a head and shoulders or more).
  Tiny or heavily blurred people may not be found.
