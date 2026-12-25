# Soundtracks: `media.compose-soundtrack`

> New bands, instruments, section fields, `palette`, `newTune` and scores over
> 10 minutes need PandaStudio 2.1.110 or later.

Compose the music, beats and sound effects for an edit from a **score** you
write, on the **same timeline as the picture**. PandaStudio synthesizes every
sound on the user's machine (no service, no key, no licence questions), masters
it to -14 LUFS with true peak under -1 dBTP, and writes a WAV. About 2 s per
minute of music; any length up to 6 hours. Over 10 minutes it returns
`{ jobId }` (`job.wait` gives the result; `--wait=true` waits instead).

Use it for **promos, launch films, product spots, intros/outros, Shorts hooks,
UI demos and motion-graphics pieces**: anything where hits must land on
moments. It also carries long videos: give a 10-minute film sections of 8 to 12
bars that change something each time (see "A long score").

> Scoring an existing edit (talking head, Short, tutorial)? Use
> `project.compose-soundtrack`: it builds the score below from the project's
> own timeline and stressed words. The music comes from this engine; its sound
> effects (whooshes, pops, hits, ticks, a chime) are recorded library sounds
> placed as cues in the `score-sfx` group, not synthesized into the music, and
> under a voice there's no opening hit and no riser. This page is the manual,
> full-control path.
>
> It writes a real piece: one key and tempo, one band, and for anything over
> 100 s a song form (opening, verse, lift with a tune, breath, back in) whose
> changes lean on the edit's strong moments. The tune rests every other phrase
> under a voice. Each project gets its own music; scoring it again after a cut
> keeps that music and refits it. The user wants something else:
> `--newTune=true`. They name a sound: `--palette`:
>
> | palette | The band |
> |---|---|
> | `piano` | Felt piano, strings, finger bass, brushes |
> | `electronic` | Electric piano, sub bass, echoing plucks, tight drums |
> | `acoustic` | Nylon guitar, shaker, marimba, finger bass |
> | `lofi` | Dusty drums, swung electric piano, warm bass |
> | `cinematic` | Strings, choir, big drums, low piano |
> | `dance` | Four on the floor, synth chords that pump, bright leads |
>
> Auto picks one that suits the style and differs between projects.
>
> Silent clips that carry words (a drawn film with its voice on its own track)
> are fine (2.1.111 and later). When the video already has music of its own
> under it, `style.write-plan` adds only sound effects, never a second piece.

## The method: tempo first, then the picture on its beats

Do not pick a track and then try to cut to it, and do not animate first and
lay a groove over the finished timings: the cuts then fall between beats and
the music feels loose (a 22 s promo built that way had 29 of 34 hits off the
beat, the logo 200 ms late). Write one timeline, and let the beat grid set it:

1. **Pick the tempo before you time anything.** 90-110 BPM suits most promos
   (one beat = 0.55-0.65 s, a bar = 2.2-2.6 s). `media.beat-grid --duration=22
   --bpm=100` lists its beats and bar lines.
2. **Time the picture on the grid.** Cuts and chapter changes on bar lines;
   landings, feature words, clicks and the logo on beats (a word every beat,
   or every two). In the HTML composition, define the times once
   (`const CUES = {...}`, from the beat list) and drive the GSAP timeline from
   them. A moment that has to sit off the grid (a typed line) is fine as
   sound effects; the moments the music answers must be on beats.
   Already have a timed edit? Pass its moments as `cues` to
   `media.beat-grid` without `bpm`: it ranks the tempos that put the most of
   them on a beat, and for a tempo it says which beat each sits nearest.
3. **Name those moments as `cues` and make the music answer them** with
   `accents` (below): a `change` on each cut so the chords move with the
   picture, a `hit` on the big landing, a `stab` on each feature word, a
   `chime` as a part locks in, a `rise` into the logo, a `stop` before a slam.
4. **Put sound effects on the same cues**: a `whoosh` 0.12 s before a cut,
   `tick`s at typed letters, `pop`s on cards, `click` on clicks.
5. **Render, read `grid`, fix, place.** The result's `grid` lists every cue,
   accent and impact with its miss from the beat (`offMs`); any warning
   "picture moments miss the beat" is a fix to make (move the moment in the
   picture, or retime to the `suggestion` tempo), not something to hand over.
   Then `project.add-audio --startMs=0` with the returned `durationMs`.

## The beat grid

