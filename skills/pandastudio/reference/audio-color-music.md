<!-- Part of the pandastudio skill. Detail relocated from SKILL.md for progressive disclosure. -->

# Audio cleanup, background audio, music, color (LUT)

### Enhance voice (`audio.enhance`): the one cleanup step

```bash
# Check clipStates first: skip clips that already have voiceEnhanced
JOB=$(pandastudio audio.enhance --id=$ID --json | jq -r '.data.jobId')
pandastudio job.wait --id=$JOB --timeoutMs=900000 --json
# -> data.result.results[i]: { clipId, source, strength, path, denoiser,
#      denoiserReason, echo, restored, before, after, warnings }
# -> each source gets a sibling .enhanced-<strength>.<id>.wav; preview and export use it
```

One chain does everything: noise removal, coughs and bumps out of pauses,
mouth-click repair, broadcast tone match, boom control, level riding, de-esser,
quieter pauses, -16 LUFS / -1 dBTP. Very quiet speech is lifted by the input
normalize and the leveller (there is no separate boost step any more). The final
limiter never takes more than 4 dB off a peak (6 dB on Strong; 2.1.84+): a
quiet take with loud peaks (a live-music clip, a shouted word) lands under -16
LUFS instead of being squashed into crackle, and the export's own loudness
step finishes the level. A user who hears crackle from an older enhance: run
Enhance voice again after updating.

