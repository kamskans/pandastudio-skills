<!-- Part of the pandastudio skill. Detail relocated from SKILL.md for progressive disclosure. -->

# Narration (TTS) + B-roll image generation

## Narration / voiceover

Generate a voiceover for promos and explainers — no microphone needed. Three
engines, and **local is the default so it works out of the box**:

- **Local Kokoro (default).** Kokoro-82M runs fully **on-device** (English, US +
  UK accents) via the bundled `kokoro-helper` sidecar. No API key, no cloud, no
  per-use cost. The ~330 MB model auto-downloads on first use (like the Whisper
  model does); pre-warm it with `system.download-kokoro-model` or check
  `system.is-kokoro-model-downloaded`.
- **Your voice, on device (`--model=zonos3-local`, PandaStudio 2.1.65 and
  later).** The user's OWN voice, cloned once from about 20 s of them speaking (at least 8 s) and
  then spoken on this computer by Zonos3-Mini: free, offline, 44 languages
  (`--language=es|hi|ta|...`), `--speed` 0.6-1.6, `--accent=native|own`
  (Indian languages). `voice.list` shows their voices; see "The user's OWN
  voice" below to make one and to add samples in other languages.
- **Cloud Replicate (opt-in).** Set `--model` to a Replicate model when you want
  more voices/languages or the most expressive delivery. Needs Replicate
  connected (Settings → Connectors).

### The verb

```bash
# Local (default) — omit --model, or pass --model=kokoro-local. Voices:
# af_heart (default) / af_bella / am_michael / bf_emma / bm_george / ...
# (a*=American, b*=British; f=female, m=male). --speed 0.5-2.
RES=$(pandastudio media.generate-narration \
  --text="Meet PandaStudio. Edit your videos just by talking to Claude." \
  --voice=af_heart \
  --json)
AUDIO=$(echo "$RES" | jq -r '.data.audioPath')
DUR=$(echo "$RES" | jq -r '.data.durationMs')

# Place it on the timeline (startMs positions it; pass the returned durationMs)
pandastudio project.add-audio --id="$PID" --audioPath="$AUDIO" --startMs=0 --durationMs=$DUR --transcribe=true

# Cloud — pass a Replicate model explicitly:
pandastudio media.generate-narration \
  --text="Meet PandaStudio. [excited] Edit by talking to Claude." \
  --model=elevenlabs-v3 --json
```

- **Engine selection:** omit `--model` to use the workspace default (local
  Kokoro). `--model=kokoro-local` forces on-device; a Replicate id
  (`elevenlabs-v3` | `gemini-flash-tts` | `minimax-turbo`) forces cloud. Set the
  workspace default with `system.set-narration-engine` (`local-kokoro` |
  `replicate`); read it with `system.get-narration-engine`.
- **Cloud models:** `elevenlabs-v3` (embed inline tags like `[excited]`,
  `[whispers]`), `gemini-flash-tts` (30 voices, multilingual; `--style` sets the
  tone), `minimax-turbo` (fast; `--style` maps to an emotion, `--speed` 0.5-2).
  Local Kokoro is English-only and ignores `--language`/inline tags.
- **Long scripts: pass the whole script.** Each cloud model caps one request
  (ElevenLabs: 5,000 characters on the connector or `elevenlabs-v3`, 10,000
  with a saved key; Gemini 4,000 bytes; MiniMax 5,000; `voice-clone` about
  400, since one Chatterbox take stops near 40 s). A longer script is split at
  paragraph, then sentence breaks, spoken in parts with the same voice,
  settings and seed (ElevenLabs is also told the text around each part so the
  delivery carries on), and joined into ONE file with natural pauses, levelled
  like any take. The result's `parts` says how many requests it took (cost
  scales with characters either way). Don't split the script yourself: one
  file keeps one overlay and one transcript timing.
- **Names and brands in narration.** The local Kokoro voice spells any word it doesn't know letter by letter. It now says joined words made of words it knows as separate words (`PandaStudio` -> "Panda Studio", `writepanda` -> "write panda"), and leaves short acronyms (AI, URL) spelled. For a name or word that can't be split, pass `--pronunciations='{"Kamal":"Ka mal"}'` (whole-word, case-insensitive, applied for every engine). Listen back to the first line before generating a long script.
- **Canonical promo loop:** write the script → `media.generate-narration` →
  `project.add-audio` at `startMs` with the returned `durationMs` → time your
  motion graphics / B-roll to the voice.