A section lays a beat grid from its downbeat. **Sections at the same bpm share
one grid**: a section that starts after another at the same tempo carries its
bars on, so a section beginning at 2.5 s in a 120 BPM film still has its bar
lines at 4.0, 6.0, ... and its first chord plays from 2.5 to 4.0. A tempo
change, or `downbeat` on the section, starts a new grid. Starting a section
mid-bar leaves the previous chord a short stub before it (a warning says so):
start sections on bar lines.

## Accents: the music answers the picture

`accents: [{ "at": "cut2", "kind": "hit" }, ...]` puts the moment into the
music itself, in key, in the chord playing there (not a sound effect laid on
top):

| kind | What plays | Use it on |
|---|---|---|
| `change` | The chord progression moves on at this moment | Every cut / scene change |
| `hit` | Kick + impact + the chord's root in the bass + the chord swelling | The biggest landing, the cut into the main section |
| `stab` | A short chord hit (keys + pluck + kick) | Each feature word, each count-up step, a button press |
| `chime` | Bell tones from the chord, high, ringing out | A part locking into place, a success state, the logo glint |
| `rise` | A riser that ENDS on the moment (`dur`, default one bar) | Into a hit, into the logo |
| `stop` | The groove (drums, hats, bass, arp, melody) drops out for `dur` before the moment (default one beat); the pad rings on | A breath before a slam or the logo |

`gain` (0-4) scales each one. Accents count as picture moments in the grid
report, so put them on beats.

## Score format

```json
{
  "duration": 15,
  "seed": 3,
  "cues": { "slam": 3.0, "features": 4.8, "logo": "slam+9.95" },
  "events": [
    { "at": "slam", "sound": "boom", "dur": 2.2, "gain": 1.1 },
    { "at": "slam", "sound": "kick", "gain": 1.2 },
    { "at": "features-0.12", "sound": "whoosh", "dur": 0.3, "pan": 0.5 },
    { "at": "logo+0.17", "sound": "tick", "gain": 0.5, "repeat": { "count": 10, "every": 0.03 } }
  ],
  "sections": [
    { "from": "features", "to": 12.6, "bpm": 92.3077, "chords": ["Am", "F", "C", "G"],
      "chordBeats": 2, "drums": "four-on-floor", "hats": "16ths", "bass": "octave",
      "arp": "updown", "whooshOnChange": true }
  ],
  "accents": [
    { "at": "features", "kind": "hit" },
    { "at": "logo", "kind": "rise", "dur": 0.65 }
  ],
  "master": { "lufs": -14, "fadeOut": 0.45 }
}
```

- **Times** (`at`, `from`, `to`, cue values): seconds, a cue name, or cue
  arithmetic (`"slam+0.2"`, `"logo - 0.12"`). Cues may reference other cues.
- **events[]**: `sound` (list below), `gain` (0-4, default 1), `pan` (-1 left
  to 1 right), `dur` (s), `note` / `notes` (`"A3"`, `"C#4"`, MIDI numbers) or
  `chord` (`"Am"`, `"Fmaj7"`, `"Gsus4"`, `"Dm7"`), `from` / `to` (Hz, for
  sweeps and pitched blips), `bright` (0 dark to 1 bright, default 0.5),
  `reverb` (0-1 send), and `repeat: { count, every, gainStep, alternatePan,
  jitter }` for ticks, typing and rolls.
- **sections[]**: a groove over a stretch: `bpm` (required), `chords` cycled
  every `chordBeats` beats (default 4), plus `drums`, `hats`, `bass`, `arp`
  (`arpRate` 4ths / 8ths / 16ths), `pad` (true/false/gain), `whooshOnChange`,
  and `melody: { notes: ["E5", null, "G5", ...], rate, sound, gain }` where
  `null` is a rest (a note holds through the rests after it). Balance the
  parts with `mix: { drums, hats, bass, arp, pad, comp, melody }` (0-2, 1 =
  default). `downbeat` (a time) starts the section's own grid; by default a
  section at the same bpm as the one before carries its bars on, else its
  bars start at its `from` (see "The beat grid").
  Who plays, and how:
  - `drums`: four-on-floor, backbeat, half-time, breakbeat, pop, lofi, ballad,
    trap, cinematic. `kit`: clean, soft, lofi, big. `hats`: 16ths, 8ths,
    offbeat, shaker, ride, trap.
  - `bass`: pulse, octave, root, sustain, groove (follows the kick and walks
    into the next chord). `bassSound`: synth, sub, finger. It plays each
    chord's root; a slash chord names another bass note (`"G/B"`).
  - `arp`: up, down, updown, broken (rocking piano, fingerpicked guitar) with
    `arpSound` pluck, piano, keys, guitar, marimba, bell and `arpEcho` 0-1.
  - `comp`: a chord instrument in rhythm: whole, ballad, stabs, offbeat, pulse,
    strum, with `compSound` piano, keys, guitar, pluck, marimba.
  - `padSound`: warm, strings, choir, glass.
  - Feel: `swing` 0-1, `humanize` 0-1 (default 0.2), `pump` 0-1 (chords and
    bass dip on the kick), `bright` 0-1.
  - Shape: `fill` (drum fill into the next section), `crash` (cymbal on its
    first beat), `gain` to `gainTo` (it grows or falls across the section).
  - `melody` also takes `echo` 0-1 and piano, guitar or marimba as its `sound`.
