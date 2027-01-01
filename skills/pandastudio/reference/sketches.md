# 2D character sketches

Cartoon characters drawn in code, talking with lip-synced speech, rendered to a 1920x1080 video that lands
in the editor. Verbs: `sketch.starters`, `sketch.character`, `sketch.list`, `sketch.options`,
`sketch.script`, `sketch.render`, `sketch.say`. PandaStudio 2.1.90 and later.

Adapted from the open-source [2d-character-sketch](https://github.com/yenceesanjeev/2d-character-sketch)
skill by yenceesanjeev (MIT). The drawing, the file formats and the direction notes below are theirs;
voices, lip sync, rendering and the editor hand-off are PandaStudio's.

## Voices and lip sync in PandaStudio

| Voice | What it is | When |
| --- | --- | --- |
| `kokoro:<id>` | On-device Kokoro, English, free | The default. Every starter has its own; a character without one gets a different Kokoro voice per render (`voice.assigned` in the result: save it with `sketch.character` to keep it). |
| `yourvoice:<id>` | The user's own cloned voice (Zonos3), on this computer, 44 languages | When the user wants to voice a character themselves. Set `"language"` at the top of the sketch for another language. |
| `elevenlabs:<id>` | The user's ElevenLabs account (cloud, billed by them) | Only when the user asks for it. `voice.cloudCharacters` in the result counts what was sent. |
| `none` | Silent, captioned | Checking staging fast. |
| `"audio": "/abs/path.wav"` on a line | The user's own recording | Real voices. |

Takes are kept in the library under a hash of voice, words and speed, so rendering again reuses them and
an unchanged line is never made (or paid for) twice.

Mouths: each line is timed against its recording by the on-device speech model (the same alignment as
narration captions), and each word's phonemes (English G2P) become one of nine mouth shapes; the
recording's loudness closes the mouth in silences. `lipSync` in the result:

| Field | Meaning |
| --- | --- |
| `phonemes` | Lines with mouths from phonemes on timed words. The goal. |
| `letters` | Timed words, shapes from spelling (non-English lines). Fine. |
| `loudness` | No word timing (no speech model installed): mouths follow the volume. Fine for a draft; for a finished video have the user download a transcription model (`system.download-whisper-model`) and render again (takes are re-timed for free). |
| `guessed` | No recording: shapes from syllables. |
| `flagged` | Lines whose mouth is shut while the voice is loud or open in silence. Tell the user to watch them. |
| `notReady` | A full render with rough lip sync. Do not call the video finished. |

`listen` names generated takes that run long for their words or hold unexplained silences (a voice that
repeated words). You cannot hear: tell the user which lines to play.

## What a render returns

`videoPath` (1920x1080, 24 fps; a draft is 960x540), `contactSheet` (one picture per line: LOOK at it
before showing the video; a long sketch also gets `contactSheets`, pages with every line), `subtitles` (.srt), `planPath` (frame plan: `lines[].startFrame`/`endFrame`,
`cuts[].from`/`to`, 24 a second: use it to find a moment the user names by time code), and unless it was a
draft or `into: "none"`, `projectId` + `clipId` + `transcript`: a new project whose transcript is the spoken
words, so captions (`caption.toggle`), recipes and edit-by-word work at once. `projectId` on the call adds
the video to that project as a clip instead (`atMs` to insert it).

## Before you call a sketch finished

1. Render again after your last edit (a full render, not a draft).
2. Lip sync: `notReady` false, no `flagged` lines.
3. `listen` empty, or passed on to the user.
4. Faces on the contact sheet: would a person hold this for the whole line? Wide eyes, winks, laughs held
   through a line are faults.
5. Frame edges: in each medium and close, another person's face is fully in or fully out.
6. Mouths in view: no arm, prop or caption covers a speaking mouth.
7. Small screen: shrink the contact sheet to phone width; acting you cannot read belongs in a closer shot.
8. Sound: every sound placed, and say you cannot hear the mix.

---

# Characters: Building a character

A character is one small JSON object, saved in the workspace's cast with `sketch.character`. The tool fills in anything you leave out, so the shortest valid file is `{ "id": "sam" }`. That draws a plain stand-in.

### Example

```json
{
  "id": "mira",
  "name": "Mira",
  "description": "Mustard cardigan over a white tee, long dark hair, round steel glasses.",
  "skin": "#c98f63",
  "hair": "#2a1f24",
  "style": "long",
  "glasses": "steel",
  "top": "#d3a23a",
  "front": "open",
  "inner": "#f3efe6",
  "sleeve": 0.9,
  "legs": "#3e4a66",
  "shoe": "#f1ebdf",
  "resting": "happy"
}
```

### Fields

Colours are six-digit hex, like `#7d8449`. Each fill has an edge colour named `<field>Shade` (for example `topShade`). Leave the shades out and the tool uses a darker tone of the fill.

| Field | What it sets | Values (default) |
| --- | --- | --- |
| `id` | The name used in sketch files and file names | lowercase letters, digits, dashes |
| `name` | The name shown on sheets and captions | any text (the id) |
| `description` | One line on the sheet, for people | any text |
| `skin` | Skin colour | hex (`#d0976a`) |
| `hair` | Hair and eyebrow colour | hex (`#2b2024`) |
| `style` | Hair shape. `sketch.options --kind=hair --id=<id>` draws every one on a character from three angles. | `swept`, `part`, `unkempt`, `short`, `fluffy`, `long`, `bun`, `bald`, and a first batch added 2026-11-12 that the user has not yet reviewed: `afro`, `receding`, `bangs`, `bob`, `lob`, `ponytail`, `spiky`, `pigtails`, `buns`, `flattop`, `mohawk`, `stubble` (a recently shaved head: close dots of new hair), `balding` (a bare crown with hair round the sides), `curtains` (`short`) |
| `strand` | Thin highlight lines in the hair. Only `swept`, `part` and `unkempt` draw them. | hex (a lighter tone of `hair`) |
| `temple` | A few grey streaks at the sideburn | hex (none) |
| `head` | Head half-width and half-height | two numbers from 40 to 70 (`[49, 60]`) |
| `glasses` | Glasses | `rimless`, `thick`, `steel` (none) |
| `beard` | Facial hair, in the hair colour. `full` covers the lower face and leaves a patch of skin round the mouth so the mouth still reads. `stubble` is the same area in close dots. `goatee` is the chin only. | `full`, `goatee`, `stubble` (none) |
| `moustache` | A moustache, with or without a beard | `true` (off) |
| `hat` | Headwear over the hair. A `cap` has its peak on the side they face. | `beanie`, `cap` (none) |
| `hatColour` | The hat's colour | hex (`#4a5a6a`) |
| `height` | How tall they are. The whole figure is drawn larger or smaller with its feet on the same floor. People sitting at the `table` are all drawn the same size. | 0.8 (short) to 1.2 (tall) (`1`) |
| `tiredEyes` | A small line under each eye | `true` (off) |
| `top` | Main clothing colour | hex (`#6d7c8b`) |
| `front` | What the top is | `tee`, `shirt`, `open`, `hoodie` (`tee`) |
| `inner` | What shows under an `open` top | hex (`#f1f2ee`) |
| `mark` | A small print on the inner tee of an `open` top | hex (none) |
| `checks` | A check pattern on a `shirt` | `true` (off) |
| `lanyard` | An ID badge on a `shirt` | `true` (off) |
| `headphones` | Headphones round the neck | `true` (off) |
| `sleeve` | How far the sleeve runs down the arm | 0.2 (short) to 1 (wrist) (`0.92`) |
| `waist` | Body width | 44 to 66 (`54`) |
| `paunch` | A slight belly | 0 to 8 (`0`) |
| `legs` | Trouser colour | hex (`#4a4f5c`) |
| `shoe` | Shoe colour | hex (`#3a332f`) |
| `resting` | The face they wear when nothing else is directed | any expression (`neutral`) |
| `holds` | Something always in their hand, set separately for standing and seated. For something held in one scene only, use `holding` in the sketch instead. | `{ "standing": "mug" }`, `{ "seated": "pen" }` or both keys. Things: `phone`, `mug`, `pen`, `book`, `clipboard`, `mic`, `cup`, `glass`, `bottle`, `tablet`, `folder`, `sandwich`, `apple`, `pizza`, `gift`, `flowers`, `remote`, `keys`, `card`, `trophy`, `sign` |
| `voice` | Their voice. Default: a different on-device Kokoro voice per character. | `kokoro:bm_george` (on this computer, English; `sketch.list` lists all 16), `yourvoice:<id>` (the user's own cloned voice from `voice.list`, 44 languages), `elevenlabs:<voice id>` (the user's ElevenLabs account, paid: only when they ask), `none` |

`front` in practice: `tee` is a plain top. `shirt` adds a button line. `open` is a jacket, cardigan or overshirt over an inner tee. `hoodie` adds a hood, pocket and drawstrings. Every top ends at the hip, so a long coat comes out as a jacket.

A character who `holds` something keeps it in the gesturing hand in every pose. So `offer` holds the phone up, which reads well, and the `phone` and `sip` poses are for characters who do not already hold that prop.

### The starters

`sketch.starters` lists twelve ready characters, each with its own voice: Zoe (afro), Mei (bob, glasses), Lena (long with a fringe), Nora (shoulder length), Tess (ponytail), Kofi (flat top), Raj (stubble), Walt (balding, grey, glasses), Theo (centre part), Kai (spiky, headphones), Pippa (pigtails) and Omar (receding, greying). Its `picture` shows them in a row; `copy` puts them in the cast and never overwrites a character already there. They are examples of telling people apart by outline first: different hair shape, then height and build, then facial hair, then top colour. Their heights run from 0.88 to 1.12. `sketch.options --kind=face --id=<id>` draws every beard, moustache and hat on a character, the way `--kind=hair` does for hair.

### The look, and why

Everything is drawn by code, so the design is kept to what code draws well. Earlier attempts at illustrator-style detail failed. These are the rules that worked:

- **Head:** an egg that narrows to the chin, not a ball.
- **Eyes:** two dark dots, the same on everyone. Lids and brows carry the expression.
- **Nose:** one small button. **Mouth:** a line, or one of nine speech shapes.
- **Body:** slim, with noodle arms that bend as one curve and mitten hands.
- **Colour:** flat fills, each edged in a darker tone of itself. No black outlines.
- **Hair:** one smooth shape with a fringe. Volume comes from the silhouette, not from curls.

Looks that were tried and rejected, so do not steer back to them: detailed outlined cutouts ("too robotic"), white eyes that touch, round heads with wide bodies ("too chubby"), rings of curls, dark collar shapes at the neck, and long hair drawn as one block under the chin ("it looks like a beard"). Long hair now falls in two locks beside the jaw and leaves the neck clear.

### Making characters different from each other

Only a few things vary, so choose them on purpose:

1. **Silhouette first.** Hair style is the strongest signal. Give each character in a sketch a different one.
2. **One strong top colour each**, far apart from the others: one warm, one cool, one dark. Keep trousers and shoes quiet.
3. **One accessory at most:** glasses, headphones, a lanyard, or a held mug.
4. **Body:** the range is narrow on purpose. `waist` 50 is slim and 60 is broad, and `paunch` adds a slight belly. An `open` top hides most of both, so use `tee`, `shirt` or `hoodie` on a character who should look heavy. Nobody can be drawn very large.
5. **Resting face** is personality: `serene`, `skeptical`, `tired`, `defiant`, `happy`.
6. **Skin and hair** need clear contrast with each other and with the top, or the head merges into the body.

### Checklist for the sheet

Open the `sheet` PNG `sketch.character` returns and check each of these. They all caught real faults.

- **Top silhouette.** Does the hair read as hair in all four turns? Lumps on top can read as a crown, and a bun has been read as a turban. Shrink the sheet to the size of a face in a wide shot and name what you see; if it is not plainly hair, pick another style.
- **Hair covers the head's edge.** No skin-coloured sliver between hair and background.
- **Nothing dark under the chin.** Hair, a hood or a dark inner top directly below the jaw can read as a beard. The neck should show.
- **Side view.** The far ear should be hidden, and glasses should still sit on the nose.
- **Resting face.** The turnaround, the large head and the cast picture all wear it. Does it match the personality you were asked for?
- **Colour.** Can you tell the top from the skin and the hair at thumbnail size? Is the inner tee visible on an `open` top?
- **Resting face.** `happy` draws the eyes as closed arcs and `smug`, `bored` and `tired` half close them. As a resting face these made a character look asleep when speaking to the camera. Prefer `neutral` or `serene` at rest unless the half-closed look is the character.
- **Expressions.** Scan the grid. Brows are drawn in the hair colour, so very pale hair on pale skin loses them.
- **Weight.** If the figure looks heavier than intended, lower `waist` or `paunch` by a little.
- **Cast.** In the picture `sketch.list --cast=true` draws, cover the faces. Can you still tell who is who?

### What a file cannot change

Hair styles, expressions, poses, hands and props are shared tables in the drawing code (electron/sketch/vendor/cutout-draw.mjs in PandaStudio), so a new hair style, pose or prop needs an app update: tell the user the nearest thing that exists.

---

# Preparing the script

Do this before rendering anything. There are two starting points. An **idea** has to become words first. A **script** already has its words and needs direction: who, where, how fast, and where the silences go.

Either way the user approves a script they can read, never JSON. Show it in this shape, which is what `sketch.script` returns as `text`:

```
Tea
set: home · cast: mira, theo · tone: dry, underplayed · pace: normal · captions: bar (auto)
about 14.8 s · 4 shot(s) · 4 line(s) · 23 words

1. WIDE   0.0–8.0 s
     MIRA (happy, offer): I made you tea. It took four minutes and all of my patience.
     THEO (skeptical): This is coffee.
2. CLOSE on mira   8.0–10.7 s
     MIRA (smug): It identifies as tea.   [Theo: bored]
3. MEDIUM on theo   10.7–12.4 s   slow push in
     Theo, silent at 0.2 s: sideeye, looks at camera
       … hold 1.4 s
```

### From an idea

1. **Ask only what you cannot guess, in one message, three questions at most.** Useful ones: how long (default 30 seconds), who is in it (default two people), and the tone. If the idea already answers these, ask nothing and say what you assumed.
2. **Write one sentence that says what is funny or interesting**, for example "She insists the coffee is tea and he gives in." If you cannot write that sentence, the idea is not ready. Say so and offer two ways to sharpen it.
3. **Draft the script in the readable shape above**, in the chat. Follow the structure below and stay inside the word budget.
4. **Ask for feedback with one pointed question**, not "what do you think?". Ask about the weakest part: "The ending is the soft spot. Should Theo give in, or walk out?"
5. **Revise and show the whole script again.** Repeat until the user says it is good. Do not build characters or render before that.
6. Write the sketch file, then follow the sketch workflow in `SKILL.md`.

### Structure for a short sketch

| Part | Job | Share of the time |
| --- | --- | --- |
| Setup | Who and where, and one normal thing | first quarter |
| Turn | The odd thing arrives | one line |
| Escalation | The odd thing is defended or gets worse, one step at a time | the middle half |
| Punchline | The biggest version, said plainly | one line, then a silent reaction |
| Button | A last small beat after the laugh. Optional. | 2 to 3 seconds |

- One idea per sketch. A second joke belongs in a second sketch.
- Two people is easiest: one drives, one reacts. The reactor's silences carry as much as the lines.
- Lines of 15 words or fewer. Say them aloud in your head; cut any word that can go.
- Put the word that matters last in its line: "This is coffee", not "Coffee is what this is".
- A list is funnier as three items that get shorter each time. This was used in the sitcom script and has not been reviewed by a viewer.
- The characters can walk in and out, gesture, hold any of twenty-one things and share a handshake or a high five, but they cannot pick things up, sit down mid-scene or touch otherwise (see Limits in `SKILL.md`). Write jokes that live in words, faces and those moves.

### Word budget

Speech runs at about two and a half words a second, and a sketch needs silence too.

| Length | Spoken words | Shots | Lines |
| --- | --- | --- | --- |
| 15 s | 25 to 30 | 3 to 4 | 3 to 5 |
| 30 s | 50 to 60 | 5 to 8 | 6 to 10 |
| 60 s | 110 to 125 | 9 to 14 | 12 to 20 |
| 2 min | 220 to 240 | 18 to 28 | 25 to 38 |
| 5 min | 540 to 600 | 45 to 70 | 65 to 90 |
| 8 to 10 min | 930 to 1,150 | 85 to 145 | 120 to 165 |

That is for the `normal` pace. The silence after every line counts: a measured 1,274 words in 183 lines ran 12:27 at `slow` pace. For `slow`, write about a tenth fewer words.

### A long sketch (2 to 10 minutes, PandaStudio 2.1.112+)

It is an episode, not a stretched joke. One joke in one room dies after a minute.

- **Outline first**, one line per scene, and get the user's OK before writing lines: what each person wants, what changes. A scene that changes nothing is cut.
- **A new scene every 40 to 70 seconds** (`scenes`, in a different room where the story allows): 2 to 3 scenes for 2 minutes, 5 to 7 for 5, 9 to 13 for 8 to 10. A title card can carry a jump in time.
- **Two threads from 5 minutes on**: the main problem gets worse each time we see it, a small second one runs under it, and they meet near the end. Bring an early line back at the end; that is the laugh a long one earns.
- **Two to four people**, never everyone in every scene. New pairings keep it fresh.
- **Vary the shots**: no framing twice in a row on the same person, a silent reaction every 5 or 6 lines, and reactions and gestures spread over the whole film, not the same three.
- **Draft it first.** A full render draws every frame: at 10 minutes that is 14,400. The result's `contactSheets` are pages with every line (24 to a page); look at ALL of them. `contactSheet` alone is a sample.
- Past ten minutes, make two episodes.

### From a script

The words are the user's. **Do not rewrite them.** When they say "you pick" about the cast or anything else, pick, say what you picked in your first message, and carry on; do not wait. Fix spelling, because a speech engine reads a typo aloud exactly as written ("Aright", "beleive"), and say which words you fixed. Split a long speech into separate lines at its sentence breaks. Keep a written pause such as a leading "..." in the text and also give the line before it a `pause`, since voices differ in how much silence they add for it. If a line is too long for one shot or cannot be staged, say which and suggest a change, but keep their version until they agree.

Fill in everything else, and say what you chose:

| You fill in | How to choose |
| --- | --- |
| `cast` | One character per speaker, left to right in the order they first speak in the whole script, and on the same sides in every scene. List the ones that still need building. |
| `set` | The room the script names, or the nearest built-in one. `plain` when place does not matter. Anything else needs a backdrop you draw. A script that moves between places becomes `scenes`, one per place, in the same file. |
| Sounds | Every sound the script names (a laugh track, typing, a door) becomes a `sound` on that line or shot. Say where each file will come from before building. See Sound in [sketch.md](sketch.md#sound). |
| Delivery cues | Only for `elevenlabs:` voices: one short bracketed cue at the start of a line (`[dry, unimpressed] This is coffee.`), from the line's face and the tone. The on-device voices skip it. A cue describes how the line sounds, never what the picture does. |
| `tone` | A few words in the user's terms: "dry, underplayed", "warm", "frantic". The tool only records it. You use it to choose everything below. |
| `pace` | `quick`, `normal` or `slow`. Sets the silence after each line and at the end of each shot where you write none. |
| Shots | Start `wide`. Cut closer when something changes. See "Directing well" in [sketch.md](sketch.md). |
| `face`, `pose`, `do` | One per line, from the vocabulary in [sketch.md](sketch.md). A stage direction in the script ("sighs", "to herself") becomes the nearest face, pose or look. Choose the smaller face when two would fit: "pauses, looks up" is `skeptical` with `look: up`, not `surprised`. |
| A direction the tool cannot do | "Camera slides over", "walks in", "hands her the phone". Tell the user before building what they get instead: a hard cut, a slow push in, a held prop. |
| `pause` | Write one only where the default is wrong. See below. |
| Silent shots | Add a `close` on the listener after the punchline, `hold` about 1.2. |
| `captions` | Leave on `auto` unless the user asked for captions. For a clip meant for a phone feed, suggest `pop`. |

Then call `sketch.script --sketch=<json>`, check the length against what was asked, and show that output with a short list of the choices you made. It works before the characters are built.

### Tone to settings

| Tone | Pace | Faces and poses | Pauses |
| --- | --- | --- | --- |
| Dry, deadpan | `slow` | Small: `neutral`, `skeptical`, `sideeye`, `bored`. Few poses. | Long before and after the punchline (0.8 to 1.2) |
| Warm, gentle | `normal` | `happy`, `sheepish`, `offer`, `nod` | Default |
| Frantic, farce | `quick` | Big and changing: `shocked`, `angry`, `shrug`, `point` | Nearly none, then one long one |
| Awkward | `slow` | `worried`, `sheepish`, `look: down` | After almost every line |
| Explainer | `normal` | `thinking`, `offer`, `point`; look at `camera` | Short, after each idea |

### Pauses

| Where | `pause` or `hold` |
| --- | --- |
| Ordinary back and forth | Leave it out: 0.35 at `normal` pace |
| An interruption or a fast reply | 0.1 on the line before |
| Before a punchline | 0.7 to 1.0 on the line before |
| After a punchline | A silent reaction shot, `hold` 1.2 |
| A question nobody answers | 1.2 to 1.6, in a `wide` |
| The last shot | `hold` 0.8 to 1.5, with `"end": "fade"` |

A pause is where the laugh goes. If the script reads flat, add silence before adding words.

### After a draft render

Watch for these and fix them in the sketch file:

- **Longer than asked.** The estimate is rough either way: a paid voice runs longer than a free one (one two-minute sketch grew by 14 seconds moving to ElevenLabs). Cut a line; do not speed everything up. A small `"speed"` such as 1.1 is fine when the user asks for slightly faster speech.
- **"The pacing seems slow."** Use the cheap levers first: `"pace": "quick"` and shorter `hold` on silent shots, keeping the pauses that set up a laugh. If it is still slow, the words are too many. Show the user the proposed cuts as a before and after table and wait for a yes, since the words are theirs. One promo went from 123 to 93 seconds this way, about 233 words to 190.
- **A long speech to camera.** A talking head past about twenty seconds was the first thing cut in the sitcom pilot (28 seconds to 19, at the user's request). Shorten it, or break it with a cut to someone listening.
- **A line holds one framing for more than about five seconds.** Split the line across two shots, or cut it.
- **The punchline is said in a `wide`.** Move it to a `close` or `medium`.
- **Two reactions in a row.** Keep the better one, unless the user's script asks for both; then give each its own shot and keep each short.
- **A face that looks startled or cute on an ordinary line.** Wide eyes and winks are the first thing a viewer objects to. Replace with a calm face and let the line do the work, or with a stock reaction (`small-surprise`, `one-wink`) that plays once and ends.

---

# Writing a sketch

A sketch is one JSON object, passed to `sketch.render` / `sketch.script` (and saved in the library under its name): a room, a cast, and a list of shots, or several [scenes](#several-rooms-scenes) that each have their own. Each shot is one camera framing that holds some lines or a silent beat. The tool times everything from the recordings, so you never write timestamps for speech.

### Example

```json
{
  "title": "Tea",
  "set": "home",
  "cast": ["mira", "theo"],
  "shots": [
    { "frame": "wide", "lines": [
      { "who": "mira", "say": "I made you tea. It took four minutes and all of my patience.", "face": "happy", "pose": "offer" },
      { "who": "theo", "say": "This is coffee.", "face": "skeptical" }
    ] },
    { "frame": "close", "on": "mira", "lines": [
      { "who": "mira", "say": "It identifies as tea.", "face": "smug", "reactions": { "theo": "bored" } }
    ] },
    { "frame": "medium", "on": "theo", "hold": 1.4, "zoom": 1.12, "acting": [
      { "who": "theo", "at": 0.2, "face": "sideeye", "look": "camera" },
      { "who": "theo", "at": 0.7, "pose": "sip" }
    ] },
    { "frame": "group", "on": ["mira", "theo"], "end": "fade", "lines": [
      { "who": "theo", "say": "Fine. Good tea.", "face": "tired", "do": "nod", "reactions": { "mira": "laugh" } }
    ] }
  ]
}
```

Render it with `sketch.render --sketch=<json> --draft=true`, then look at the `contactSheet` the job returns.

### Top level

| Field | Meaning |
| --- | --- |
| `title` | A name for the record. Optional. |
| `set` | The room: `plain`, `home`, `park`, `office`, `table`, `conference`, `terrace`, `kitchen`, `reception`, `cafe`, `corridor`, `call`, or the path of an SVG backdrop. Default `plain`. See [Rooms](#rooms). |
| `cast` | Character ids from screen left to screen right. Everyone stays in place for the whole scene. An entry can be an object instead of an id: `{ "id": "sam", "sit": true }` seats them on the room's sofa or bench, and `x`, `y`, `scale` and `mirror` place them by hand. |
| `shots` | The shots, in order. |
| `language` | For `yourvoice` lines in another language: `es`, `hi`, `ta`, ... (Kokoro is English only). |
| `speed` | Speaking rate for the on-device voices, 0.8 to 1.3 (1 is normal). A new speed makes new recordings, at no cost. |
| `language` | The language Sarvam speaks, such as `en-IN` or `hi-IN`. Default `en-IN`. Other engines ignore it. |
| `captions` | `"auto"` (the default): only on lines with no recording. `true` always, `false` never. Or a style, which captions every line: `"bar"`, `"box"`, `"outline"`, `"pop"`. See [Captions](#captions). |
| `pace` | `quick`, `normal` (the default) or `slow`. The silence after a line and at the end of a shot, wherever the line or shot does not give its own: 0.18 and 0.25 seconds, 0.35 and 0.4, or 0.6 and 0.65. |
| `tone` | A few words on how it should feel, such as "dry, underplayed". The tool only records it. See [script.md](script.md). |
| `laptops` | Character ids who get an open laptop on the table in front of them, such as `["maya", "theo"]`. Only with `"set": "table"`. The `type` pose then reads as working on it. |
| `holding` | Things in people's hands for the whole scene, as `{ "omar": "cup" }`. The thing is carried at chest height, out to one side where it can be seen; a `mic` is held under the chin, clear of the mouth. One thing per person: a pose or reaction that brings its own (`phone`, `sip`, `check-phone`) moves the held thing to the other hand meanwhile. Things: `phone`, `mug`, `pen`, `book`, `clipboard`, `mic`, `cup`, `glass`, `bottle`, `tablet`, `folder`, `sandwich`, `apple`, `pizza`, `gift`, `flowers`, `remote`, `keys`, `card`, `trophy`, `sign`. |
| `busy` | People occupied for the whole scene, as `{ "sam": "phone" }`: a character id and the pose they keep up. Useful poses: `phone`, `sip`, `cross`, and `type` at the table. Their eyes stay down, they do not turn to whoever speaks, and they speak without looking up. A `look` on one of their lines, or a stock reaction, lifts their eyes; a reaction puts them back afterwards. After a gesture on a line the busy pose returns. |
| `scenes` | A list of scenes, in place of `set`, `cast`, `laptops`, `busy` and `shots` at the top. See [Several rooms](#several-rooms-scenes). |
| `music` | A sound file played under the whole video: an absolute path (`asset.list-music` lists the library's) or `{ "file": ..., "volume": 0.2 }`. Default volume 0.25. It fades out with the video. See [Sound](#sound). |

### Several rooms: scenes

When the script moves between places, list scenes. Each scene has its own `set`, `cast`, `laptops`, `holding`, `busy` and `shots`. Everything else (`title`, `tone`, `pace`, `captions`, `voice`, `music`) stays at the top and covers the whole video.

```json
{
  "title": "Pitch",
  "pace": "normal",
  "scenes": [
    { "set": "table", "cast": ["maya", "dev"], "laptops": ["maya", "dev"], "shots": [
      { "frame": "wide", "lines": [{ "who": "maya", "say": "You could even make a sitcom." }] }
    ] },
    { "set": "home", "cast": ["maya", "dev"], "shots": [
      { "frame": "wide", "lines": [{ "who": "maya", "say": "Like this one.", "pause": 2.6, "sound": { "file": "/abs/path/laugh.wav", "length": 2.6, "volume": 0.6 } }] }
    ] }
  ]
}
```

- The cut between scenes is a hard cut. Nothing slides or dissolves.
- A scene can have a different cast, or the same people placed differently. Keep each person on the same side of the screen in every scene unless the script moves them.
- Each scene starts fresh: everyone at their resting face. Set the face on the first line if the mood carries over.
- Shots are numbered straight through the whole file, so the second scene's first line might be `s04-l01`.
- To return to a room, write another scene with the same `set`.

### Rooms

| `set` | What it is | People |
| --- | --- | --- |
| `plain` | An empty wall and floor | stand |
| `home` | A living room: sofa, window, lamp, plant | stand, or up to two sit on the sofa |
| `park` | Grass, a path, a bench, two trees | stand, or up to two sit on the bench |
| `conference` | A talk on a stage: a screen above, banners, the audience's heads along the bottom | stand |
| `terrace` | An office roof terrace: sky, a pale skyline, a glass rail, decking, planters | stand |
| `kitchen` | An office kitchen: cupboards, a counter with a coffee machine, a fridge | stand |
| `reception` | A lobby: a sign above, the front desk at one side, a plant | stand |
| `cafe` | A coffee shop: menu boards, a counter with a pastry case, hanging lamps | stand |
| `corridor` | An office corridor: a door at each side, carpet, a small table | stand |
| `call` | A video call: square tiles on a dark screen, one person in each | shown from the chest up, looking at their own camera |
| `office` | An open office floor with desks | stand |
| `table` | A glass-walled meeting room | sit behind a table |
| `backdrops/x.svg` | Your own 960 × 540 SVG picture | stand |

**Sitting.** `"sit": true` on a cast entry sits that person on the sofa or bench, facing front with their knees and feet in view and their hands in their lap. Sitters share the seat in cast order, 230 units apart on the sofa and 190 on the bench; standing people in the same scene keep their usual places, so give them an `x` clear of the seat. A sitter uses the seated arm poses, so `type` works and `pockets` does not. In your own backdrop, `sit` draws the same figure wherever you place it: draw the seat's top edge about 128 × scale below the `y` you give, which is lap height.

A `medium` or `close` on one of two people sharing a seat slides sideways so the other's face is wholly out of frame, or wholly in. That leaves the subject off-centre. To frame both, use `group`.

For your own backdrop: keep the floor line near y = 400, since feet land near y = 480. Keep the band from y = 110 to y = 260 calm, since heads sit there. Use quieter colours than the characters. The strongest colours on screen should belong to people.

Rules for drawing a backdrop, from the sitcom these characters were made for. The first five fixed faults that were seen there; the rest are common practice.

1. **Same construction as the cast.** Flat fills, each edged in a slightly darker tone of itself. No black outlines, no gradients.
2. **Keep the head band empty.** Wall furniture goes above the heads or between people. Nothing may touch a head's outline in any framing.
3. **Draw only what the shot shows.** An empty chair beside a speaker reads as a missing person.
4. **Ground everyone.** Standing figures get a soft shadow from the tool. Give them a floor to stand on, not a blank field.
5. **Three layers in your head.** Things behind people, people, things in front of people. A backdrop file is only the back layer, so nothing in it can overlap a body.
6. **A prop belongs to someone and to the story.** One or two things per person, not a cluttered room.
7. **Spend the strongest colour once,** on the thing the scene is about.
8. **Few words.** Background paper, boards and screens show lines, not text. A short sign such as "ON AIR" is the limit.
9. **Depth without perspective.** Overlap, smaller size and paler, greyer tones for what is farther away. No vanishing points.
10. **One light direction** across every backdrop in a video.
11. **Check every framing** on the contact sheet: the wide, each medium, each close. Nothing important at the frame edge.

**A video call** is the `call` room. Two rules come from the user (2026-11-13) and the room follows both without being told:

- **Tiles are square.** Portrait tiles were tried first and corrected.
- **Nobody looks at anyone else.** On a call people look at their own screen. Everyone faces the camera, a listener does not turn to whoever speaks, and a speaker does not turn to whoever they address. Do not add `to` or a `look` at another person in a call.

```json
{ "set": "call", "cast": ["omar", "zoe", "kai", "nora"], "shots": [
  { "frame": "wide", "lines": [{ "who": "omar", "say": "Morning all. Quick updates, please." }] },
  { "frame": "medium", "on": "zoe", "lines": [{ "who": "zoe", "say": "Two things. Both are blocked." }] },
  { "frame": "wide", "lines": [{ "who": "kai", "say": "You are on mute.", "reactions": { "nora": "eye-roll" } }] }
] }
```

- `wide` or `group` is the gallery: every person in their own square tile, up to six, with a name tag and a green edge round whoever speaks in that shot. One to three people sit in a row; four in two rows of two; five or six in rows of three.
- `medium` or `close` on someone is their tile alone, large. A silent one needs `on`.
- Each person is cropped to their tile at the chest, like a webcam, so `height`, `sit` and `laptops` do nothing. Gestures and reactions work; a hand raised wide may leave the tile.
- People on a call are in different places: `moment`, `enter` and `exit` are refused. For someone to join or leave, start a new scene with a different cast.
- There is no shared screen in the built-in room. For a call with a slide or a board above the tiles, draw your own backdrop: put square tiles along the bottom, place each person at their tile's centre with `"mirror": false`, and give every line `"look": "camera"`.

To place people yourself, write a cast entry as `{ "id": "mira", "x": 300, "scale": 0.8 }`. The room is 960 wide. Standing people default to scale 0.8 and are spaced evenly: one person at x 480, two at 320 and 640, three at 240, 480 and 720, four at 192, 384, 576 and 768. A standing figure is about 120 wide at that scale.

Where the furniture is, so you can stand people clear of it or in front of it:

| Room | Things and their x range |
| --- | --- |
| `home` | sofa 232 to 728, side table with lamp left of 76, plant and cabinet right of 880 |
| `park` | bench 380 to 580, a tree at each edge (left of 80, right of 900) |
| `office` | a row of desks and monitors 150 to 910, behind everyone |
| `table` | the table runs the full width; each person gets a chair |

### A shot

| Field | Meaning |
| --- | --- |
| `frame` | `wide` (the whole room, head to foot), `group` (fitted across the people in `on`, usually cropping at the knee), `medium` (one person, waist up), `close` (one face). Default `wide`. |
| `on` | Who the framing is on: an id, or a list for `group`. Default: the shot's first speaker. |
| `lines` | The lines spoken in this shot, in order. |
| `hold` | Seconds to stay after the last line. Default 0.4, or what `pace` sets. A shot with no lines must have it. |
| `acting` | Timed acting with no speech. See below. |
| `zoom` | A slow push in over the shot, as a scale: `1.1` is gentle, `1.25` is strong. |
| `end` | `"fade"` fades to black at the end of the shot. Use it on the last shot only. |

### A line

| Field | Meaning |
| --- | --- |
| `who` | The speaker's id. |
| `say` | The words, as they should be spoken. With ElevenLabs, a short delivery cue in square brackets at the start directs the emotion: `"[dry, unimpressed] This is coffee."` One cue per line, a few plain words. The free voices and captions skip it. A cue counts toward the characters sent. |
| `face` | The speaker's expression from this line on. It stays until changed. |
| `pose` | A pose held for this line only. The speaker returns to rest afterwards. |
| `to` | Who they are speaking to. Default: whoever spoke last, or the nearest person. |
| `look` | Where the speaker looks instead: an id, `camera`, `down` or `up`. An id or `camera` turns the head. `down` and `up` move the eyes and tip the head a little, which reads only in a `close` or `medium`. `down` also brings the head round to face front, so a look from `down` to `camera` is only the eyes lifting. For a turn the viewer can see, have them look at another person first. |
| `do` | A small action as the line starts. See the list below. |
| `reactions` | Other people's faces, changed just after the line starts: `{ "theo": "bored" }`. A [stock reaction](#stock-reactions) name plays that reaction instead: `{ "theo": "eye-roll" }`. |
| `react` | A [stock reaction](#stock-reactions) the speaker plays as the line ends. The pause after the line is made long enough for it. |
| `pause` | Seconds of silence after the line. Default 0.35, or what `pace` sets. A longer pause before a punchline helps. |
| `hold` | Something appears in the speaker's hand as the line starts and stays until changed. It pops in, so change it on the first line of a shot, where the cut hides the change: any of the things under `holding`. `"hold": "none"` puts it away. Also works in `acting`. |
| `audio` | An absolute path to a recording to play instead of a generated voice (the user's own take). Its words are timed against it for the mouths. |
| `voice` | A voice for this line alone, in the same form as a character's (`kokoro:am_puck`, `yourvoice:<id>`, `none`). |
| `sound` | A sound file that plays just after the line: `"/abs/path/laugh.wav"`, or `{ "file": ..., "when": "with", "volume": 0.6, "length": 2.6 }`. See [Sound](#sound). |

Line ids are made for you: `s02-l01` is shot 2, line 1. The contact sheet and `plan.json` use them.

### Sound

**Ready sounds.** Name one of these as the sound's `file` and it is made at no cost, the same every time: `ding` (a bright bell), `pop`, `beep`, `error` (a low double buzz), `buzz` (a phone vibrating), `knock`, `click`, `typing` (three seconds), `whoosh`, `tada` (three rising notes), `fail` (two falling notes) and `doorbell`. They are formulas FFmpeg turns into sound, so they are plain; a laugh, a crowd or a real door needs a recording: an absolute path to the user's file, a sound from `asset.list-sounds`, or one made with `media.generate-sound-effect` (only when the user asks). Their levels were measured, not heard.

A sound's `file` is a ready sound's name or an absolute path to any file FFmpeg reads. The render mixes it under the voices at the times below, and stops if a file is missing.

| Where | Starts | Fields |
| --- | --- | --- |
| A line's `sound` | 0.1 seconds after the line ends, or with the line when `"when": "with"` | `file`, `when`, `volume`, `length` |
| A shot's `sound` | `at` seconds after the shot starts (default 0) | `file`, `at`, `volume`, `length` |
| The sketch's `music` | The first frame, to the last | `file`, `volume` |

`volume` multiplies the file's own level: 1 leaves it alone, 0.5 halves it. `length` cuts the sound after that many seconds with a 0.4 second fade; without it the whole file plays, into the next shot if it is long. A line or shot takes one sound or a list of them.

A sound does not make room for itself. A laugh after a punchline needs a `pause` on that line about as long as the laugh, or the next line talks over it.

Starting levels that have worked: a laugh at 0.6, typing at 0.9, music at 0.2. These were set from loudness readings, not by ear, so ask the user to listen. When sounds are mixed in, the tool puts a limiter on the mix so that a loud effect cannot clip; typing once peaked at full scale.

A laugh track made by layering speech voices saying "ha ha" was called "creepy". Ask for a real-sounding one: "A large studio audience laughs warmly, heard from a distance, then it dies down. No speech, no music."

### Title cards

A shot can be words on a plain dark card, for a title, a jump in time or an ending:

```json
{ "card": "Launch day", "sub": "9:02 am", "sound": "ding" }
{ "card": "Three days later" }
```

It lasts 1.8 seconds unless you give `hold`. `sub` is a smaller second line. A card has no lines and shows nobody, but it still sits inside a scene, so put it in the scene before or after the jump. Keep the words short: they wrap at 24 letters a row.

### Timed acting in a shot

A shot can have `acting` whether or not it has lines. Each `acting` entry is `{ "who": id, "at": seconds from the start of the shot, ... }` with any of `face`, `pose`, `look` and `do`. A pose set here stays until the shot ends. An arm takes a third of a second to move and a head about the same to turn, so anything started in the last half second of a shot is cut off mid-move; the tool warns when that happens. Make the shot longer or start the move earlier. Silent reaction shots are where most of the comedy is, so use them: a `close` on the listener with `hold` 1.2 and one change of face.

### Stock reactions

A stock reaction is a short, pre-timed performance that any character can play and that finishes by itself. Use one wherever you would otherwise set a face and then need a second entry to undo it.

| Group | `react` | Size | Length | What happens |
| --- | --- | --- | --- | --- |
| Agreeing, warming to something | `small-nod` | mild | 1.1 s | One nod with a softer face. |
| Agreeing, warming to something | `nod-along` | mild | 1.7 s | Two unhurried nods, as if following along. |
| Agreeing, warming to something | `warm-smile` | mild | 1.4 s | A smile that arrives and fades. |
| Agreeing, warming to something | `chuckle` | medium | 1.5 s | A short laugh, then a smile. |
| Agreeing, warming to something | `ta-da` | mild | 1.5 s | Open palm and a smile: here it is. |
| Doubting | `look-up-skeptical` | mild | 1.9 s | Eyes down, then a slow doubtful look up. Stays doubtful. |
| Doubting | `side-eye` | mild | 1.4 s | A sideways look, held for a second. |
| Doubting | `not-buying-it` | mild | 2.2 s | Arms cross, one brow up. |
| Doubting | `slow-no` | mild | 1.3 s | A small shake of the head with a flat face. |
| Doubting | `slow-blink` | mild | 1.2 s | One long blink: did I hear that right? |
| Thinking | `hmm` | mild | 1.6 s | Eyes drift up while weighing it, then back. |
| Thinking | `thinking-it-over` | mild | 2.2 s | Fist under the chin for a moment. |
| Surprised | `small-surprise` | mild | 1.3 s | Brows up and eyes a little wider for a moment. No open mouth. |
| Surprised | `double-take` | mild | 1.9 s | Looks away, then back again with raised brows. |
| Surprised | `surprise` | medium | 1.5 s | Wide eyes and an open mouth for half a second, settling to raised brows. |
| Annoyed or worn down | `eye-roll` | mild | 1.4 s | Flat lids, eyes up and back down once, then as before. |
| Annoyed or worn down | `sigh` | mild | 1.6 s | Eyes close on a tired face, then open. |
| Annoyed or worn down | `rub-temple` | mild | 2 s | A hand to the temple, tired. |
| Annoyed or worn down | `stern-look` | medium | 1.6 s | A hard look, held, then let go. |
| Annoyed or worn down | `wave-off` | mild | 1.4 s | A low flick of the hand: go on then. |
| Awkward | `sheepish-glance` | mild | 1.6 s | Looks down, embarrassed, then back up. |
| Awkward | `caught-out` | mild | 1.7 s | A flicker of alarm that turns sheepish. |
| Awkward | `shrug` | mild | 1.4 s | Shoulders and palms up: no idea. |
| Awkward | `wince` | mild | 1.2 s | A quick wince that eases to a worried look. |
| Low | `deflate` | mild | 1.9 s | The face falls and the eyes drop. Stays sad. |
| To the camera | `one-wink` | mild | 1.2 s | Looks at the camera, winks once, carries on. |
| To the camera | `deadpan` | mild | 1.8 s | Turns to the camera with a flat face, holds, turns back. |
| To the camera | `glance-at-camera` | mild | 1.3 s | A look to the camera and back, face unchanged. |
| To the camera | `smug-to-camera` | mild | 1.8 s | Turns to the camera, pleased with themselves. |
| With a prop | `over-the-mug` | mild | 2 s | Lifts a mug and gives a sideways look over it. |
| With a prop | `check-phone` | mild | 2.1 s | Lifts a phone, looks down at it, puts it away. |

There are 31. Every one puts the pose back and opens the eyes again. All but two put the face back as well: `look-up-skeptical` leaves the character `skeptical` and `deflate` leaves them `sad`, because those are changes of mood. `mild` is the default choice. `medium` is for a moment the script clearly calls for. The two prop reactions bring their own mug or phone, so do not use them on a character whose file already `holds` something.

Three places take one:

```json
{ "who": "maya", "say": "But more on that later.", "look": "camera", "react": "one-wink" }
{ "who": "maya", "say": "It's basically free.", "reactions": { "dev": "eye-roll" } }
{ "frame": "close", "on": "dev", "acting": [{ "who": "dev", "at": 0.3, "react": "look-up-skeptical" }] }
```

- On a line, `react` is the speaker's and starts as the line ends.
- In `reactions`, it is a listener's and starts 0.3 seconds into the line, while the other person is still talking.
- In `acting`, it starts `at` that many seconds into the shot. A silent shot with a reaction needs no `hold`; the shot lasts until the reaction has finished.

In `acting`, `"stretch": 1.5` plays a reaction that much slower, for "a slow double take"; 0.5 to 3. A shot never cuts away in the middle of a reaction. `sketch.options --kind=reactions` lists every reaction with its group, size, length and a note.

Most are deliberately mild, because every note so far on a reaction has been "too much". The timings were set by reading those strips, not by watching at speed, so pass a user's note on one back to PandaStudio (the table lives in electron/sketch/vendor/sketchCore.mjs). Faces change in a single frame; only head turns, nods and arm moves are eased.

### Stock gestures

A stock gesture is to someone talking what a stock reaction is to someone listening: a short, pre-timed movement of the arms that ends by itself. It never changes the face, so it sits on any line.

| Group | `gesture` | Length | What the arms do |
| --- | --- | --- | --- |
| Counting | `count-one` | 1.1 s | One finger up. |
| Counting | `count-two` | 1.1 s | Two fingers up. |
| Counting | `count-three` | 1.1 s | Three fingers up. |
| Counting | `count-to-three` | 2.2 s | Counts one, two, three on the fingers. |
| Making a point | `air-quotes` | 1.1 s | Both hands up, two fingers bending twice. |
| Making a point | `idea` | 1.2 s | One finger raised: here is a thought. |
| Making a point | `point-at` | 1 s | Points at the person they are talking to. |
| Making a point | `me` | 1 s | A finger turned to their own chest. |
| Making a point | `here-it-is` | 1.1 s | An open palm lifted beside them. |
| Making a point | `stop` | 1.1 s | A palm held out: hold on. |
| Feeling | `thumbs-up` | 1.2 s | A thumbs up. |
| Feeling | `fist-pump` | 1 s | A raised fist pulled down once. |
| Feeling | `clap` | 1.3 s | Three claps. |
| Feeling | `hands-up` | 1.3 s | Both hands up: not my fault. |
| Feeling | `shrug` | 1 s | Shoulders and palms up. |
| Feeling | `please` | 1.3 s | Hands pressed together. |
| Feeling | `dismiss` | 0.9 s | A low flick of the hand. |
| Greeting | `wave-hello` | 1.4 s | A raised hand waving side to side. |
| Stance and thinking | `hands-on-hips` | 1.8 s | Both hands on the hips, held. |
| Stance and thinking | `arms-crossed` | 1.8 s | Arms folded, held. |
| Stance and thinking | `scratch-head` | 1.5 s | A hand to the back of the head. |
| Stance and thinking | `chin-rub` | 1.6 s | A hand on the chin. |
| Hand at the face | `shh` | 1.3 s | A finger to the lips. |
| Hand at the face | `facepalm` | 1.6 s | A hand over the face. |

There are 24. Put one on a line, and say which word it lands on:

```json
{ "who": "zoe", "say": "There are three problems. Cost, time, and Walt.", "gesture": { "name": "count-to-three", "on": "Cost" } }
{ "who": "raj", "say": "He said it was, quote, fine.", "gesture": { "name": "air-quotes", "on": "fine" } }
{ "who": "walt", "say": "I heard that.", "gesture": "hands-on-hips" }
```

- **Holding something.** A one-handed gesture works while the person holds a thing: the thing moves to their other hand for the gesture. A gesture that needs both hands (`air-quotes`, `clap`, `hands-up`, `shrug`, `please`, `hands-on-hips`, `arms-crossed`) leaves nowhere for it, so it is not drawn while the gesture plays, and the tool warns. Pick a one-handed gesture for someone with a coffee.
- **A list spoken slowly.** `count-to-three` takes 2.2 seconds whatever the line does. When the line says the numbers, give each its own gesture so each lands on its word: `"gesture": [{ "name": "count-one", "on": "One" }, { "name": "count-two", "on": "Two" }, { "name": "count-three", "on": "Three" }]`.
- `"on"` is a word in the line. The gesture starts just before it, placed by how far through the line the word is. That is an estimate, not a measurement of the recording, so check the strip. With a real voice it can be up to a second off. **To land a gesture on a word exactly, use `"at"` (seconds into the line):** after a render, the project's transcript (`transcript.get`) and `plan.json` give when each word is said. Start about 0.2 s before the word, since the arms take a third of a second to rise.
- **In a `medium`, use gestures made at head height.** `point-at` (and other chest-height arms) can fall below the bottom of a waist-up frame and not show at all, as seen on 2026-11-13. `air-quotes`, `stop`, `idea`, counting and `fist-pump` show.
- Without `"on"` the gesture starts as the line does. `"at"` gives seconds from the start of the line instead.
- A line takes one gesture or a list. In `acting`, `{ "who": id, "at": seconds, "gesture": name }` plays one in a silent shot or on a listener.
- The two in the last group put a hand in front of the mouth. The tool warns if one is set on a spoken line.
- One gesture on the word that matters does more than one on every line. People whose hands never stop read as frantic.

`sketch.options --kind=gestures` lists every gesture with its group, length and a note; `--kind=reactions` does the same for reactions.

### Walking in and out

Someone can walk into the frame to their place, or out of it:

```json
{ "frame": "wide", "acting": [{ "who": "walt", "at": 0.4, "enter": "right" }], "lines": [ ... ] }
{ "frame": "wide", "acting": [{ "who": "walt", "at": 0.3, "exit": "left" }] }
```

- `enter` and `exit` take `left` or `right`, the side of the frame. In `acting`, the walk starts at `at`; other people's lines carry on over it, and the walker's own first line waits until they have arrived. On a line, the speaker walks in as they start talking.
- Anyone whose first move in a scene is `enter` is out of frame from the start of that scene. After `exit` they stay out, in later shots too, until they `enter` again.
- The walk takes about one to two and a half seconds, depending on how far they have to go, and the shot waits for it.
- Use a `wide` so the walk is in view. A person walks with a simple step and a bob, facing the way they go. They cannot walk toward or away from the camera, sit down or stand up.
- Sitters cannot walk. A line spoken by someone who is out of frame gets a warning.

### Moments two people share

Two standing people can do something together. Both step toward each other until their hands can meet, reach, hold, and step back to their places.

| `moment` | What happens |
| --- | --- |
| `high-five` | They step together and slap raised palms. |
| `handshake` | They step together and shake hands. |
| `fist-bump` | They step together and touch fists. |
| `hand-over` | They step together, one holding something out and the other taking it. Nothing changes hands in the drawing. |

```json
{ "who": "zoe", "say": "We did it.", "moment": "high-five", "with": "raj" }
{ "frame": "wide", "acting": [{ "who": "raj", "at": 0.4, "moment": "handshake", "with": "zoe" }] }
```

Two people of very different `height` can do these, but the taller one reaches down and it looks awkward; prefer pairs within about 0.1 of each other. On a line the moment starts as the line ends. Show it in a `wide` or a `group` on the two of them. Each lasts about two seconds. In `hand-over` nothing actually changes hands: one holds an arm out and the other reaches. Not for sitters or the table room.

### Vocabulary

**A wink is a reaction, not a face.** `"face": "wink"` keeps one eye shut until another face replaces it, which a viewer described as "the eyes keep getting closed". Use `"react": "one-wink"`: open eyes, a wink of 0.4 seconds, open eyes. The tool warns about a held wink. The automatic blink is held off around a wink and around `eyes-closed`, because a blink landing on a wink read as "both eyes closed". A half-lidded face such as `smug` or `bored` just before or after a wink also reads as eyes closing, so the stock wink goes through `serene`.

**Expressions** (`face`, `reactions`, `resting`): `neutral`, `serene`, `happy`, `laugh`, `offer`, `smug`, `wink`, `defiant`, `skeptical`, `sideeye`, `eyeroll`, `thinking`, `stern`, `angry`, `annoyed`, `bored`, `tired`, `worried`, `curious` (a mild surprise: brows up, mouth closed), `sheepish`, `sad`, `pained`, `surprised`, `shocked`. Every character's sheet shows all of them.

**Poses for gestures.** Each stock gesture is built from arm poses that can also be used directly as a `pose`: `count1`, `count2`, `count3`, `quotes`, `thumb`, `stop`, `handsup`, `hello`, `idea`, `pump`, `hips`, `scratch`, `clap`, `beg`, `shh`, `facepalm`, `chinrub`. Prefer the gesture, which times itself and puts the arms back.

**Poses** (`pose`): `rest`, `offer` (open palm up), `self` (points at own chest), `wave` (low flick: go on then), `shrug`, `thinker` (fist under chin), `point` (at someone), `temple` (rubbing it), `pinch` (bridge of nose), `phone` (lifts a phone to look at it), `sip` (from a mug), `cross` (arms crossed). `phone` and `sip` bring their own prop, so do not use them on a character whose file already `holds` one. Standing only: `pockets`. Seated only: `type`.

**Actions** (`do`): `nod`, `shake-head`, `eyeroll`, `lean-in`, `step-forward`, `half-rise` and `sit` (seated), `eyes-closed`, `eyes-open`.

**Automatic.** You do not direct these: listeners turn to whoever is speaking, speakers turn to whoever they address, everyone blinks and breathes, speakers shift on each phrase and now and then lift a hand, and listeners nod.

### Directing well

- **Open wide** so the viewer learns who is where. Then cut closer.
- **Change the shot when something changes:** a new speaker of note, a punchline, a reaction. Six lines in one wide shot reads as a slideshow.
- **Punchlines land in a `close` or `medium`.** Follow with a silent reaction shot of the other person.
- **Cut to the listener while the line is still going.** The directed cut the user called "So much better" was built on reactions: restrained faces, coverage chosen by who is reacting, and beats placed on the spoken words. Put a line in a shot framed `on` the listener, or give the listener a stock reaction in `reactions`.
- **Keep a neighbour out of the edge of a single.** In a `medium` or `close`, another person's face is either fully in frame or fully out. If a slice shows, move them apart with `x` in the cast, or use `group`.
- **Small acting needs a close shot.** In a `wide` a head is about 25 pixels tall on a phone, and an eye-roll there does not register.
- **Keep the speaking mouth clear.** A raised arm, a mug, a phone or a laptop lid in front of a talking mouth has been a fault more than once. Check the `point` pose points toward the listener, not away.
- **A look to the camera is brief, comes after the odd line, and is rationed.** Use `glance-at-camera` or `deadpan`. This is the sitcom's proposed style, not yet approved by the user.
- **Give each line one idea:** a face or a pose, rarely both, never the same one twice in a row.
- **Keep lines short.** Under about fifteen words each. Long lines hold one framing for too long.
- **Keep faces small.** `neutral`, `serene`, `skeptical`, `sideeye`, `thinking`, `smug` and `bored` carry most lines. `shocked`, `surprised`, `laugh` and `wink` read as unnatural on an ordinary line; a viewer flagged both a wide-eyed reaction and a wink in the first long sketch. Use them once, where the script clearly calls for it.
- **Short is the default.** With no length given, four to ten shots and under a minute. Longer ones need scenes and a story: see "A long sketch".

### Checklist for the contact sheet

The contact sheet shows one frame per line and one per silent shot. A silent shot that plays a stock reaction is pictured at the height of the reaction and labelled with its name, and no picture is taken on a blink. It still shows one settled frame. A fault in the movement between two poses does not show there. For any shot with a pose change or a turn you are unsure of, look at the frames in a row: `ffmpeg -ss <seconds> -t 1 -i <videoPath> -vf "fps=12,scale=320:-1,tile=6x2" -frames:v 1 strip.png`.

Open the render's `contact-sheet.png`. There is one picture per line and one per silent shot.

- **Is the speaker in frame**, with a mouth that is open or moving?
- **Is anyone cut off** at the frame edge, or a neighbour's edge poking into a single? Space the cast further apart with `x`. Two people at 285 and 690 keeps mediums clean and still leaves `group` tighter than `wide`.
- **Does each face match the line?** A happy face on a complaint is usually a missing `face`.
- **Are people looking at each other?** If not, set `to` or `look`.
- **Do two shots in a row look the same?** Change the framing or cut one.
- **Does a room object touch a head outline?** Move the person with `x`.

The picture for each line is taken at an open mouth near the middle of the line. A closed mouth there means the line has no sound or no mouth shapes, so check the render's warnings.

The contact sheet cannot show movement or timing. For `do` actions, pose changes and pauses, pull a strip of frames from the video and look at that. This takes twelve frames in a row starting at second 4.5:

```sh
ffmpeg -v error -y -ss 4.5 -i <videoPath> -frames:v 1 -vf "scale=320:-1,tile=6x2" strip.png
```

Check pauses before punchlines, and that silent shots are long enough to read (about 1.2 seconds) and not longer.

<a id="captions"></a>

### Captions

Captions are drawn over the finished picture, so they stay in place when the camera moves.

| Style | Look | Rows | Speaker's name |
| --- | --- | --- | --- |
| `bar` | A dark band the full width of the screen | up to 2 | shown |
| `box` | A rounded dark box that hugs the words | up to 2 | shown |
| `outline` | Bold white words with a dark edge | up to 2 | not shown |
| `pop` | A few big capital words at a time, the word being said in yellow | 1 | not shown |

Write a style name to caption every line, or an object to change more:

```json
"captions": { "style": "box", "show": "always", "position": "top", "names": false }
```

| Field | Values |
| --- | --- |
| `style` | `bar` (the default), `box`, `outline`, `pop` |
| `show` | `always`, `never`, or `auto`: only lines with no recording. Default `always` when you name a style. |
| `position` | `bottom` (the default) or `top` |
| `names` | `true` or `false`. The default depends on the style. |
| `length` | `full` (the default) or `short`: one row of a few words at a time, which is easier to follow on long lines. |

`--captions <style>`, `--captions auto` or `--captions off` on `render` and `say` overrides the sketch for one run, so you can try a style without editing the file.

- **A long line is shown in parts.** Each part stays up for a share of the line's time in proportion to its letters. The same estimate picks the yellow word in `pop`. It follows the voice closely on short lines and can drift by a word or two on long ones, so keep lines short when using `pop`.
- Words in square brackets are not shown.
- **Every render also writes `captions.srt`** beside the video: one entry per screen of captions, split by the sketch's caption setting (style, `length`, `names`) and timed the same way. It is written even with `--captions off`, so the picture can stay clean while a site such as YouTube shows the words. It is the same estimate as the drawn captions, so check it against a line with long pauses.
- **Check the contact sheet.** In a `close` the chin and collar are near the bottom of the frame, so bottom captions can sit over them. Use `"position": "top"` for a sketch that is mostly close-ups.
- `outline` and `pop` were checked with librsvg 2.60. If the dark edge covers the letters, your librsvg is too old to draw the edge underneath them (`rsvg-convert --version`); use `bar` or `box`.

<a id="voice"></a>