- **Provenance + regenerate in place.** Every generated file carries what it
  was made from (`generatedFrom` in the result, and beside the file as
  `<audio>.source.json`); `project.add-audio` stores it on the overlay
  (`audioOverlays[].generatedFrom`). Rewrite a line, change the voice or the
  engine with `media.regenerate-narration --id=$PID --regionId=audio-2
  --text="New line"` (or `--voice`, `--model`, `--style`, `--speed`,
  `--pronunciations`): it reuses everything you don't pass, keeps the overlay's
  id / start / volume / fades / ducking, takes the new audio's length, and
  re-times its transcript words from the new script (job.wait the returned
  `transcribeJobId`). A narration with no stored source needs `--text`.
- **Licensing note:** the local path is fully permissive — Kokoro weights are
  Apache-2.0 and the sidecar links misaki-rs built without its espeak fallback,
  so no GPL `espeak-ng` is compiled in.

### The user's OWN voice, and the user's cloned voice

- **Their own voice, recorded:** when the user wants to narrate themselves
  ("I'll talk over it", a silent screen recording), don't generate TTS: point
  them to the editor's **Audio tab → Record voiceover**. The preview plays from
  the playhead while their mic records; pausing cuts the gap; the take lands as
  a normal audio overlay (`voiceover-*.wav`, in `project.read` under
  `audioOverlays[]`). With "Transcribe for captions" on (default), its words
  go into the transcript like `project.add-audio --transcribe`. You can't
  record their voice yourself.