- **accents[]**: `{ at, kind: stab | hit | chime | rise | change | stop,
  gain?, dur? }` (see "Accents").
- **master**: `lufs` (default -14), `ceiling` (true-peak dBFS, default -1),
  `fadeIn`, `fadeOut` (default 0.45 s), `drive` (1 clean to 4 crushed, default
  1.3), `room` (reverb size 0-1, default 0.6), `tone` (balanced; `warm` for
  soft music under a voice).
- Same score + same `seed` = byte-identical audio.
- Errors name the exact field (`events[3].sound "cowbell" is unknown`); fix
  that field and call again. `warnings` flags events past the end, picture
  moments off the beat and sections starting mid-bar; `grid` has the
  numbers.

## Sounds

| Sound | What it is | Use it for | Useful params |
|---|---|---|---|
| `kick` | Sine with a fast pitch drop | Beats, the hit under every slam | `from`/`to` (155→45 Hz), `dur` |
| `snare` | Noise burst + short tone | Backbeat, slam crack | `bright` |
| `clap` | Three quick smacks + tail | Backbeat alternative, reveals | `bright` |
| `hat` / `openhat` | Bright noise ticks | Grooves (sections do this for you) | |
| `tick` | Tiny bright click | Typed letters, logo letters landing, count-ups, UI ticks | `bright`, `repeat` |
| `click` | Dry mouse click | Cursor clicks on buttons | |
| `blip` | Pitched chirp | UI confirmations, price tags, badges | `from` (Hz) or `note`, `dur` |
| `pop` | Bubbly rising pop | Cards, chips, icons, ears popping in | `from`/`to`, `bright` |
| `typing` | A human burst of keys | A whole typed line in one event | `dur` = typing time |
| `whoosh` | Recorded swoosh (CC0 library; short / medium / long by `dur`), loudest in the middle of `dur` | Just before each cut or camera move (never two within a second) | `dur` 0.25-0.5, `pan` |
| `riser` | Recorded riser, peaking at the end of `dur` | Into a drop, a slam, a logo | `dur` = lead-in |
| `downlifter` | Recorded downlifter, starting on the event | Right after a hit, transitions out | `dur` |
| `impact` | Recorded deep hit, landing on the event | The single biggest moment | `gain` |
| `boom` | Recorded boom, landing on the event | Hero slams, logo lands | `gain` |
| `subdrop` | A short soft hit on the event; `dur` over 2.5 s plays the long cinematic sub drop | Drops, dramatic pauses | `dur`, `gain` |
| `shimmer` | Twinkling high partials | Sparkles, "magic" moments, logo glints | `note`, `dur` |
| `bass` | Synth, sub or finger bass (`tone`) | Bass lines (sections do this) | `note`, `dur`, `bright` |
| `pluck` | Soft plucked tone | Arps, melodies, logo chimes | `note`/`notes`, `dur` |
| `pad` | Sustained chord: warm, strings, choir or glass (`tone`) | Beds, intros, the chord under a slam | `chord` or `notes`, `dur` |
| `lead` | Detuned saw with vibrato | Hooks and melodies | `note`, `dur`, `bright` |
| `bell` | FM bell | End cards, success moments | `note`, `dur` |
| `keys` | Electric-piano tine | Warm chords, lo-fi, calm tutorials | `chord`/`notes`, `dur` |
| `piano` | Felt piano | Chords and tunes under a story | `chord`/`note`, `dur`, `bright` |
| `guitar` | Plucked nylon string | Fingerpicking, strums | `chord`/`note`, `dur` |
| `marimba` | Wooden bars | Light, playful lines | `note` |
| `shaker` / `ride` / `crash` | Shaker, ride, crash cymbals | Movement; a new section | `bright` |
| `rim` / `snap` / `tom` | Rim click, finger snap, tom | Soft backbeats, fills | `kit` |