| Option | Use it when |
|---|---|
| `--strength=light` (default) | Almost always: noise removal that keeps a little room between phrases, gentle automatic echo reduction (only in echoey rooms), gentle level and tone. With Studio mic sound (on by default on Apple silicon) this is the best-sounding setup. |
| `--strength=natural` | The user asks for fuller processing: the full studio chain with quieter pauses. |
| `--strength=strong` | Only when the user asks for punchy broadcast sound: closer tone match, tighter level riding, deeper pauses. Never pick it yourself. |
| `--keepBackground=true` | Vlogs, travel, ambience, live music: the room is part of the video. Skips noise removal, the event remover and the pause expander; level, tone and loudness still run. |
| `--echo=true` | Rarely. Enhance voice already removes room echo with the Studio AI model; only use `--echo` when the result reports the model did not run (fallback) (`denoiser: deepfilternet3`, or `--keepBackground`) and the user mentions echo / reverb. When the model runs, echo is skipped (`echoSkipped: "ai-model-removes-echo"`). Light reduces echo by itself (a gentle automatic stage, reported as `echo.auto: true`), so `--echo` changes nothing there unless `--keepBackground`. Off by default. |
| `--restore` (leave unset) | Studio mic sound. Unset = ON on Apple silicon with macOS 14+ (TF-Restormer, about half the recording's length), off on Windows and Intel Macs. `--restore=false` only when the user asks; it is the fast option for long podcasts (two 44-min tracks: about 1 h with Studio mic sound, about 16 min without), so offer it when the reply's `estimate.advice` says so. `--restore=true` forces it on Windows / Intel Macs for thin laptop / phone / call audio. |
| `--dryRun=true` | Only the sources and the time estimate (`estimate.estimatedMs`, `withoutRestoreMs`, `advice`); nothing is enhanced. Every real run returns the same `estimate` next to its `jobId`. |
| `--reference=<clipId or file>` | Two takes or two speakers should sound alike. |
| `--off=true` | Back to the original audio. |

- Every run processes the ORIGINAL media and replaces the previous result, so
  re-running with other options never stacks processing.
- The noise-removal engine is automatic: the studio model (MossFormer2) once
  the app has downloaded it in the background, DeepFilterNet3 before that or
  if it fails. The result names it (`denoiser`, `denoiserReason`).
- Echo: when a result has `echoSkipped`, relay its `echoSkippedReason` and do
  not retry with `--echo`. When Reduce echo did run (fallback), verify from `echo.decayBeforeMs` / `echo.decayAfterMs` (typically about
  half). `echo.rt60Ms` above ~600 means a very live room: tell the user it helps
  but can't fully fix it, and suggest soft furnishings or a closer mic.
- Measured on real takes (60 s, before -> after): every strength lands at
  -16.1 LUFS / -1.1 dBTP; speech over pauses rises from ~41-47 dB to ~54-59 dB
  (Light ~54-58, Natural ~53-59, Strong ~55-57); tone deviation from the
  broadcast target falls from ~5-6 dB to ~2.7-4.1 (Light), ~1.8-2.4
  (Natural), ~1.6-2.0 (Strong).
- In the app: Audio panel -> Enhance voice.

Compatible aliases (older recipes): `audio.clean` = `audio.enhance
--strength=light` (`--echo` passes through under the same rule, `--normalize` is ignored; clips
already enhanced are skipped unless `--clipId` is given); `audio.reset-clean`
= `--off` on every source.

Loudness only, no other processing:
```bash
pandastudio audio.normalize --id=$ID --clipId=clip-1 --targetLufs=-16 --json
# Async: job.wait. Skips an enhanced clip (it is already at -16 LUFS).
```
`audio.probe --id=$ID` reports active-track `integratedLufs` and `tooQuiet`;
null loudness means silent or measurement unavailable. Probe measures the audio
file, before clip volume/keyframes and the music mix.

### Original voice: Enhance voice off for a stretch

```bash
pandastudio project.add-original-voice --id=$ID --atMs=42000 --durationMs=8000 --json
# -> { regionId: "enhance-off-1", ... }  (editor.enhanceOffRegions)
pandastudio project.remove-original-voice --id=$ID --regionId=enhance-off-1 --json
```
- The main track plays its ORIGINAL audio inside the region (the enhanced WAV
  everywhere else). Only clips with Enhance voice applied change; with nothing
  enhanced the result carries a `warning` and the region does nothing yet.
- Edited-timeline ms, anchored like a mute region (it follows its words through
  later cuts). Mute regions still win: a muted stretch stays silent.
- Export parity: the enhanced track is muted over the region and the clip's own
  audio is laid over it from the same source position, with the clip's volume,
  the voice bus and the main voice FX rack, so preview and export match.
- Typical use: a reaction recording where Enhance voice ate the video playing in
  the room, a laugh, or a sound effect the denoiser treats as noise.
- Recordings made with the mic AND System audio no longer need it for the
  computer's sound: Enhance voice cleans the mic stem only and mixes the system
  audio back untouched (`systemAudioKept: true` in the result).

### Even out levels (`audio.even-out-levels`): balance the whole edit

Enhance voice evens the level inside one recording; this evens the levels
BETWEEN every source: main-track clips recorded at different gains,
voiceovers, music, sound effects and unmuted overlay videos. Each is measured
on the file it plays (the enhanced file once Enhance voice has run), then:
speech lands at -16 LUFS, music sits `musicBelowVoiceDb` under it (default 8)
and ducks under every voice (wordless voiceovers get their speech detected,
so the music ducks under them too), short sound effects (accents) sit
`sfxBelowVoiceDb` under it (default 4) and ambience (a sound effect that loops
or plays 8 s or longer: rain, room tone, crowd) sits `ambienceBelowVoiceDb`
under it (default 14), with an 80 Hz high-pass added to ambience that has none
(`highPassAmbience=false` to skip). A track's own Gain effects (its FX rack;
the main track's rack for clips) count as part of its level, so a sound already
turned up or down isn't corrected twice. When the volume (max 2, +6 dB) can't
lift a quiet audio track far enough, the rest goes onto that track's Gain
effect (its last one, or a new one, up to +12 dB). Muted (volume 0) and silent
sources are left alone; keyframed volumes keep their shape. One call, one undo step in the editor (the Audio
tab's Even out levels button does the same).

Sound effects of any length get a real level, including clicks and hits
under 0.4 s (2.1.104 and later; before that they read as silent and were
skipped). `peakMs` and `lufs` from `asset.list-sounds` are for timing and
choosing a sound, not for levelling: after placing sounds, run
`audio.even-out-levels`. Never `audio.normalize` a sound effect or music.

```bash
# Run after Enhance voice and after adding voiceovers / music, before export
pandastudio audio.even-out-levels --id=$ID --json
# -> { changes: [{ target: "clip"|"audio"|"overlay", id, name,
#      role: "voice"|"music"|"accent"|"ambience", lufs, volumeBefore,
#      volumeAfter, changeDb, rackGainDb?, highPassHz?, shortByDb? }],
#      skipped: [...], duckingAdded: ["audio-2"],
#      targets: { voiceLufs, musicLufs, sfxLufs, ambienceLufs } }
# See the plan without changing anything
pandastudio audio.even-out-levels --id=$ID --dryRun=true --json
# Music further under the voice; leave ducking as it is
pandastudio audio.even-out-levels --id=$ID --musicBelowVoiceDb=12 --duckMusic=false --json
# Ambience even further back, accents a little lower, no high-pass
pandastudio audio.even-out-levels --id=$ID --ambienceBelowVoiceDb=16 --sfxBelowVoiceDb=6 --highPassAmbience=false --json
```

`shortByDb` on a change = still that far below the level at full volume and
full Gain effect (clips can't take a Gain effect of their own: the main track
shares one rack, so a quiet clip stops at volume 2, +6 dB): suggest Enhance voice on that clip, then run it
again. Prefer this over setting clip volumes one by one; use per-clip volume
below only for a deliberate exception afterwards.

### Per-clip volume (balance loudness across clips)

Each main-track clip carries a linear audio **gain**: `1` = original level (the
default), `0` = silent, `2` = +6 dB. Use it to balance recordings that were
captured at different levels — e.g. a quiet second take next to a loud first
one — without touching the audio files. Applied in preview AND both export
paths, so what you hear is what exports.

```bash
# Boost clip 2 and clip 3 (0-based indices → clipIndex 1 and 2) to +6 dB.
pandastudio project.set-clip-volume --id=$ID --clipIndex=1 --volume=1.5 --json
pandastudio project.set-clip-volume --id=$ID --clipIndex=2 --volume=1.5 --json

# Or address a clip by id (from project.read → clipStates[].clipId):
pandastudio project.set-clip-volume --id=$ID --clipId=clip-2 --volume=0.6 --json

# Silence a clip's audio entirely (keeps the video):
pandastudio project.set-clip-volume --id=$ID --clipIndex=0 --volume=0 --json

# Reset a clip back to its original level:
pandastudio project.set-clip-volume --id=$ID --clipIndex=1 --volume=1 --json
```

- `volume` is clamped to `[0, 2]`. `volume=1` clears the override.
- Identify the clip by `clipIndex` (0-based, matching `project.read`'s
  `clipStates` order) OR `clipId`. `project.read` surfaces the current gain as
  `clipStates[i].volume` — but only when it's off the default `1`.
- This is continuous per-clip gain, distinct from muting an overlay. There is
  no shell/ffmpeg workaround needed — never write a re-leveled WAV to disk for
  this; the verb does it non-destructively.

### Adding background audio to any project

Audio overlays are **first-class timeline regions** — they can be dragged,
trimmed, and have an in-point into the source file, just like video clips.
Waveform peaks are extracted automatically when you add an overlay so the
timeline UI can render a real waveform.

```bash
# 1) Simple: play the full file from t=0 at 60% volume
pandastudio project.add-audio --id=$ID \
  --audioPath=/path/to/music.mp3 --volume=0.6 --json
# → { overlayId: "audio-1" } — durations are probed automatically

# 2) Position on the timeline: play from 2s–17s of the edited timeline
pandastudio project.add-audio --id=$ID \
  --audioPath=/path/to/music.mp3 \
  --startMs=2000 --endMs=17000 --volume=0.55 --json

# 3) Trim into the source: start playback at the 4s mark of the source file,
#    play 13 seconds of it, positioned at 2s on the edited timeline.
pandastudio project.add-audio --id=$ID \
  --audioPath=/path/to/music.mp3 \
  --startMs=2000 --endMs=15000 --sourceStartMs=4000 \
  --volume=0.55 --json

# 4) Change timing later (drag + trim without removing)
pandastudio project.update-region --id=$ID \
  --regionType=audio-overlay --regionId=audio-1 \
  --startMs=5000 --endMs=20000 --sourceStartMs=2000 --volume=0.7 --json
# Fades on a placed track: same names as add-audio (ms; 0 or null removes).
# MCP: project_update_region { regionType: "audio-overlay", regionId: "audio-1",
#      patch: { fadeIn: 500, fadeOut: 2000 } }  (fadeInMs / fadeOutMs also work)
pandastudio project.update-region --id=$ID \
  --regionType=audio-overlay --regionId=audio-1 --fadeIn=500 --fadeOut=2000 --json

# 5) Remove (a transcribed voiceover's words go with it → { transcriptWordsRemoved })
pandastudio project.remove-audio --id=$ID --overlayId=audio-1 --json
# or: pandastudio project.remove-region --regionType=audio-overlay --regionId=audio-1
```

**Arg precedence for duration** (matches the primitive):

1. Explicit `--endMs` — always wins
2. Legacy `--maxDurationMs` — `endMs = startMs + maxDurationMs`
3. `--durationMs` fallback
4. Probed real file duration (when nothing else is specified)

**Fades** — `--fadeIn` / `--fadeOut` (ms) add a ramp at the overlay's audible
start / end; the export mixer applies them (`afade`). `project.update-region`
takes the same `fadeIn` / `fadeOut` names on a placed track. Fade-out needs a bounded
overlay (`endMs`/`maxDurationMs` set) so the end time is known; it's ignored on an
uncapped full-length overlay. Use a fade-out on the final music region so the bed
doesn't cut off hard, and short (~500ms) fades at a loop seam to hide the join.

**Ducking music under the voice** — `project.set-audio-ducking` lowers a music
overlay automatically while someone speaks and brings it back up in the
pauses. The voice is the main track's transcript words plus any transcribed
voiceover (default), or detected speech (`--source=energy`, for footage
without a transcript). Speech is measured once per clip and stored on it; with
a transcript it also trims each word to where it is actually voiced
(speech-to-text stretches a sentence's last word over the pause after it). The
ramp down (`attackMs`) finishes as the voice starts, so the first syllable is
already clear; pauses shorter than attack + release + 400 ms stay ducked, so
the music only surfaces in real breaks (no pumping between phrases).
Deleted words and mute regions don't duck (nothing is heard there).

```bash
# Music bed ducked 12 dB under the voice (defaults: attack 150, release 400)
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 --json
# Deeper, slower duck
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 \
  --amountDb=18 --attackMs=250 --releaseMs=800 --json
# No transcript? Duck under detected speech instead
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 --source=energy --json
# Off (keeps the settings) / remove entirely
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 --enabled=false --json
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 --remove=true --json
# Or duck from the start when adding the music
pandastudio project.add-audio --id=$ID --audioPath=$MUSIC --volume=0.3 --ducking=true --json
```

Set the music `volume` for the pauses (e.g. 0.25-0.35); ducking takes it
`amountDb` lower under speech. Stored as `audioOverlays[].ducking`
(`{enabled, amountDb, attackMs, releaseMs, source}`).

### Bleeps: censor a word without cutting it

When the user wants a word (a swear, a name, a number) hidden but the moment
kept, BLEEP it instead of deleting it. The words stay in the video, their
audio is silenced, a tone of exactly their length plays over them (a 380 ms
word gets a 380 ms bleep) and captions mask them ("damn," shows "d***,").
Same as right-click -> Bleep in the editor's transcript.

```bash
pandastudio transcript.search --id=$ID --query="damn" --json      # find the word ids
pandastudio project.add-bleep --id=$ID --wordIds='["w-212"]' --json
#   -> { bleepIds: ["bleep-1"], bleeps: [...] }
pandastudio project.add-bleep --id=$ID --wordIds='["w-40","w-41"]' --sound=retro --volume=0.4
pandastudio project.add-bleep --id=$ID --startMs=12400 --endMs=12900   # audio not in the transcript
pandastudio project.update-bleep --id=$ID --bleepId=bleep-1 --nudgeStartMs=20   # start 20 ms earlier
pandastudio project.update-bleep --id=$ID --bleepId=bleep-1 --sound=silence      # mute only, no tone
pandastudio project.remove-bleep --id=$ID --wordIds='["w-41"]'   # un-bleep one word
pandastudio project.remove-bleep --id=$ID --bleepId=bleep-1
```

- **Sounds:** `tv` (the classic 1 kHz bleep, default), `low`, `high`,
  `retro` (8-bit square), `silence` (mute only). `volume` 0-1, default 0.5.
- **Words, not times:** adjacent words become one bleep (cut words between them
  don't split it); separate runs become separate bleeps. Each bleep gets 30 ms
  of padding each side (`--padMs`, or `--padStartMs/--padEndMs`) so the word's
  start and end don't leak. It is anchored on its words, so later cuts
  elsewhere keep it on them. Overlapping bleeps merge.
- **Timing slightly off?** Word timings can miss by a few tens of ms. Render
  or listen, then nudge: `--nudgeStartMs` (+ = earlier start) and
  `--nudgeEndMs` (+ = later end), 20 ms at a time.
- **Captions:** `--mask=stars` (default) or `--mask=none` to leave the text.
- Bleeps live in `editor.muteRegions` with a `bleep` field (sound, volume,
  mask, wordIds, padding). `project.remove-mute-region --regionId=bleep-1`
  also removes one. Bleep AFTER the cutting passes (fillers, silences), like
  captions.

### Volume keyframes (automation over time)

Any main-track clip (`--target=clip`) or audio overlay (`--target=audio`:
music, voiceover, SFX) can carry a VOLUME curve: keyframes of absolute volume
0-2 (1 = original level) with the shared easing library between them. While a
track has keyframes they replace its static volume; fades, mute regions and
ducking still multiply on top. Preview and export play the same curve.

- **Clip keyframe times are the clip's SOURCE ms** (the transcript's clock), so
  a keyframe stays on its sound when words are deleted or a speed region is
  added. Map an edited time first with `timeline.edited-to-source`.
- **Audio keyframe times are ms from the overlay's start**, so moving the
  overlay moves its curve.

```bash
# Music: swell in over the intro, sit under the talk, rise for the outro
pandastudio project.set-volume-keyframes --id=$ID --target=audio --regionId=audio-1 \
  --keyframes='[{"timeMs":0,"volume":0.6},{"timeMs":4000,"volume":0.15,"easing":"linear"},{"timeMs":52000,"volume":0.15},{"timeMs":56000,"volume":0.6}]' --json

# One keyframe at a time (returns keyframeId); same time = change it
pandastudio project.add-volume-keyframe --id=$ID --target=audio --regionId=audio-1 \
  --timeMs=30000 --volume=0.05 --easing=ease-in-out --json
pandastudio project.remove-volume-keyframe --id=$ID --target=audio --regionId=audio-1 \
  --keyframeId=vk-3 --json

# Clip audio: dip a loud laugh (clip SOURCE ms 61200-62400) to 30%
pandastudio project.set-volume-keyframes --id=$ID --target=clip --clipIndex=0 \
  --keyframes='[{"timeMs":61000,"volume":1,"easing":"linear"},{"timeMs":61200,"volume":0.3,"easing":"hold"},{"timeMs":62400,"volume":1}]' --json

# Clear the curve (back to the static volume)
pandastudio project.set-volume-keyframes --id=$ID --target=audio --regionId=audio-1 --keyframes='[]' --json
```

**Media overlay videos' own sound** (a b-roll or screen clip placed as an
overlay, unmuted with `project.update-region --regionType=overlay --regionId=<id> --muted=false`) takes the same
automation with `--target=overlay --regionId=<mediaOverlayRegions id>`:
volume keyframes (ms from the overlay start) and
`project.set-audio-ducking --target=overlay --regionId=...` to sit it under
the narration. Mute regions do NOT silence it: they mute only the main track
(the recording), so mute the mic under a demo clip and the clip keeps its own
sound. To silence the overlay too, set `--muted=true` or a volume keyframe.

Fields: `timeMs` (required), `volume` (required, 0-2), `easing` (linear | hold
| ease-in | ease-out | ease-in-out | back | elastic | bezier |
ease-in-out-cubic | smooth-out | smooth-pan; default ease-in-out), `bezier`
(with easing bezier). Unknown fields, out-of-range values, two keyframes at
one time, and times past the track's end are rejected. Stored as
`volumeKeyframes` on the clip / audio overlay. For a simple fade at the
overlay's start/end, `fadeIn` / `fadeOut` are still the shortest path; for a
whole-clip level, `project.set-clip-volume`.

Audio overlays are exported automatically — you don't need to do anything
extra in `export.start`.

### Bundled background music — browse and add in one step

PandaStudio ships with royalty-free background music tracks you can drop into
any project without sourcing external files. Every track carries **`intents`**
(agent-routing hints) and **`recommendedFor`** (destinations) — match on
`intents` first when picking a track; use `mood` and `category` as tiebreakers.

```bash
# 1. List all bundled tracks — each has id, title, category, mood, durationMs,
#    intents[], recommendedFor[], absolutePath
pandastudio asset.list-music --json | jq '.data.tracks'
```

**Licence (say this if the user asks; never send them to check):** the bundled
tracks are included with PandaStudio and may be used in any video the user
makes with it, personal or commercial, including paid ads on any platform, with
no attribution and no extra fee. They may not be resold or redistributed as
standalone music. `asset.list-music` returns the same statement as `license`.
Music made with `media.generate-music` runs on the user's own Replicate account
under Google's terms for Lyria output.

**Current library (v4):**

| id | category | mood | intents | recommendedFor |
|---|---|---|---|---|
| `driving-promo` | electronic | energetic | product_video, promo, intro, outro, product_reveal, kinetic_text, motion_graphics | youtube-long, shorts, linkedin |
| `corporate-underscore` | corporate | neutral | generic, background, under_voiceover, explainer, tutorial, saas_walkthrough, default | youtube-long, linkedin, loom |
| `uplifting-inspirational` | cinematic | uplifting | promo, intro, brand_story, testimonial, explainer, motion_graphics | youtube-long, linkedin, shorts |
| `chill-lofi` | lofi | calm | vlog, lifestyle, day_in_life, ambient_underscore, background | youtube-long, shorts |
| `cinematic-build` | cinematic | dramatic | intro, cinematic, reveal, product_reveal, ambient_underscore, motion_graphics | youtube-long, shorts |
| `bright-playful` | pop | happy | promo, vlog, kinetic_text, social, intro | shorts, youtube-long, linkedin |
| `launch-pulse` | electronic | confident | product_video, promo, product_launch, motion_graphics, product_reveal, saas_walkthrough, no_voiceover | youtube-long, linkedin, shorts |
| `quiet-launch` | electronic | calm | product_video, promo, product_launch, motion_graphics, explainer, under_voiceover, no_voiceover | youtube-long, linkedin, loom |

**Intent → track selection (use unless the user specifies a track):**

- Product video / product demo / product reveal / promo → `driving-promo`
- Kinetic text / motion graphics / energetic YouTube **intro** or **outro** → `driving-promo` (trim to length)
- Big cinematic reveal / problem framing / dramatic intro that builds → `cinematic-build`
- Brand story / testimonial / motivational feature highlight → `uplifting-inspirational`
- Tech review / tutorial / explainer / SaaS walkthrough / under-voiceover bed → `corporate-underscore`
- Vlog / day-in-life / lifestyle / behind-the-scenes → `chill-lofi`
- Fun / lighthearted promo / social clip → `bright-playful`
- **Motion-graphics product launch film, promo or ad (with or without voiceover)** → compose it with `media.compose-soundtrack` (see "Composed soundtracks" below); that is the default. Only if the user wants a library track: `launch-pulse` (the bed carries the cut) or `quiet-launch` when the film is quieter and more considered. Both run ~33s, so loop or repeat them for a longer film, and mix so the finished export lands near -18 LUFS with peaks at or under -1 dBFS.
- Anything else / don't-know / "just add music" → `corporate-underscore` (neutral default)
- **LinkedIn / Loom:** prefer `corporate-underscore` (neutral, won't distract from message) — only use `driving-promo` or `bright-playful` when the brief is explicitly promo/reveal/fun

```bash
# 2. Pick by intent and add to project (agent-friendly filter)
MUSIC=$(pandastudio asset.list-music --json \
  | jq -r '.data.tracks[] | select(.intents | index("product_video")) | .absolutePath' \
  | head -1)

pandastudio project.add-audio --id=$ID \
  --audioPath="$MUSIC" --volume=0.3 --fadeIn=500 --fadeOut=500 --json
```

Among tracks that match an intent, rotate between variants (`-a` and `-b`) or
pick by `durationMs` closest to what the project needs. Never pick by filename
— always query `asset.list-music` so new tracks get picked up automatically.

### Composed soundtracks: music + SFX locked to the edit

For promos, launch films, intros and motion pieces, compose the soundtrack
instead of choosing one: `media.compose-soundtrack` renders music, beats and
effects from a score written on the edit's own cues, so every hit lands on its
moment and cuts fall on beats. Local, no key, ~2 s per minute. Full method,
format and recipes: [soundtrack.md](soundtrack.md). For a talking head, tutorial
or narrated film of any length, `project.compose-soundtrack` writes the music
from the edit (`--palette` picks the band, `--newTune=true` another piece). The
library below is there when the user wants a finished track.

### Custom music — generate an original track (Lyria 2)

When the bundled library doesn't cover what the user wants (a specific genre,
mood, or instrument combination), generate an original instrumental track with
`media.generate-music` (Replicate / Google Lyria-2). The bundled library is the
faster default for common moods — reach for generation only when the user asks
for something specific/custom. Requires Replicate to be connected (Settings →
Integrations → Connectors). Output is instrumental only, ~30s, 48kHz stereo: under a
longer video place it with `--loop=true` (it repeats to the track's end, in preview and
export alike). Runs bill the user's Replicate account: generate when asked, not
speculatively. The user does the same in the editor: Audio tab → Generate music
(describe, avoid, seed; listen; add under the whole video, looping, or
at the playhead).

```bash
# Describe genre, mood, instruments, tempo, use-case. Returns { audioPath, durationMs }.
RES=$(pandastudio media.generate-music \
  --prompt="upbeat lo-fi hip hop with mellow piano and soft vinyl crackle, relaxed, for a coding montage" \
  --negativePrompt="vocals, harsh, distortion" --json)
MUSIC=$(echo "$RES" | jq -r '.data.audioPath')
DUR=$(echo "$RES" | jq -r '.data.durationMs')

# A bed under the whole video: loop the ~30 s clip to the end, duck under speech.
pandastudio project.add-audio --id=$ID --audioPath="$MUSIC" --startMs=0 \
  --endMs=$VIDEO_MS --loop=true --volume=0.35 --ducking=true \
  --fadeIn=500 --fadeOut=2000 --json
```

Canonical custom-music loop: `media.generate-music` → `project.add-audio`. Pass a
`seed` for reproducible results. The overlay keeps what it was made from
(`audioOverlays[].generatedFrom`: prompt, avoid, seed):
**to change it, regenerate in place** with `media.regenerate-music --id
--regionId=audio-N [--prompt / --negativePrompt / --seed / --newSeed=true]` (paid run; keeps start,
level, fades, ducking; a looping bed keeps its window). Toggle looping on a placed
track with `project.update-region --regionType=audio-overlay --regionId=audio-N
--patch='{"loop":true}'` (needs the file's length, stored by add-audio).

Lyria is the only music model. Meta's MusicGen was removed because its weights are
CC-BY-NC-4.0 (non-commercial): `--model=musicgen`, `--reference`, `--continuation` and
`--durationSec` return an error (`MUSICGEN_REMOVED`). To match a track the user has, describe
its character in `prompt` (tempo, instruments, how busy it is); for a bed longer than ~30 s,
loop the Lyria clip. Tracks made with MusicGen earlier still play; regenerating one makes a
Lyria take from its description.

### Cutting to the beat (beat markers, snapping, place-on-beats)

Beats are detected locally (spectral-flux onsets, tempo by autocorrelation with
a tempo prior, dynamic-programming beat tracking, each beat refined to its
attack; downbeats from low-frequency accents, 4/4 assumed) and cached per audio
file, so the same song in many projects is analysed once.

```bash
# The music bed's beats on the edited timeline (follows trim, in-point, loop).
pandastudio audio.detect-beats --id=$ID --regionId=audio-1 --json
# -> { tempoBpm: 118.4, beatsMs: [512, 1019, ...], downbeatsMs: [...], confidence: 0.83 }

# A photo montage that changes every other beat across the whole song.
pandastudio project.place-on-beats --id=$ID \
  --paths='["/abs/p1.jpg","/abs/p2.jpg","/abs/p3.jpg","/abs/p4.jpg"]' --every=2 --json

# Retime B-roll already on the timeline to the bar lines between 10 s and 30 s.
pandastudio project.place-on-beats --id=$ID --regionIds='["overlay-7","overlay-9"]' \
  --every=4 --fromMs=10000 --toMs=30000 --json
```

- Choosing `every`: 1 for a fast hype cut (or tempos under ~90 BPM), 2 as the
  default, 4 (every bar, from a downbeat) for calm, cinematic pacing.
- Graphics and cuts by hand: take times from `audio.detect-beats` and pass them
  as `atMs` (motion graphics, zooms, transitions, `project.split-clip`).
- Looping beds repeat their beats on every loop; a trimmed bed's beats move with
  its in-point. User music always plays at 1x.
- `confidence` under ~0.2 or no beats: the track has no steady pulse (speech,
  ambience, rubato piano). Don't force cuts to it.
- Editor parity: the timeline's "Beats" toggle shows the markers (downbeats
  brighter); dragging, resizing or adding items, moving the playhead and
  splitting snap to them (Alt/Option drags freely); the music track's inspector
  has "Place on beats" (every beat / 2 / bar) for the pictures and clips over
  the track.

### Color grading from numbers (Color panel, 2.1.100+)

Every clip layer has ONE grade (the editor's Color section): exposure, white
balance, contrast, tone ranges, lift / gamma / gain / offset wheels, curves,
HSL ranges, saturation / vibrance and a look with a strength. It renders the
same in preview, render-frame and export. Never grade by eye from a guess:
measure, change, measure again.

```bash
# 1. Measure (read only). p50 ~0.40-0.50 = well exposed; p95-p5 ~0.65-0.85 = full range;
#    cast.temperature / cast.tint near 0 = neutral greys; issues[] says what is off.
pandastudio project.analyse-color --id=$ID --json
# -> { clips: [{ clipId, grade, source: {luma, mean, cast, saturation, clipped}, graded: {...}, issues }] }

# 2a. Auto: exposure, contrast, temperature, tint from the measured frame (looks stay)
pandastudio project.auto-color --id=$ID --json          # every video clip
# 2b. Two cameras / takes that should match: grade one, then match the rest to it
pandastudio project.match-color --id=$ID --referenceClipId="$HERO" --json

# 3. Creative grade: patch only what you name (null clears a field)
pandastudio project.set-clip-grade --id=$ID --clipId="$CLIP_ID" \
  --patch='{"look":{"id":"cinematicTealOrange","strength":0.5},"gain":{"x":0.1,"y":0.05,"l":0},"hsl":{"orange":{"sat":-0.1}}}' --json
# Copy one clip's grade to others / every clip
pandastudio project.set-clip-grade --id=$ID --fromClipId="$HERO" --json
# Clear
pandastudio project.set-clip-grade --id=$ID --clipId="$CLIP_ID" --reset=true --json
```

- Wheels: `{x, y}` pushes toward a hue (0 deg red, 120 green, 240 blue), `l`
  darker / brighter; lift = shadows, gamma = mid tones, gain = highlights.
  Small moves (0.05-0.15) read as a grade; 0.3+ is a strong tint.
- Skin sits in the orange HSL band: keep `orange.hue` within +-0.15.
- `--target=camera` grades the camera of a screen + camera clip on its own.
- Check after with `project.analyse-color` (graded vs source) and a
  `project.render-frame`.
- `set-clip-color` and `set-clip-lut` below still work and write the same
  grade (correction -> exposure / contrast / saturation / temperature, LUT ->
  look).

### Color correction (fix the footage first)

A LUT preset is a creative *look*. It can't rescue footage shot with a flat or log
picture profile (mirrorless / cinema cameras), which looks grey and washed out:
correct that first, then grade.

```bash
# One-click correction for flat camera footage (contrast +0.5, saturation +0.55,
# brightness +0.06, warmth +0.2)
pandastudio project.set-clip-color --id=$ID --clipId="$CLIP_ID" --preset=flat-footage --json
# → { path, revision, clipId, colorCorrection }

# Fine-tune single controls (each -1..1, 0 = unchanged). Merges with what's set.
pandastudio project.set-clip-color --id=$ID --clipId="$CLIP_ID" --warmth=0.35 --json

# Then add the look on top, usually at a lower intensity
pandastudio project.set-clip-lut --id=$ID --clipId="$CLIP_ID" --lutPreset=warmSunset --lutIntensity=0.6 --json

# Clear the correction
pandastudio project.set-clip-color --id=$ID --clipId="$CLIP_ID" --reset=true --json
```

**Camera and screen are graded separately (v1.89.4+).** `set-clip-color` and
`set-clip-lut` take `--target=screen` (default) or `--target=camera`. A camera
grade only touches the camera layer (card, side panel, full-frame beats), so a
warm or black-and-white presenter never tints the screen recording:

```bash
pandastudio project.set-clip-color --id=$ID --clipId="$CLIP_ID" --target=camera --preset=flat-footage --json
pandastudio project.set-clip-lut --id=$ID --clipId="$CLIP_ID" --target=camera --lutPreset=warmSunset --lutIntensity=0.5 --json
```

In the editor the grade panel has a Screen / Camera switch.

Order is fixed: correction, then LUT, in both preview and export. When footage
looks grey or flat in a frame check, reach for `--preset=flat-footage` before
picking a LUT.

### Camera filters (one-tap looks + touch up on the person)

A camera filter is what meeting apps and creator tools call a filter: a named
look for the person on camera, at an intensity, plus touch up (edge-preserving
skin smoothing: skin is softened, eyes, brows, hair and edges stay sharp).
Use it when the user asks for a filter, a warmer / cooler / softer / B&W look
on themselves, or skin smoothing. PandaStudio 2.1.67 and later.

```bash
# Every clip with a person on camera (the usual call)
pandastudio project.set-camera-filter --id=$ID --look=warm --json
# → { path, revision, changed: [{ clipId, layer: "camera"|"screen", filter }] }

# Softer, with touch up; one clip only
pandastudio project.set-camera-filter --id=$ID --clipId="$CLIP_ID" --look=soft --intensity=0.7 --smooth=0.4 --json

# Touch up only (no look), then remove everything
pandastudio project.set-camera-filter --id=$ID --look=none --smooth=0.35 --json
pandastudio project.set-camera-filter --id=$ID --reset=true --json

# Podcast: one person only (index 0 = main source, speaker id, or label)
pandastudio project.set-camera-filter --id=$ID --clipId="$CLIP_ID" --participant=guest-2 --look=film --json
# → changed: [{ clipId, participant: "guest-2", filter }]
```

Looks (`asset.list-camera-filters`): natural (gentle lift + light smoothing),
warm, cool, vivid, soft (diffusion + smoothing + glow), studio (contrast,
warmth, subtle vignette), film (faded, grain, vignette), bw.

- Where it goes (target auto): the camera layer of a screen + camera clip; the
  main video of a camera-only recording or imported footage; every person of a
  podcast clip (2-4 people, every layout: pair, grid, screen-share strip).
  `--participant` sets one person (omit clipId: that person on every podcast
  clip). A podcast recorded with filters picked in the studio arrives with
  each person's filter already set (files stay raw). A screen recording without a camera fails with a
  clear error; `--target=screen` forces the main video.
- Order on a layer: grade (set-clip-color, then set-clip-lut), then the
  filter (touch up first, then the look), then adjustment layers scoped to
  that layer. Fix flat footage before choosing a look.
- Merges: given fields win, the rest stay; `--look=none` drops the look and
  keeps touch up.
- Recorder: `recording.set-camera-filter --look=… [--smooth]` sets the filter
  shown live in the camera preview (also the wand button on the preview). The
  recorded files are never filtered; the recording's clip starts with it.
- `smooth` is also an adjustment-layer effect (`project.add-adjustment
  --smooth=0.4 --clipId --layer=camera`) for touch up over a time span.
- Verify with `project.render-frame` on a frame with the face.

### Color grading clips (LUT presets)

Every clip can have a non-destructive cinematic color grade applied. Grades are
applied both in the preview (CSS filter) and baked into the final export (FFmpeg).

```bash
# 1. List available LUT presets
pandastudio asset.list-luts --json | jq '.data.presets'

# Available presets:
# none | cinematicTealOrange | cinematicShadowBlue | filmNoir | vintageKodak
# modernVibrant | moodyDark | warmSunset | coolNordic | bleachBypass
# vintagePolaroid | naturalEnhanced

# 2. Read the project to get clip IDs
CLIP_ID=$(pandastudio project.read --id=$ID --json \
  | jq -r '.data.project.mainTrack.clips[0].id')

# 3. Apply a LUT to a clip
pandastudio project.set-clip-lut \
  --id=$ID \
  --clipId="$CLIP_ID" \
  --lutPreset=cinematicTealOrange \
  --json
# → { path, revision, clipId, lutPreset, lutIntensity }

# 4. Optional: dial in intensity (0.0 = no grade, 1.0 = full, default 1.0)
pandastudio project.set-clip-lut \
  --id=$ID \
  --clipId="$CLIP_ID" \
  --lutPreset=filmNoir \
  --lutIntensity=0.7 \
  --json

# 5. Remove the grade (reset to none)
pandastudio project.set-clip-lut \
  --id=$ID \
  --clipId="$CLIP_ID" \
  --lutPreset=none \
  --json
```

**LUT preset → style heuristic** (apply by default for relevant briefs):

| Style brief | Preset |
|---|---|
| "Cinematic" / "YouTube cinematic look" | `cinematicTealOrange` |
| "Dark / moody" | `moodyDark` or `cinematicShadowBlue` |
| "Vintage / retro / film" | `vintageKodak` or `vintagePolaroid` |
| "Black and white / noir" | `filmNoir` |
| "Vibrant / punchy" | `modernVibrant` |
| "Warm / golden hour" | `warmSunset` |
| "Cool / Nordic / clean" | `coolNordic` |
| "Faded / film" | `bleachBypass` |
| "Natural / subtle enhancement" | `naturalEnhanced` |

LUT is applied **per clip** — multi-clip projects can have different grades per
clip. The grade is non-destructive: `lutPreset=none` removes it instantly with
no re-encode needed.

**Full cinematic workflow** (this recipe is for a brief that EXPLICITLY asked
for a graded, music-backed cinematic piece — e.g. "make a cinematic short with
a calm music bed". The grade + music steps below are part of *that* request.
For a plain "edit my video", do NOT copy the music step — see the editorial
rule "**Background music** … Never add a music track to 'edit my video'"):

```bash
# Create project, add clip, grade it, preview. (Music step is OPT-IN — only
# because this brief asked for it; omit it for a default edit.)
P=$(pandastudio project.new --name="Cinematic Short" \
  --withMedia='["/path/footage.mp4"]' --json)
ID=$(echo "$P" | jq -r '.data.id')
CLIP=$(echo "$P" | jq -r '.data.project.mainTrack.clips[0].id')

# Apply cinematic teal-orange grade
pandastudio project.set-clip-lut \
  --id=$ID --clipId="$CLIP" \
  --lutPreset=cinematicTealOrange --lutIntensity=0.85 --json

# Add bundled lofi music — ONLY because the user asked for a music bed.
# Skip this entirely for an "edit my video" / "polish" request.
MUSIC=$(pandastudio asset.list-music --json \
  | jq -r '.data.tracks[] | select(.mood == "calm") | .absolutePath' | head -1)
pandastudio project.add-audio --id=$ID --audioPath="$MUSIC" --volume=0.5 --json

# Preview before export
pandastudio preview.show --id=$ID
```

### Prepending a title card (or any single clip) before the footage

`add-motion-graphic` places an overlay on top of the canvas — it doesn't insert a discrete clip with its own audio. To make a title card that **plays before the footage** (no video beneath it), insert the motion-graphic MP4 as a clip at index 0.

**Single rendered scene → add directly. Multiple scenes → concat first, then add.**

```bash
# Single title card — fastest path is the `creator-card` template
# (motion.generate). This example shows the custom-HTML fallback for a
# bespoke card; see reference/motion-philosophy.md §7.
TITLE=$(pandastudio motion.render-html \
  --htmlPath=/tmp/title-card.html \
  --durationMs=3000 --aspectRatio=16:9 --json | jq -r '.data.jobId')
TITLE_PATH=$(pandastudio job.wait --id="$TITLE" --json | jq -r '.data.job.result.outputPath')

pandastudio project.add-clip --id=$ID --media="$TITLE_PATH" --atIndex=0 --json

# Multiple motion-graphic scenes (intro + outro) → concat first
OUTRO_JOB=$(pandastudio motion.render-html --htmlPath=/tmp/outro.html --durationMs=2000 \
  --outputName=scene-outro --json | jq -r '.data.jobId')
OUTRO_PATH=$(pandastudio job.wait --id="$OUTRO_JOB" --json | jq -r '.data.job.result.outputPath')

MERGED=$(pandastudio motion.concat \
  --clips="[\"$TITLE_PATH\",\"$OUTRO_PATH\"]" \
  --outputName=bookend-merged --json | jq -r '.data.outputPath')

pandastudio project.add-clip --id=$ID --media="$MERGED" --atIndex=0 --json
```

Omit `--atIndex` (or use a high number) to append at the end instead.

### Sound design: the sound map

#### Graphics own their sounds

A motion graphic or motion element carries its own sound, stored on the
graphic and timed from it, so a drag, trim, retime or ripple edit keeps it in
sync with no separate timeline item to re-adjust. For a sound that belongs to a
graphic's beat (a card landing, a callout appearing, each flowchart step or
list item), set it ON the graphic, not as a timeline cue:

```bash
pandastudio project.set-graphic-sound --id=$ID --overlayId=overlay-3 --sound=notif-pop-small-1 --volume=0.4
pandastudio project.set-graphic-sound --id=$ID --overlayId=overlay-3 --beats=true   # one per step / item / card
pandastudio project.set-graphic-sound --id=$ID --overlayId=el-2 --sound=none        # a motion element
```

- New graphics start with the workspace's **Default graphic sound**: a mouse
  click on card and callout graphics (callouts, lists and steps, stats,
  comparisons, product, social proof, end cards, lower thirds; chip, steps,
  count, lowerThird, highlight, endCard, sticker elements), none on the rest,
  and on each beat of a flowchart, comparison, list or glow-steps template and
  of a steps element. `workspace.set-default-graphic-sound --sound=<id>|none
  [--scope=cards|all]` changes it for new graphics (the user may have chosen
  one: keep it unless asked).
- Beats (`--beats=true`) follow the template's own timing: `flowchart` steps,
  `list` and `glow-steps` items, `comparison` left card / right card / verdict,
  a `steps` element's item cues. They replace the single entrance sound.
- Use timeline cues (`project.add-sound-cues`, `project.add-audio`) for sounds
  that are NOT one graphic's: footage actions, typing, transitions between
  scenes, motion inside B-roll. Timeline sound items keep working as before.
- Before adding a cue at a graphic's start, read the graphic's own sound
  (`project.read`: `soundUrl`, `soundBeats`) so it doesn't double; retune it
  with `set-graphic-sound` instead.
- **Timed to the motion, placed in stereo (PandaStudio 2.1.101 and later).**
  A graphic's sound is no longer started at the graphic's first frame: the
  app measures the element's own animation and lands the sound's loudest
  moment on it. A whoosh / swoosh (motion category) peaks on the fastest frame
  of the entrance, a pop, click or hit on the frame it lands, a chip button on
  its press, each beat on its beat. It also leans left or right toward where
  the graphic sits (at most 0.6 off centre), and sounds that peak together are
  lowered so a stack doesn't spike. Don't move a graphic's sound by hand to
  fix sync; it already follows the motion. `--sync=start` restores the old
  timing (the file starts with the graphic); `--pan=-0.5` (or `left`-ish
  values, -1..1) fixes the lean, `--pan=auto` returns it to the position:

```bash
pandastudio project.set-graphic-sound --id=$ID --overlayId=el-2 --pan=-0.4      # lean left
pandastudio project.set-graphic-sound --id=$ID --overlayId=el-2 --sync=start    # file starts with it
```

- **Timeline cues: land the peak, not the file start.** `asset.list-sounds`
  gives each bundled sound's `peakMs` (where it is loudest). For a cue at a
  moment, `atMs = moment - peakMs` (a negative result: `atMs: 0` plus
  `sourceStartMs` = the shortfall). `project.add-sound-cues` cues take
  `pan` (-1..1) too: lean a cue toward the thing on screen it marks.
  `project.compose-soundtrack` already does all of this for its own cues.

#### Your sounds (the user's own sound library)

PandaStudio 2.1.101 and later. A user with their own sound effects (a
Freesound folder, a paid pack, their recordings) adds the folder once; the
files stay where they are. Every file is measured (where it rises and peaks,
loudness, mono or stereo) and sorted into a category and a score role from its
file and folder names (`Whooshes/take 3.wav` is a whoosh).

```bash
pandastudio asset.add-sound-folder --folder="/Users/me/Sounds/My Pack"   # a job: job.wait
pandastudio asset.list-sounds --source=yours --json                      # id = absolutePath, peakMs, lufs, role
pandastudio asset.set-sound-role --path="/Users/me/Sounds/My Pack/zap.wav" --role=hit
pandastudio asset.rescan-sounds                                          # after adding files
```

- Use them wherever a bundled id goes: `project.set-graphic-sound
  --sound=<absolutePath>`, a cue's `sound` in `project.add-sound-cues`
  (`atMs = moment - peakMs`), `project.add-audio`.
- `project.compose-soundtrack` uses them by default (`sounds: "auto"`): a
  moment whose role the user has sounds for (whoosh, pop, hit, riser, tick,
  bell) plays theirs, the rest the library. `sounds: "bundled"` = library
  only. When the user says they want their own sounds, check
  `asset.list-sounds --source=yours --summary=true` first; with none, ask for
  the folder rather than guessing a path.
- A sound sorted wrongly (a hit used as a whoosh): `asset.set-sound-role`.
  `none` keeps it out of the score; `auto` returns it to the guess.

#### Match the movement before choosing the sound

Apply this across the whole video, including motion inside imported B-roll
and authored graphics. Build a sound map from visible actions, their start,
peak/contact and settle times, and the narration beneath them. Inspect actual
frames or the authored animation timeline; an overlay's start alone does not
tell you when its internal elements enter. Choose sounds by motion and texture,
not by assigning the same whoosh to every graphic or emphasized word.

- **Scrolling years, counters, reels:** a rolling/ratcheting texture such as
  `ui-scroll-*` while the numbers move. Match acceleration/deceleration: retime
  the texture, or place short ticks at the actual digit/year crossings derived
  from the animation. Start at movement onset and bound the sound to the settle
  frame, with a brief tail fade; no clicks continuing over a stationary year.
- **Counted staggered entrances:** one light, short tick/pop per visible item.
  Five people entering means five cues, synced individually to their entrances
  (not one generic whoosh for the group). Rotate compatible variants, shorten
  tails below the entrance interval, and reduce their combined level. For an
  authored stagger: `atMs = sceneStartMs + entranceStartMs + index * staggerMs`.
  A rapid counted sequence is an exception to the usual cue-density restraint.
- **Slides, flips, pushes, drawn strokes, presses:** match the corresponding
  texture and duration in the sound map below. Use short pops for small spring
  reveals, a slide/swipe for a panel travelling, a marker sound for a drawn
  line, and a click at the press. Static cuts and incidental background motion
  can stay quiet. Default region stingers must be audited, replaced or silenced
  when they clash with this choice or duplicate a standalone cue.

Keep narration dominant. Start normalized ticks/pops around 0.15–0.30 gain and
rolling textures around 0.12–0.22 under speech, then listen and adjust; legacy
sounds may be hotter and overlapping cues add together. If needed, duck effects
from speech energy (`project.set-audio-ducking --source=energy`) rather than
trusting an inaccurate transcript. Gain is not a loudness measurement: verify
the combined mix, especially consonants and quiet words. Do not boost effects
just because a single cue sounds quiet in isolation.

When revising, read existing cues first and replace the relevant cue group so
it does not double. Preserve unrelated music/voiceover and the user's edits.
Verify a mixed preview around the scroll onset/settle, every counted entrance,
and the loudest cluster; then audit the rest of the timeline by the same rules.

Product demos, launch films and UI walkthroughs are carried by sound effects
(plus a voiceover or a music bed): a click on every press, a pop as a card
lands, a key per typed character, a whoosh on a scene change. ~190 bundled
sounds (`asset.list-sounds`, use as `bundled:sound/<id>` or the bare id):

```bash
pandastudio asset.list-sounds --summary=true --json          # categories + variant groups
pandastudio asset.list-sounds --category=notification --json # ui notification motion digital impact typing outcome ambience
pandastudio asset.list-sounds --tag=whoosh --json            # or --group=ui-click-soft, --mood=positive, --query=pop
```

Ids are `category-name-variant`; a `variantGroup` (e.g. `ui-click-soft` = 1, 2,
3) holds interchangeable takes. Every new sound starts at its onset (0 ms, so a
cue at the action frame is in sync) and is loudness-normalised per category
with true peak at or below -1 dBTP, so one volume means the same thing across a
category. The 25 older ids (`mouse-click`, `swoosh-fast`, `keyboard-key-*`,
`logo-impact`, `room-tone`...) still work at their original, generally hotter,
levels; prefer the new ones.

**Which action gets which cue** (volumes assume a music bed or VO; go 0.1-0.2
higher with neither):

| On screen | Cue (id or group) | Volume | How often |
|---|---|---|---|
| Cursor clicks a button / link | `ui-click-soft-*`, `ui-mouse-click-*` | 0.4-0.6 | every visible click |
| Primary CTA press, hard confirm | `ui-button-press-*`, `ui-click-hard-*` | 0.5-0.7 | per press |
| Deliberate hover | `ui-hover-*` | 0.15-0.25 | at most one per 500 ms |
| Toggle / switch | `ui-toggle-on-*`, `ui-toggle-off-*` | 0.4-0.5 | per toggle |
| Chip, tag, checkbox, list item checks off | `ui-tap-*`, `ui-select-*` | 0.3-0.5 | per item, rotate variants |
| Panel, menu, modal opens / closes | `ui-open`, `ui-close`, `ui-maximize`, `ui-minimize` | 0.4 | per open |
| List / years / counter scrolls | `ui-scroll-*` or short ratchet ticks at actual crossings; end at settle | 0.12-0.22 under VO | follow gesture speed, including acceleration/deceleration |
| Drag lands, item snaps into place | `ui-drop`, `impact-wood-knock` | 0.4 | per drop |
| A character is typed | `type-key-soft-*` (laptop), `type-key-mech-*` (mechanical); `type-space-*`, `type-enter-*` on send | 0.25-0.4 | one per character at its real time |
| A line appears typed all at once | `type-burst-*` cut to the typing span | 0.3-0.4 | per line |
| Chat message arrives / is sent | `notif-message-in-*` / `notif-message-out-*` | 0.5 | per message |
| Card, bubble, tooltip pops in | `notif-pop-small-*` (UI), `-medium-*`, `notif-pop-large` (hero) | 0.15-0.3 under VO | per counted entrance; decorative 4+ staggers may use first/last or every other |
| Notification / toast | `notif-chime-*`, `notif-ding` | 0.5-0.6 | at most ~one per 3 s |
| Badge count goes up | `notif-badge-ping-*` | 0.3-0.4 | per increment |
| Card / panel slides in or out | `motion-slide-in-*`, `motion-slide-out`, `motion-swipe-*` | 0.4-0.6 | per slide |
| Card flips to reveal | `motion-card-flip-*` | 0.5 | per flip |
| Scene change, camera flies to a new area | `motion-whoosh-medium-*` (quick cut `-short-*`, big move `-long-*`, `motion-whip-pan`) | 0.5-0.7 | ~one per 6-10 s, never two within 1 s |
| Build into a hit or reveal | `motion-whoosh-reverse-*` ending on the hit | 0.5 | a few per film |
| Element rises / drops away | `motion-swoosh-up`, `motion-swoosh-down` | 0.4-0.5 | sparingly |
| Big camera push-in / pull-out | `motion-zoom-in-swell`, `motion-zoom-out-swell` | 0.3-0.5 | big zooms only |
| Loading, AI thinking, data moving | `digital-processing`, `digital-data-transfer`, `digital-scan-*` (cut to the spinner) | 0.3-0.4 | per wait |
| Number ticks, data point, tech accent | `digital-blip-*`, `digital-chirp-*`, `digital-beep-*` | 0.3-0.5 | light |
| Glitch transition | `digital-glitch-*` | 0.4-0.6 | two per film at most |
| Success, checkmark | `outcome-success-*`, `digital-success-beep` | 0.5-0.6 | per success |
| Error, rejected | `outcome-error-*`, `digital-error-beep-*` | 0.5 | per error |
| Payment, revenue, a sale | `outcome-cash-*`, `outcome-coins` | 0.5-0.6 | per moment |
| Screenshot, photo | `outcome-camera-shutter-*` | 0.5 | per shot |
| Celebration, achievement | `outcome-confetti-pop` + `outcome-sparkle-*` | 0.5 | once or twice |
| Underline, circle, scribble drawn | `outcome-marker-underline`, `outcome-marker-circle`, `outcome-pencil-scribble-*` (cut to the stroke) | 0.4-0.5 | per stroke |
| Document, page, approval | `outcome-paper-page-turn-*`, `outcome-paper-slide`, `outcome-stamp` | 0.4-0.5 | per page |
| A title or statement lands | `impact-soft-*` (subtle), `impact-deep-*` | 0.4-0.6 | a few per film |
| Logo reveal / end card | `impact-riser-short-*` / `-long-*` ending on the logo frame, then `impact-logo-sting-*` or `impact-boom-*` / `impact-sub-drop`; `impact-downlifter-*` after | riser 0.4-0.5, hit 0.6-0.8 | open and close |
| Under everything | `ambience-room-tone-*` or `ambience-air-1` (normalised to -38 LUFS), looped | 0.6-1.0 | one bed, so there's no dead silence |

**Restraint:**
- Sound what the viewer is watching, not every moving pixel: no cue for
  parallax drift, easing overshoot, blur, a floating camera or background loops.
  A card landing with its shadow and chip animating gets ONE cue.
- Density: about 3-4 cues a second at most in a busy stretch (typing is the
  exception: keys at their real cadence, quieter).
- Vary: rotate a variant group (`ui-click-soft-1`, `-2`, `-3`...) and nudge
  repeats by ±0.05-0.1 volume. `project.add-sound-cues` warns when one sound
  plays 4+ times in a row.
- Whooshes are the most common mistake: about one per 6-10 s, never two
  within a second, not on every camera move or blur cut.
- Duck the music under dense clusters (a typing run, a montage): dip the bed
  ~4-6 dB (e.g. 0.30 → 0.18) with `project.set-volume-keyframes --target=audio
  --regionId=<music>` and bring it back after. Keep effects under a voice: no
  cue on a VO line's key words unless it's the action being named.
- Give the big moment contrast: 300-600 ms with no cues (and the music dipped)
  before a logo sting or a reveal.

**Syncing cues to the motion:**
- The motion timeline is the truth. For HTML/GSAP scenes use the tween times
  you authored plus the scene clip's start on the project timeline
  (`atMs = sceneStartMs + tweenMs`; cue times are EDITED-timeline ms). For
  footage, check frames around each action (`motion.verify-frames`,
  `project.render-frame`).
- Transients (click, tap, key, pop, hit) start ON the contact frame: the press,
  or the end of a landing tween.
- Moves (whoosh, slide, swoosh) peak mid-move: start 50-150 ms before the move
  begins, or `atMs = moveMidMs - durationMs / 2`.
- Reverse whooshes and risers END on the hit: `atMs = hitMs - durationMs`
  (`durationMs` from `asset.list-sounds`).
- Typing: one key per character at `LF.type`'s `times`; space and enter on the
  matching characters. Staggers: the tween's stagger interval.

Place them all in one call (write the list to a file for long ones):

```bash
cat > /tmp/cues.json <<'JSON'
[
  {"sound":"motion-whoosh-medium-1","atMs":2350,"volume":0.6},
  {"sound":"notif-pop-small-1","atMs":2900,"volume":0.35},
  {"sound":"ui-click-soft-2","atMs":4120,"volume":0.5},
  {"sound":"type-key-soft-1","atMs":4600,"volume":0.3},
  {"sound":"type-key-soft-2","atMs":4680,"volume":0.3},
  {"sound":"type-enter-1","atMs":5400,"volume":0.4},
  {"sound":"impact-riser-short-1","atMs":9283,"volume":0.45},
  {"sound":"impact-logo-sting-1","atMs":12000,"volume":0.7}
]
JSON
pandastudio project.add-sound-cues --id=$ID --group=sfx --cues=@/tmp/cues.json --json
# → { overlayIds, count, cues:[{overlayId,sound,startMs,endMs}], replaced, warnings? }
# Retimed? Edit the file and run the same command: group "sfx" is replaced, not doubled.
# Clear it: --group=sfx --cues='[]'
```

Each cue is an ordinary audio overlay (the lane `project.add-audio` uses for
SFX), so `project.update-region --regionType=audio-overlay`, `remove-audio`,
ducking and volume keyframes all work on it. Each cue is source-anchored from
its `atMs` automatically and moves with its moment through later cuts;
`anchorSourceMs` only overrides that with a source time you already hold.

Nothing fitting in the bundle: `media.generate-sound-effect --prompt="…"
--durationMs=…` (one sound per call), then use its path as the cue's `sound`.
Don't generate whooshes (they often come back musical). Before calling it done,
export and check the levels: the loudest hit, a typing stretch and a voice line
(`ffmpeg -i out.mp4 -af ebur128=peak=true -f null -`).

### Loudness normalisation on export (on by default)

Every export's FINAL mix (voice + music + SFX + overlay audio) is normalised to
a standard loudness with a two-pass EBU R128 measurement; the video stream is
copied untouched.

| Setting | Target | Use for |
|---|---|---|
| `streaming` (default, `true`, `-14`) | -14 LUFS integrated, -1 dBTP true peak | YouTube, Shorts, TikTok, Instagram, Spotify video, LinkedIn |
| `podcast` (`-16`) | -16 LUFS, -1 dBTP | Apple Podcasts / podcast hosts, audio-first uploads |
| `off` (`false`) | mix left as is | only when the user mastered the audio elsewhere |

```bash
# Per project (saved; the Export dialog shows it too):
pandastudio project.set-export-settings --id=$ID --normalizeLoudness=podcast
# Per export (overrides the project setting for this one render):
pandastudio export.start --id=$ID --quality=high --normalizeLoudness=streaming --json
```

The `job.wait` result carries `loudness`: `{ preset, targetLufs, applied,
inputLufs, outputLufs, outputTruePeakDbtp, mode, reason, shortfallLu }`.
`mode: "linear"` = one clean gain change; `"dynamic"` = the peaks needed
taming to reach the target without clipping (a gentle peak compressor, then a
limiter that never takes more than 4 dB; the pass re-measures the delivered
file and re-aims until it is within 0.5 LU). A quiet recording with hot peaks
(a long podcast at -23 LUFS whose laughs peak at -3 dBTP) reaches the target
this way. `shortfallLu` appears only when the file still landed more than
1 LU under the target (its peaks would have needed more than 10 dB of peak
reduction); the result then carries a warning: tell the user the delivered
level, and offer Enhance voice or turning down the loudest moments. When `applied` is false, `reason` says why: `no-audio`
(video-only export), `silent` (boosting would only amplify hiss), `failed`
(measurement or apply pass errored: the export still completed with the audio
as mixed; surface it), `unavailable` (media engine not installed). Tell the
user the before/after ("normalised from -23.4 to -14.0 LUFS"). Don't pre-boost
clip volumes (`project.set-clip-volume`) to make a quiet recording loud;
normalisation does that on the whole mix. Relative balance still matters: keep
music under the voice (ducking or overlay volume), then let normalisation set
the overall level.

#### Shared sound-pattern library

PandaStudio bundles motion recipes for every user. Discover them with
`asset.list-sound-patterns`, then call `asset.plan-sound-pattern` with
`pattern`, edited-timeline `atMs`, `endMs` (the settle), and
`eventOffsetsMs` (actual entrance/crossing/gesture times relative to `atMs`).
Patterns: `counted-entrances`, `scroll-ratchet`, `slide`, `swipe`, `press`.
For five staggered people, supply all five offsets; for scrolling years,
supply each number crossing, including the easing. Never guess an even
stagger for a nonuniform animation. The scroll recipe uses short ratchet
textures at the crossings; use custom rolling audio for a continuous roll.

The planner returns `cues` ready for `project.add-sound-cues`. Use a unique
`group` per animation and `expectedRevision` from a fresh project read;
re-planning replaces that group's cues. These remain ordinary editable
audio clips, so users can replace sounds. Optional `sounds` rotates chosen
ids/paths; optional `volume` overrides the quiet 0.16–0.18 starting gains.
Listen to the complete mix before assuming a gain keeps effects below voice.

Example: `asset.plan-sound-pattern --pattern=counted-entrances --atMs=1950
--endMs=2600 --eventOffsetsMs='[50,150,250,350,450]' --json` produces five
cues at 2000, 2100, 2200, 2300 and 2400 ms. Pass the returned `data.cues`
array to `project.add-sound-cues`; planning itself never changes a project.

### Voiceover carve, FX racks and mix groups

**Voiceover carve** (`project.set-audio-carve`): instead of (or as well as)
ducking the whole music bed, dip only the band the voice lives in while
someone talks. The music keeps its low end and sparkle, so it can sit higher
in the mix. The detector listens to the audible main track (after its volume,
mutes and FX) plus every voiceover overlay. `amount` 0..1 sets the deepest cut,
2 + 16 x amount dB (0.25 = 6 dB default, 0.5 = 10 dB, 1 = 18 dB); `lowHz` /
`highHz` (160..6000, default 1000..4000) is where the cut is at full depth,
with the slopes just outside. Attack 50 ms, release 250 ms. In pauses the music
is untouched. Export accurate; the editor preview does not carve.

Measured (export mux, real TTS speech over a bundled music bed, music
1-4 kHz energy during speech vs the plain mix): amount 0.25 = -4.5 dB,
0.5 = -6.7 dB, 1 = -9.1 dB; whole-band music level changes by under 0.1 dB.

```bash
# Carve the bed at the default 6 dB, plus a lighter duck
pandastudio project.set-audio-carve --id=$ID --trackId=audio-1 --json
pandastudio project.set-audio-ducking --id=$ID --regionId=audio-1 --amountDb=6 --json
# Deeper carve over a wider band
pandastudio project.set-audio-carve --id=$ID --trackId=audio-1 --amount=0.5 --lowHz=800 --highHz=5000 --json
# Off (keeps the settings) / remove
pandastudio project.set-audio-carve --id=$ID --trackId=audio-1 --enabled=false --json
pandastudio project.set-audio-carve --id=$ID --trackId=audio-1 --remove=true --json
```

**FX racks** (`project.set-audio-fx`): an ordered list of effects on one
track, run top to bottom. `--trackId` is an audio overlay id, or `main` (also
`--main=true`) for the main voice: one rack for the whole main track. `[]`
clears. Omitted params take their defaults; out-of-range values are rejected.

| type | params (range, default) |
| --- | --- |
| highpass / lowpass | frequency (20-20000 / 100-20000 Hz; 300 / 8000), q (0.1-20, 0.707), poles ("1" 6 dB/oct, "2" 12 dB/oct; "2") |
| lowshelf / highshelf | frequency (20-2000 / 500-20000 Hz; 200 / 4000), gain (-40..40 dB, 0) |
| peaking | frequency (20-20000 Hz, 1000), gain (-40..40 dB, 0), q (0.1-20, 1) |
| compressor | threshold (-60..0 dB, -24), ratio (1-20, 4), attack (0.01-2000 ms, 20), release (0.01-9000 ms, 250), knee (1-8, 2.83), makeup (0-36 dB, 0), mix (0-1, 1) |
| deesser | intensity (0-1, 0.3), frequency (0-1, 0.5) |
| reverb | size (0.05-1, 0.7), damping (0-1, 0.5), wet (0-1, 0.35), dry (0-1, 0.7): a light room (early reflections) |
| gain | gain (-60..12 dB, 0) |

A 3-band EQ is three peaking bands, e.g. 200 / 1000 / 4000 Hz (the editor's
"Add 3-band EQ"). Export applies every effect. Preview: audio tracks hear EQ,
gain and reverb as exported and the compressor approximately; the de-esser is
export only; the main voice previews its rack gain only.

```bash
# Clean a voice: rumble cut, gentle compression, de-ess
pandastudio project.set-audio-fx --id=$ID --trackId=main --fx='[{"type":"highpass","params":{"frequency":80}},{"type":"compressor","params":{"threshold":-20,"ratio":3}},{"type":"deesser"}]' --json
# Pull a music bed's mids down a little and lower it 3 dB
pandastudio project.set-audio-fx --id=$ID --trackId=audio-1 --fx='[{"type":"peaking","params":{"frequency":1500,"gain":-3,"q":0.8}},{"type":"gain","params":{"gain":-3}}]' --json
pandastudio project.set-audio-fx --id=$ID --trackId=audio-1 --fx='[]' --json
```

**Mix groups** (`project.set-audio-buses`): dB gains (-60..12) for whole
groups. voice = the main track, voiceovers, overlay videos' own sound and
bleeps; music = music beds (tracks 10 s or longer, or tagged music); sfx =
sound effects (graphic, zoom and FX region sounds, short tracks). Applied
after each track's own volume, ducking and FX, in preview and export alike
(the preview caps each track at 100%). Omitted groups keep their value;
`--reset=true` puts all back to 0 dB first. When the user says the sound
effects you added are too loud (or too quiet) overall, this is the move:
one `--sfx` value, not a volume edit on every cue. In the app it is Levels
at the top right of the timeline's Audio row (2.1.71 and later) and Mix
groups at the bottom of the Audio tab; both take a typed dB value.

```bash
pandastudio project.set-audio-buses --id=$ID --music=-3 --sfx=2 --json
pandastudio project.set-audio-buses --id=$ID --reset=true --json
```

Stored as `audioOverlays[].audioCarve`, `audioOverlays[].audioFx`,
`mainTrack.clips[].audioFx` and `editor.audioBuses`.

## Virtual lighting (relight)

Relight the person after filming: add key, fill, rim, hair and coloured
practical lights, dim or colour the room, put a wash or a pool of light on the
wall, fade day to night. Built from the person matte and a face mesh (both
local, no download), drawn on the GPU in the preview and the export alike.
PandaStudio 2.1.94 and later.

```bash
# "Fix my lighting": read each shot and apply what fixes it
pandastudio project.relight-auto --id=$ID --json
# → { changed: [{ clipId, layer, relight }], reasons: [{ clipId, layer, reasons: [...] }] }

# Read only: what's wrong and what would fix it
pandastudio project.analyse-lighting --id=$ID --json
# → shots: [{ clipId, layer, report: { face, background, separation, keySide, contrast, roomKelvin, issues }, suggestion }]

# A look, then tune it
pandastudio project.set-relight --id=$ID --look=rim-teal-orange --keySide=right --json
pandastudio project.set-relight --id=$ID --amount=0.7 --lights='[{"id":"rim","intensity":1.5}]' --json

# A practical lamp in the room (frame place: x,y of the picture, lift in head heights)
pandastudio project.set-relight --id=$ID --lights='[{"id":"lamp","role":"practical","place":"frame","x":0.82,"y":0.55,"lift":1,"kelvin":2400,"intensity":1.2,"flicker":0.2}]' --json

# Day to night over the first 8 s of the clip (source ms)
pandastudio project.set-relight --id=$ID --look=night-practical --keys='[{"ms":0,"amount":0},{"ms":8000,"amount":1}]' --json

# Match a studio background (default: the project's speaker background image)
pandastudio project.relight-match-background --id=$ID --image=cinematic-dark --json

# Room depth (opt in): lamps follow the room's shape (a lamp on the desk lights
# the desk, the wall falls off with distance). Downloads a 27 MB model once.
pandastudio project.set-relight --id=$ID --depth=room --lights='[{"id":"lamp","role":"practical","place":"surface","x":0.8,"y":0.62,"lift":0.6,"kelvin":2400}]' --json
pandastudio media.bake-depth --id=$ID --json        # job: wait for it before checking a frame
pandastudio job.wait --jobId=$JOB --json

# Remove it
pandastudio project.set-relight --id=$ID --reset=true --json
```

- Room depth (`depth` room, off by default): a small depth model (Depth
  Anything V2 Small, about 27 MB, downloaded the first time) reads the room
  once per source file (a few seconds, cached) so the background takes light
  by its real shape and `place: surface` lights sit on what the picture shows
  at `x`, `y` (`lift` head heights above it). `media.bake-depth` (job) bakes
  it ahead and reports failures (`failed[]`: offline, disk full); preview and
  export also bake on their own, and fall back to a flat wall (with an export
  warning) when they can't. `depth` wall = the flat wall, nothing to download.

Looks (`asset.list-relight-looks`): classic (key, fill, hair light),
soft-window (big soft daylight), moody-rembrandt (one low-fill key, dark
room), rim-teal-orange (warm key, teal rim and wall), night-practical (a
warm lamp at night, blue room), neon-creator (magenta and cyan rims, coloured
wall), butterfly-beauty (high frontal key), split-drama (half the face lit).

- Where it goes (target auto): the camera of a screen + camera clip, the main
  video of camera footage. Podcast clips, images and screen recordings
  without a camera fail with a clear error; `--target=screen` forces it.
- Merging: a new look replaces everything; other fields merge, lights by id
  (`remove: true` on a light, or `--removeLights='["rim"]'`). Editing lights
  makes the look "custom".
- Lights: `place` person (around the head: `az` -90 frame left .. 90 frame
  right, 180 behind; `el` above the eyes; `dist` head heights) or frame (a
  spot in the picture: `x`, `y` 0..1, `lift` head heights off the wall).
  `kelvin` or a gel `color`; `intensity` 0..4; `size` 0..2 (soft); `spread`
  beam degrees; `shadows`, `gloss`, `flicker` 0..1; `affects` all | person |
  background.
- The room: `--person='{"level":0.6,"kelvin":5600}'` is the room's own light
  on the person (1 = as filmed); `--background='{"level":0.4,"kelvin":4000,"distance":5}'`
  the wall's (distance in head heights moves the shadows), with `wash`
  (`color`, `color2`, `amount`, `angle`, `softness`) and `pool` (`x`, `y`,
  `size`, `color`, `amount`); `null` removes either.
- Keep the key on the side the real light comes from (relight-auto does):
  lighting against the filmed light looks fake.
- Works with background effects (blur, remove, studio plate) and camera
  filters: the lighting runs first, on the filmed picture.
- The face mesh is computed in the background the first time a clip is lit
  (about real time / 5); the lighting works before it lands.