- **Their cloned voice, on this computer (first choice, 2.1.65+):**
  `voice.list` → speak an existing voice with
  `media.generate-narration --model=zonos3-local --voice=<id or name>
  [--language=ta]`. No voice yet, ask how they want to make it (`chat.ask`:
  record now, or use a recording of them):
  - **Record now** (they have no recording, or say "record"):
    `voice.record [--name="Kamal"]` opens PandaStudio's recorder in the window
    they are using, on Home or in a project (2.1.66+). They read a short
    passage aloud (at least 8 s, about 20 s is best, up to 60 s), name the
    voice and tick the consent box there; the app makes the voice. In
    PandaStudio's own chat, END YOUR TURN right after it, without listing the
    steps: their next message says the voice they saved ("I recorded my voice
    and saved it as ..."), or that they closed the recorder. Other agents:
    `job.wait` its jobId (`{ made, voice | reason }`; give it a few minutes).
    Never tell the user to go find the panel instead.
  - **From a recording:** `voice.create --name="Kamal" --sample=<a recording
    where ONLY they speak, no music> [--sampleStartMs= --sampleDurationMs=20000]`
    (ASYNC: `job.wait`; at least 8 s and up to 60 s used, about 20 s of clear
    speech is best). The user confirms on a card that it is their voice or they
    have the speaker's permission: never clone someone else's voice.
  The first voice downloads the ~1.2 GB model once (progress shows in the
  recorder or the job). In the editor the same lives in AI Voiceover → **Add
  your voice** (record now or pick a file). Free and offline afterwards, so
  prefer it over cloud clones. `voice.rename` / `voice.delete` (asks the user)
  manage them.
- **Other languages in their voice (2.1.67+).** The voice is made from one
  language; in another it keeps that accent and sounds a bit less like them.
  What the app does on its own: English words and numbers glued to an Indian
  suffix ("video-வை", "2025-ல்") are separated so they are read as words, not
  spelled out letter by letter or digit by digit; Indian languages (hi, ta,
  te, kn, ml, bn, mr, gu, pa, or, ur) get a native accent by default, which
  made voices from outside India clear (Tamil/Hindi 50-120% errors -> 1-6%)
  and keeps an Indian voice almost as it is. Pass `--accent=own` to keep their
  exact accent (the user prefers sounding like themselves over clarity).
  To sound MOST like them in a language, add a sample of them speaking it:
  `voice.record --voice=<id or name> --language=ta` opens the recorder with a
  Tamil passage (in-app chat: end your turn; the note says "I recorded a
  Tamil sample for my voice ..."), or `voice.add-language --voice= --language=
  --sample=<file of them speaking it>` (job, consent card). That language
  then always uses it (`voice.list` voices[].languageSamples);
  `voice.remove-language` undoes it. Offer this when they say a language
  "doesn't sound like me", never to someone who doesn't speak it.
  Languages marked `weak` in `voice.list` (Hebrew) are often unclear: offer
  Fish Audio or ElevenLabs there.
- **Cloud clone alternatives:** with **Fish Audio** connected (`connector.list`),
  it is excellent for voice cloning and natural speech.
  `connector.call --connector=fishaudio --tool=create_voice_clone` (their
  sample, their go-ahead), then `text_to_speech`, `media.import` the audio URL
  and `project.add-audio --transcribe=true` (detail: connectors.md).
  `--model=elevenlabs-direct` uses the user's OWN ElevenLabs account (pass the
  voice name or voice_id; needs ElevenLabs connected in Settings → Connectors).

### Narrations and voiceovers in the transcript

The transcript is everything said on the timeline: the main clips and the audio
tracks that carry speech. A track's words come in with the track, or later
with `transcript.transcribe`:

- **A generated narration is in BY DEFAULT.** `project.add-audio` with a file
  from `media.generate-narration` times the narration's SCRIPT against its
  audio (local speech recognition; no cloud, no cost) and returns a
  `transcribeJobId`: `job.wait` it before `caption.toggle` or any transcript
  verb. The words are exactly the script (names spelled as written, not as
  heard). Without the local transcription model they are spread by length
  (`alignment.method: "proportional"` in the job result: tell the user captions
  may drift, and that Settings > Transcription has the model).
  `--transcribe=false` keeps a narration out (sung / non-speech).
- **A voice track is in BY DEFAULT too**: `--audioKind=voice` (or a
  `voiceover-` / `narration-` file name) transcribes it on add.
- **Any other VOICEOVER** (an uploaded VO, a TTS file from elsewhere): pass
  `--transcribe=true` (or `--audioKind=voice`) to transcribe its speech with
  the user's engine. Do NOT pass it for music or ambience. The job fails loudly
  when the audio has no recognisable speech; check its status.
- **Tracks already on the timeline without words** (imported earlier, added
  without `--transcribe`; report #282: b-roll + voiceover m4a files, so titles,
  descriptions, chapters and Shorts all said "no transcript"):
  `transcript.transcribe` transcribes the clips AND every voice track without
  words (generated narrations are timed from their script). A track it can't
  tell from music (no audioKind, kind guessed from length) is never transcribed
  unasked: the reply lists it in `skippedOverlays` (reason `unknown-kind`).
  If it is the voice: `transcript.transcribe --overlayIds='["audio-3","audio-4"]'`
  (any kind; `--force=true` redoes one; per-run `--language` / `--provider`
  apply to the tracks too). The job result has `transcribedOverlays` and
  `overlayFailures` (a track with no speech fails alone; the rest land).
- **The words live on the overlay** (`audioOverlays[].transcript`, file time)
  and join the transcript where it plays: `project.update-region` moving it
  moves them, `media.regenerate-narration` re-times them, `project.remove-audio`
  removes them, undo / redo in the editor keeps them in step. `transcript.get`
  marks them `sourceOverlayId`; captions and AI edits include them, but cuts
  (`delete-words`, `remove-fillers`, `find-issues`) never touch them (they would
  cut the video under them): change a narration's words with
  `media.regenerate-narration --text`.
- **Older projects:** `transcript.align-narration --id` aligns every narration
  that has a script but no words (the editor does the same when it opens the
  project); `--regionId=audio-N --force` re-times one; `--include=false` takes
  one out, `--include=true` puts it back.
- `audioPath` must be an existing absolute file (a missing/empty path →
  `audio_file_invalid`; check the variable isn't empty).

```bash
NARR=$(pandastudio media.generate-narration --text="..." --json | jq -r '.data.audioPath')
OUT=$(pandastudio project.add-audio --id=$ID --audioPath="$NARR" --startMs=0 --json)
pandastudio job.wait --id=$(echo "$OUT" | jq -r '.data.transcribeJobId') --json
pandastudio caption.toggle --id=$ID --enabled=true   # now has words to render
```

For a from-scratch promo with narration, generate the VO FIRST and time each
scene to its line (TTS runs longer than you'd guess; see promo-and-mg-videos.md
"Audio: decide voiceover & music FIRST").

## B-roll generation (the user's image connector)

PandaStudio ships with a project-level image-gen verb that runs on the
user's own image connector: GPT Image 2.6 on Replicate when it's
connected, otherwise on Higgsfield (Flare for new images, Sunburst when a
reference image is passed). Use it to author B-roll,
concept stills, mood-board frames, stickers, or reference imagery for
explainer beats — without leaving the editor.

**Ask first, always.** Generating spends the user's credits. Before any
generation, ask whether they'll give their own pictures, want them generated,
or want none, and generate only after a yes (SKILL.md "B-roll beats").

### The verb

```bash
pandastudio media.generate-image \
  --prompt="cinematic 35mm photo, sunlit modern desk with vintage typewriter, warm tones, shallow depth of field" \
  --aspectRatio=3:2 \
  --quality=medium
# → { imagePath: "/Users/.../generated-images/<ts>-cinematic-35mm.webp",
#     provider: "replicate", model: "openai/gpt-image-2.6-flare", ... }
```

**Aspect ratios:** `1:1`, `3:2`, `2:3`, `4:3`, `3:4`, `16:9`, `9:16` (both
connectors take them natively). Use `16:9` / `9:16` for a full-frame still in
a 16:9 / 9:16 video; `3:2` / `2:3` still work and leave room to crop in a wrap.

**Stickers:** `--transparent=true` returns a trimmed PNG with alpha (the
subject cut out). Check `transparency` in the result (`native` / `keyed`
worked; `none` means the background stayed, say so) and place it as an
overlay.

**Needs an image connector.** With neither Replicate nor Higgsfield connected
the verb fails with `details.code: "NO_IMAGE_CONNECTOR"`. Don't loop on this
and don't swap in text cards: ask the user for their own images (or use
images already in the project folder) and continue with those; mention once
that connecting Replicate or Higgsfield in Settings → Connectors lets you
generate them. Each call is a paid generation on the user's account: never
re-run one that failed without telling them.

### ⚠ Don't drop a flat photo straight into the timeline

A still image cut between A-roll always reads as amateur. Per
motion-philosophy Law #4 (*"Camera never sleeps"*), every B-roll
beat needs at least one micro-motion layer. The two-step recipe:

```bash
# 1. Generate the still
RES=$(pandastudio media.generate-image \
  --prompt="<visual prompt>" --aspectRatio=3:2 --json)
IMG=$(echo "$RES" | jq -r '.data.imagePath')

# 2. Wrap it in a Ken-Burns + vignette HTML and render to WebM
#    (use the canonical B-roll shell below)
JOB=$(pandastudio motion.render-html \
  --html="$BROLL_HTML" \
  --aspectRatio=16:9 \
  --durationMs=4000 \
  --json | jq -r '.data.jobId')
WEBM=$(pandastudio job.wait --id=$JOB --json | jq -r '.data.job.result.outputPath')

# 3. Drop into the project at the matching transcript moment
#    (--file MUST be quoted — the path contains a space, see the
#     "ALWAYS QUOTE THE --file PATH" warning above)
pandastudio project.add-motion-graphic \
  --id="$PID" --file="$WEBM" --atMs=$BEAT_MS --durationMs=4000
```

### Canonical B-roll HTML shell

The Ken-Burns + vignette + grain shell that wraps a generated still (so it
never reads as a flat photo) lives in [`reference/examples.md`](reference/examples.md)
under "B-roll Ken-Burns shell" — copy it, drop the image path into `<<IMG_PATH>>`,
render with `motion.render-html --durationMs=…`.

### When to reach for B-roll

| Beat | B-roll move |
|---|---|
| Host says "imagine X" / "picture this" | Concept still that visualises X — 3-4s, host audio under |
| Host names a product / tool / place | Product still or location photo — 2-3s, single zoom |
| Host says "studies show" / "research shows" | Abstract data-vis aesthetic still (charts, lines on dark bg) — 3s |
| Mid-explainer pause ("...") | Pattern break still — texture, atmosphere, no humans — 1.5-2s |

### Density rules

- **Max 1 generated B-roll per 8 seconds of host runtime.** More than that and the host disappears from their own video. The viewer wants the *person*, B-roll is seasoning.
- **Minimum 1.5s on screen.** Anything shorter feels like a glitch.
- **Pair with a clip-transform-region for camera-only Mode A/C.** B-roll plays in one half, host stays visible in the other half — see `reference/video-authoring.md` §5b. Never let B-roll cover the host's face.
- **Quality `low` for first-pass exploration**, `medium` for the keeper. Don't burn `high` until the prompt is locked.
- **Reuse `referenceImagePath`** to keep visual continuity across multiple B-roll stills in the same video — pass the first generation as the reference for subsequent ones.

### What this verb is NOT for

- **YouTube thumbnails** — use `export.generate-thumbnail` (it's tied to an export entry and tracks iteration history).
- **Logos / brand marks / typography** — image-gen wrecks fine type. Author those as HTML in `motion.render-html`.
- **Anything with text overlays** — generated text can still come out wrong. Generate a clean photo, add text via the motion-graphic wrap.



## AI presenter with Seedance (camera footage without a shoot)

Seedance 2.5 (Replicate `bytedance/seedance-2.5`) generates a realistic talking
presenter WITH her own voice and lip sync in one pass. No separate TTS track is
needed. Reach for it when a recipe or edit needs a camera layer and there is no
real footage (examples, demos, faceless-with-a-face explainers).

One verb runs it: `media.generate-presenter`. It is ASYNC: it returns `{ jobId }` at
once, and `job.wait` (give it `--timeoutMs=900000`; a take takes 5 to 10 minutes)
returns `{ videoPath, durationMs, width, height }`, the take in
<userData>/generated-avatars/.

```bash
pandastudio media.generate-presenter --durationSec=18 --aspectRatio=9:16 \
  --prompt='A woman in her early thirties, cream knit sweater, sitting at a desk by a
window in a bright home office, speaking straight to camera: "Most people think good
lighting needs expensive gear. It does not. Turn your desk to face a window and switch
off the ceiling light." Voice: warm, mid-pitch, unhurried, close microphone, quiet room.
No music, no sound effects. Single continuous locked-off medium close-up, tripod, no
camera movement, no cuts, same framing and lighting throughout.' --json
```

Do not add `media.generate-narration` on top: the voice is already in the file.

**Real people.** `referenceVideos` / `referenceImages` keep a person's look and
`referenceAudios` drives the lip sync ([Video1], [Image1], [Audio1] in the prompt). But
Seedance refuses a REAL person's face as a reference, photo or video, with "flagged as
sensitive (E005)" (confirmed Sep 18 2026 on the user's own footage). Don't retry or try to
disguise the face. To put the user on camera, use their own recording. The same refusal hits an
earlier Seedance take used as a reference (its face is photoreal too): to bring back the
same generated presenter for another shot (a listening take, a second angle), reuse the
same written description and `--seed`, and check the face matches.

**Speaking in the user's own voice** (no ElevenLabs plan needed):
`media.generate-narration --model=voice-clone --voiceSample=<their recording> --voiceSampleStartMs=… --voiceSampleDurationMs=15000`
clones the voice from 10 to 20 s of their clean speech (Chatterbox). Keep each call to one
or two sentences (it drops words from long scripts), transcribe each take and redo any
that miss a word, then join them. `speed` below 1 slows a fast speaker (0.55 is its
slowest), and an ffmpeg `atempo` stretch fine-tunes the length. Only the user's own voice,
or one they have permission to use.

Rules that make it work:

- **One take, at most 30 seconds.** Each generation invents its own voice, so
  keep the script under ~70 words and make it ONE take. Two takes can sound
  like two different people.
- **Describe the person in words.** Uploading a photo of a realistic face as
  `image` or `reference_images` is rejected as sensitive (E005). Describe age,
  look, clothing and setting in the prompt instead.
- **Dialogue in double quotes**, with `generate_audio: true`. Add a voice line
  (age, accent, tone, pace, "close microphone, quiet room") and "no music, no
  sound effects".
- **Lock the camera**: "single continuous locked-off medium close-up, tripod,
  no camera movement, no cuts, same framing and lighting".
- Inputs: `durationSec` 4-30, `resolution` 480p or 720p, `aspectRatio` 16:9 or 9:16,
  `seed`. A script runs at about 2.4 words a second, so size the take to the words.

```bash
# 1. Generate the take (the verb downloads it for you; no media.import step)
JOB=$(pandastudio media.generate-presenter --durationSec=30 --prompt='...' --json | jq -r '.data.jobId')
PRESENTER=$(pandastudio job.wait --id="$JOB" --timeoutMs=900000 --json | jq -r '.data.job.result.videoPath')
# 2. Check the words: new project from it, transcribe, compare with the script
# 3a. Camera-only video: project.new --withMedia=<path>, then edit as usual
# 3b. Presenter over a screen track: put the screen video on the main track and
#     attach the presenter as its camera (make the screen track the same length).
#     A silent screen track takes the presenter's voice automatically
#     (audio=auto); then transcribe so transcript edits cut both.
pandastudio project.set-clip-webcam --id=$ID --clipIndex=0 --webcam="$PRESENTER" --json
pandastudio transcript.transcribe --id=$ID --json   # then job.wait
pandastudio project.set-webcam-layout --id=$ID --preset=picture-in-picture \
  --cropX=0.3 --cropY=0 --cropWidth=0.4 --cropHeight=1 --cx=0.17 --cy=0.5 --scale=2.9
```

Tell the user the presenter is AI-generated and that platforms may require a
disclosure label.

## AI video with MiniMax H3 on fal (`media.generate-video`)

PandaStudio 2.1.58 and later. Generates a real moving shot with MiniMax H3 on
the user's OWN fal account (Settings > Connectors > fal: they paste their fal API
key, PandaStudio checks it with fal and stores it encrypted; generations bill
their fal credits, never PandaStudio's). Two modes, picked by the arguments:

- **Text to video**: `--prompt` only. `--aspectRatio` 16:9 (default), 9:16,
  1:1, 4:3, 3:4, 21:9. Match the project (9:16 for Shorts).
- **Image to video**: `--image` (first frame) and/or `--endImage` (last
  frame): an absolute path (PNG, JPEG, WebP; uploaded to fal for you) or an
  https URL. The clip takes the image's shape, so `--aspectRatio` is refused;
  crop the still first. Describe the MOTION in the prompt, not the picture.
  Pairs well with `media.generate-image`: generate the still, then animate it.

Models (`--model`):

| model | what | seconds | resolution | list price / s |
|---|---|---|---|---|
| `h3` (default) | MiniMax H3 | whole seconds 5 to 15 | 480P, 768P (default), 2K, 4K (upscales of 768P) | $0.05 / 0.06 / 0.13 / 0.16 |
| `h3-max` | fal's post-trained H3 | 0.92 to 15 | 480P, 768P (default), 1080P | $0.05 / 0.08 / 0.16 |
| `h3-max-turbo` | faster, cheaper Max | 0.92 to 15 | 480P, 768P (default), 1080P | $0.025 / 0.04 / 0.08 |

Out-of-range values fail before anything is sent (nothing is clamped
silently). The result's `estimatedCostUsd` is fal's list price; fal bills.

**The user picks the model, with the prices in front of them.** Before
generating, call `media.video-models --durationSec=<planned length>` (free) and
show the choices: in PandaStudio's chat one `chat.ask` card, an option per model
that `fits`, labelled with its price for this clip, detail = its `bestFor`
and resolution, `recommended` = the returned `recommended`; in another agent, a
short list. End your turn and generate with the model they choose. Several
shots: one card for the whole batch, prices summed. Skip the card only when
the user already named the model.

```bash
pandastudio media.video-models --durationSec=6 --no-launch --json
# → { recommended: "h3", options: [
#     { model: "h3", label: "MiniMax H3", costUsd: 0.36, bestFor: "MiniMax's own model; the only one with 2K and 4K", ... },
#     { model: "h3-max", label: "MiniMax H3 Max", costUsd: 0.48, ... },
#     { model: "h3-max-turbo", label: "MiniMax H3 Max Turbo", costUsd: 0.24, ... } ] }
pandastudio chat.ask --question="Which model for this 6 s clip (768P)?" \
  --options='[{"label":"MiniMax H3 · $0.36","detail":"MiniMax'"'"'s own model; 2K and 4K"},{"label":"MiniMax H3 Max · $0.48","detail":"Best motion and detail; 1080P"},{"label":"MiniMax H3 Max Turbo · $0.24","detail":"Fastest and cheapest"}]' \
  --recommended="MiniMax H3 · $0.36"
# (end the turn; their answer arrives as the next message)

pandastudio media.generate-video --no-launch --json \
  --prompt="Slow dolly in on a ceramic coffee mug on a wooden desk by a rainy window, steam rising, soft morning light, shallow depth of field" \
  --durationSec=6 --aspectRatio=16:9
# → { jobId, model: "h3", endpointId: "minimax/h3/text-to-video", estimatedCostUsd: 0.36 }
pandastudio job.wait --id=<jobId> --timeoutMs=600000 --no-launch --json
# → { videoPath: ".../generated-videos/fal-h3-....mp4", durationMs, width, height,
#     provider: "fal", model, endpointId, mode, resolution, requestId, expandedPrompt? }

# Animate a still (first frame), vertical comes from the image:
pandastudio media.generate-video --no-launch --json \
  --image=/abs/path/hero.png --prompt="The camera slowly orbits right, hair moves in the wind" --durationSec=5

# Place it: moving B-roll over the speaker, or a beat on the main track
pandastudio project.add-motion-graphic --id=$PID --file="<videoPath>" --atMs=12000 --durationMs=<durationMs> --no-launch --json
pandastudio project.add-clip --id=$PID --media="<videoPath>" --no-launch --json
```

Rules:
1. PAID. Generate only when the user asked or agreed, after showing the
   model options with prices (`media.video-models`) and getting their pick.
   One call per shot.
2. Never retry a failed, canceled or timed-out job on your own: the request
   may still finish and bill. Errors name the fal `requestId`; the user can see
   it at fal.ai/dashboard/requests.
3. Errors that fail at once (no job, nothing billed): `INVALID_ARGS`,
   `FAL_NOT_CONNECTED` (relay `details.howToConnect`: the user connects fal in
   Settings > Connectors; never ask for the key in the chat),
   `FAL_OFF_FOR_CHAT` (the user switched fal off for this chat). A key fal
   refuses mid-job fails the job with "fal refused the API key" and marks fal
   as needing a new key in `connector.list`.
4. `--promptExpansion` (`balanced` default, `fast`, `quality`, `disabled`) is
   fal's prompt rewriting; `disabled` sends the prompt word for word.
   `--seed` for a repeatable take.
5. fal has no `connector.tools` / `connector.call`: this verb is the way in.

## Faceless videos — the full pipeline

A "faceless" video is **narration carrying the story over AI-generated IMAGES
that DEPICT each beat**, with slow Ken-Burns motion. No face, no camera (the
format behind history/mystery/educational channels). Each scene MUST be a real
image that SHOWS the beat ("the cyclops" → *a one-eyed giant in a torch-lit
cave*, NOT a card with the word "Cyclops"). The words belong in the voiceover.
Motion-graphic text scenes are the WRONG tool here; use them only for an
optional title card or a lower-third stat.

**Build the scenes in ONE call: `project.add-narrated-scenes`.**

1. **Ask the user first, in one question card:** how often the picture
   changes (long video default: one every 15 s, about 40 pictures for 10
   minutes; a Short: one every ~4 s) and where pictures come from: generated
   (paid, their image connector), free pictures from public sources
   (`scenes[].search`), their own, or a mix.
2. **Break the topic into scenes at that pacing.** One clear VISUAL idea per
   scene; at 15 s that is 2 to 4 sentences (about 35 to 40 words). Each long
   scene is held with a slow zoom AND a drift across the picture, so it never
   sits still.
3. **Give each scene its picture:** a LITERAL `prompt` (subject, setting,
   lighting, mood, no on-screen words) plus ONE shared art style, or a
   `search` of a few concrete words for a free picture (real places, people,
   objects and events find the best ones: "Hagia Sophia interior",
   "Visigoth warriors illustration"), or both (search first, generate only
   when nothing free fits).
4. **One call:**

   ```bash
   pandastudio project.add-narrated-scenes --id=$PID --aspectRatio=16:9 \
     --style="cinematic oil painting, dramatic chiaroscuro light, rich earthy colours" \
     --model=elevenlabs-direct --voice="<their voice>" \
     --scenes='[{"say":"In 476, a teenage emperor handed over his crown.","prompt":"A frightened boy emperor handing a laurel wreath to a bearded general in a dim marble hall"}, {"say":"The city he lost had stood for a thousand years.","search":"Roman Forum ruins"}, …]'
   pandastudio job.wait --id=<jobId> --timeoutMs=1800000
   ```

   It voices the WHOLE script as one take (omit `model` for the workspace
   default, local Kokoro, which reads a long script in one go; `audioPath` =
   the user's own recording of exactly these lines), makes the pictures 4 at a
   time while it is voiced (the shared `style` keeps the look consistent;
   `styleReference`, a picture or `"first"`, only when ONE character must be in
   every picture: it copies the reference's people into all of them and is
   about 4x slower), times the script against the take with local speech
   recognition, and places everything in one write: each picture a full-frame
   image clip (kind `image`) with a slow move (zoom in / out alternating, a
   drift every third, and on every scene of 9 s or more), changing ~150 ms before its line's first word, and the
   narration as the voice track with its words in the transcript (captions and
   style planning work at once). Returns `scenes[{ index, say, startMs, endMs,
   clipId, imagePath, borrowedPicture? }]`, `pictures{ generated, found, own,
   failed, credits? }`, `narration`, `timingsMs`, `warnings`.
   **Free pictures** (`search`): Wikimedia Commons and Openverse always,
   Pexels and Pixabay when the user added their free keys (Settings →
   Connectors). Only licences fit for a monetised, cropped video come back
   (public domain, CC0, CC BY, CC BY-SA, Pexels, Pixabay); each picture is
   used once per video. `pictures.credits` lists the CC BY / BY-SA credits:
   put them in the video description. For the user to choose pictures
   themselves: `media.search-images --query=<words>` (thumbnails, licence,
   credit), then `--download=true --pick=<n>` for `scenes[].image`.
   A picture that failed twice borrows its neighbour's (`borrowedPicture`):
   regenerate it with `media.generate-image` and swap it in with
   `project.replace-clip-media --clipId`. When the image service stops (out of
   credit, signed out) the rest borrow pictures too and `warnings` says why:
   tell the user. **No image connector?** Scenes with a `prompt` and no
   `search` fail before anything is spent (`NO_IMAGE_CONNECTOR`): use free
   pictures (`scenes[].search`) or ask the user for their own
   (`scenes[].image`).
5. **Faceless long-form:** `style.plan` with the faceless-long pack, story
   mode, adds the title, detail pushes, cutaways, place labels, captions and
   the score. Otherwise continue with step 7.

**The user recorded the narration without a script** (they spoke freely):
`project.add-voiceover --id=$PID --audioPath=<file>` (`job.wait`) puts the
take on the timeline as the voice track and returns its `beats`; generate one
image per beat and place it with `media.image-to-video --id=$PID
--imagePath=<img> --durationMs=<beat.durationMs>` in beat order. Never cut or
re-voice the take. (`media.image-to-video` is also the tool for a single extra
still: with `--id` it appends an image clip with an editable motion region and
returns `clipId`, `regionId`, `startMs`; `--atMs` makes it a cutaway over
footage; without `--id` it bakes an MP4.)

7. **Polish (expected):** a score under the narration: `project.compose-soundtrack
   --style=calm` (or `--style=short` for a Short) composes music and hits from
   the timeline and ducks it under the voice; for a long video (over ~3 min) a
   quiet library bed (`asset.list-music` → `project.add-audio --ducking=true`,
   volume ~0.15) is the better choice. Then burned captions
   (faceless viewers often watch muted; the narration's words are already in
   the transcript), maybe ONE title card at the top.
8. **Export** (16:9 for YouTube, 9:16 for a faceless short).

**Timing rule:** `project.add-narrated-scenes` does the timing (each picture
changes on its line's first word, on the 30 fps grid); never re-time the
pictures by summing narration lengths.

## Downloading online video (`media.download-url`)

Brings a video, or just its audio, from a page link into PandaStudio: YouTube,
Vimeo, archive.org, X, TikTok and the other sites yt-dlp supports. Use it when
the user hands you a link ("download this and cut it into a short", "use this
clip as B-roll", "grab the audio of my podcast upload").

**Rights first.** Only download what the user owns or has the rights to use:
their own uploads, Creative Commons or public-domain footage, footage they've
licensed. If the link looks like someone else's content and the user hasn't
said they can use it, ask before downloading. Don't lecture beyond that.

```bash
# Whole video (1080p max, H.264 MP4 preferred) → a new project
JOB=$(pandastudio media.download-url --url="https://www.youtube.com/watch?v=..." --json | jq -r '.data.jobId')
pandastudio job.wait --id=$JOB --timeoutMs=600000 --json   # → .data.job.result.path
pandastudio project.new --withMedia="<path>"

# Only the part you need (source time), placed straight into a project
pandastudio media.download-url --url="https://vimeo.com/..." --startMs=60000 --endMs=95000 \
  --addToProject=$PID --as=clip          # appends to the main track

# B-roll over the timeline (muted overlay), or an audio track
pandastudio media.download-url --url=... --addToProject=$PID --as=overlay --atMs=12000
pandastudio media.download-url --url=... --addToProject=$PID --as=audio --atMs=0
```

- **Async.** Returns `{ jobId }`; `job.wait` it (long videos: `--timeoutMs=600000`
  and re-wait on `timedOut`). The result: `{ path, kind, title, durationMs,
  sourceUrl, uploader, bytes, imported? }`; `imported` has the `clipId` /
  `regionId` when `addToProject` was set.
- **Cut early.** For a short from a long video, pass `startMs`/`endMs` rather
  than downloading an hour: faster, smaller, and the cut is frame-accurate.
- **Limits.** Over 120 minutes is refused unless `maxMinutes` is raised (max
  600); files over 8 GB are refused. Playlists, channels and live streams are
  refused: ask for a single-video link.
- **Errors say why** (code in brackets): `unsupported_site`, `private`,
  `age_restricted`, `sign_in_required` (the site wants a signed-in account),
  `geo_blocked`, `unavailable`, `live`, `playlist`, `too_long`, `too_large`,
  `network`, `disk_full`. For private / age-restricted / sign-in videos, tell the
  user to download the file themselves and import it; don't retry.
- **Engine.** yt-dlp is fetched on first use (checksum-verified against the
  release's SHA2-256SUMS), kept current every few days, and updated
  automatically when a site change breaks a download. The first download takes
  a little longer. Needs the media engine (FFmpeg) installed.
- Direct file links (an `.mp4` URL a generation service returned) still go
  through `media.import`.