From PandaStudio 2.1.70 `whoosh`, `riser`, `downlifter`, `impact`, `boom` and `subdrop` play recorded CC0 samples from the bundled sound library (they were synthesized before and sounded cheap), placed so their loudest moment lands where the table says and levelled to the event's `gain`. `from`/`to`/`bright` no longer shape them. Every other sound is still synthesized.

**Every render is mixed and mastered (2.1.70+).** After the score is played, PandaStudio runs a mix & master chain: a 28 Hz rumble cut, corrective EQ toward a full-range balance (two passes; the top shelf can cut fizz by up to 12 dB), bass mono under 120 Hz, a leveler that pulls any moment more than 2.5 dB over its surroundings back down (a sound effect that overpowers the music) and lifts long dips, 2:1 glue compression, a short dark room, then the fades and `master.lufs` / `master.ceiling`. The result reports the EQ moves and the leveler range. So don't fix balance by hand with `gain`: write the arrangement, and let the master balance it. AI music from `media.generate-music` gets a gentle version of the same chain (cuts what is wrong, barely boosts, keeps its dynamics and its loop ending); the untouched download is kept as `<name>.original.<ext>`.


## Recipes

**15-30 s product promo (the PandaCrawl pattern).** Ticks + soft pad under the
opening; three kicks building; a riser into the turn; the slam = `boom + kick
+ snare + pad`; a riser into the groove; a section at the cut tempo with
`four-on-floor`, `16ths` hats, `octave` bass, `updown` arp,
`whooshOnChange: true`; typing ticks on the agent/typing moment; a riser into
the logo; logo = `kick + boom + pad`, ticks on the letters, a rising pluck
arpeggio, a final `blip`. The complete score is at the end of this page.

**App promo from screenshots (20-25 s, the "come together in 3D" brief).**
Tempo first: 100 BPM (beat 0.6 s, bar 2.4 s), 22 s. Hook type 0-2.4; cut to
the assembling Home on the bar at 2.4 (`change` + `hit`, a `rise` into it);
each part locking in on a beat (`pop` + a `chime` on the last one); the typed
prompt as `typing` events; the send click on a beat; cut to the agent editing
in the editor on the bar at 9.6 (`change` + `hit`, a riser into it); the four
feature words every two beats at 14.4, 15.6, 16.8 and 18.0 (`stab` each); a
`stop` for one beat and a `hit` into the end card on the bar at 19.2; a
`chime` on the logo. Sections:
pad-only intro, `half-time` through the assembly, `four-on-floor` under the
editor, pad + bell melody on the end card, all at 100 so they share one grid.

**Launch film (45-90 s).** Several sections, each with its own chords and a
denser groove as energy builds (intro `pad` only, then `half-time`, then
`four-on-floor`); `impact` on each chapter title; `whoosh` on camera moves;
`click` on every cursor click; `typing` on typed lines; `bell` + `shimmer` on
the end card; `fadeOut: 1.5`.

**Shorts hook (0-3 s).** A `subdrop` or `impact` exactly on the first word,
`pop`s on each caption chip, then a `backbeat` section at 100-120 BPM under the
rest at `gain: 0.7` so speech stays clear.

**Calm tutorial / lo-fi bed.** `bpm: 80`, chords like `["Fmaj7","Em7","Dm7",
"Cmaj7"]`, `drums: "half-time"`, `hats: "8ths"`, `bass: "root"`, `pad` on,
`melody` with `sound: "keys"`, `mix: { drums: 0.6 }`, `master.lufs: -18` when
it sits under a voice (the export mixer ducks it further with
`project.set-audio-ducking`).

**A long score (3 minutes and up).** Keep one bpm, one key and one band (the same
`kit`, `bassSound`, `padSound`) from start to end, and change who plays: 8 to
12 bars each of opening (`pad` + `comp: "whole"`), verse (`arp: "broken"`,
soft drums), lift (`bass: "groove"`, fuller drums, a `melody`), breath (pad and
a few chords), then a second verse on another chord order. `fill` into a lift,
`crash` on it. Put the changes on the film's turning points. This is what
`project.compose-soundtrack` does for you, so use it unless you need control.

**Cinematic trailer.** `pad` chords with long `dur` and `reverb: 0.7`, `boom`
on every title, `riser` of 2-4 s into the climax, `impact` on the logo,
`room: 0.9`.

## Tips

- Minor keys (`Am F C G`) read driven and modern; major (`C G Am F`) reads
  bright and friendly; `sus` and `maj7` chords read airy.
- Keep hits sparse: one big moment every 3-5 s. Stacked booms turn to mud.
- A `whoosh` goes 0.1-0.15 s **before** the cut, a `riser` ends **on** the hit
  (`at: "slam-0.5"`, `dur: 0.5`).
- Pan small repeated sounds alternately (`repeat.alternatePan: true`) for
  width; keep kicks, booms and bass centred.
- With a voiceover, generate the voice first, take its line times as cues, and
  keep the music `gain` around 0.6-0.8 under it.

## Worked example: the PandaCrawl 15 s spot

Cues from the edit: wipe 2.4, slam 3.0, price 3.52, features 4.8 (six
features, 1.3 s each), agent typing 11.32, logo 12.95. Groove tempo:
60 / 0.65 = 92.3 BPM, two beats per feature.

```json
{
  "duration": 15, "seed": 3,
  "cues": { "wipe": 2.4, "slam": 3.0, "price": 3.52, "features": 4.8, "agent": 11.32, "logo": 12.95 },
  "events": [
    { "at": 0, "sound": "pad", "notes": ["A2", "E3", "A3", "C4"], "dur": 2.45, "gain": 0.83 },
    { "at": 0.12, "sound": "tick", "gain": 0.72, "repeat": { "count": 7, "every": 0.085, "alternatePan": true } },
    { "at": 0.92, "sound": "kick", "gain": 0.55, "repeat": { "count": 3, "every": 0.24 } },
    { "at": "wipe-0.75", "sound": "riser", "from": 180, "to": 1400, "dur": 0.75, "gain": 0.9 },
    { "at": "wipe-0.45", "sound": "whoosh", "dur": 0.45, "pan": -0.3 },
    { "at": "wipe", "sound": "kick" },
    { "at": "slam-0.45", "sound": "riser", "from": 300, "to": 700, "dur": 0.45, "gain": 0.7 },
    { "at": "slam", "sound": "boom", "dur": 2.2, "gain": 1.1 },
    { "at": "slam", "sound": "snare", "gain": 1.2 },
    { "at": "slam", "sound": "kick", "gain": 1.2 },
    { "at": "slam", "sound": "pad", "notes": ["A3", "E4", "A4", "C5", "E5"], "dur": 1.6, "gain": 1.17 },
    { "at": "price", "sound": "blip", "from": 900, "dur": 0.15 },
    { "at": "price+0.1", "sound": "blip", "from": 1350, "dur": 0.15, "gain": 0.83 },
    { "at": "features-0.5", "sound": "riser", "from": 300, "to": 2400, "dur": 0.5, "gain": 0.9 },
    { "at": "features-0.12", "sound": "whoosh", "dur": 0.3, "gain": 0.8, "pan": 0.5 },
    { "at": "agent", "sound": "tick", "gain": 0.48, "pan": 0.2, "repeat": { "count": 18, "every": 0.021 } },
    { "at": "logo-0.4", "sound": "riser", "from": 400, "to": 3000, "dur": 0.4, "gain": 0.7 },
    { "at": "logo", "sound": "kick", "gain": 1.2 },
    { "at": "logo", "sound": "boom", "from": 60, "to": 30, "dur": 2.0, "gain": 0.8 },
    { "at": "logo", "sound": "pad", "notes": ["A2", "A3", "E4", "A4", "B4", "E5"], "dur": 2.05, "gain": 1.33 },
    { "at": "logo+0.17", "sound": "tick", "gain": 0.48, "repeat": { "count": 10, "every": 0.03 } },
    { "at": "logo+0.55", "sound": "pluck", "note": "A5", "dur": 0.9, "gain": 0.41, "pan": -0.3 },
    { "at": "logo+0.64", "sound": "pluck", "note": "C6", "dur": 0.9, "gain": 0.41, "pan": -0.1 },
    { "at": "logo+0.73", "sound": "pluck", "note": "E6", "dur": 0.9, "gain": 0.41, "pan": 0.1 },
    { "at": "logo+0.82", "sound": "pluck", "note": "A6", "dur": 0.9, "gain": 0.41, "pan": 0.3 },
    { "at": "logo+0.93", "sound": "blip", "from": 1760, "dur": 0.6, "gain": 0.83 }
  ],
  "sections": [
    { "from": "features", "to": 12.6, "bpm": 92.3077, "chords": ["Am", "F", "C", "G", "Am", "F"],
      "chordBeats": 2, "drums": "four-on-floor", "hats": "16ths", "bass": "octave",
      "arp": "updown", "arpRate": "16ths", "whooshOnChange": true }
  ],
  "master": { "fadeOut": 0.45, "drive": 1.3 }
}
```
