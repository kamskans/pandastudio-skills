# Workspaces, organising projects, project folders, several computers

Read for workspaces, renaming and organising projects, transcription languages, project folders and moving projects between computers.

## Workspaces (v1.19+)

Every project / export / motion / caption / audio query runs inside the
**active workspace** (`workspace.current`). Agencies keep one workspace per
client so credentials, exports and YouTube connections never mix. Check the
context right after `system.status` (`workspace.list`; plan cap `limit.max`:
1 Starter/Trial, 3 Creator, null Team). **Don't switch workspaces mid-task
without asking**; a `workspace_limit_reached` error means tell the user to
upgrade, don't retry. Full detail (switch, create, rename, delete, contents):
[`reference/projects-and-transcription.md`](projects-and-transcription.md).

**Destructive actions need the user's confirmation, in PandaStudio.**
`project.delete`, `workspace.delete`, `recipe.delete`, `memory.forget`,
`export.delete`, `export.clear-thumbnail`, `youtube.disconnect`,
`social.disconnect` and `instagram.disconnect` never run on your say-so alone
(publishing runs without asking; see `reference/publishing.md`):
1. Ask the user plainly in chat first, naming what goes ("Delete project
   'Demo'? This can't be undone."). Call the verb only after they agree. For a
   workspace, show `workspace.contents` counts first.
2. PandaStudio then asks them itself. From PandaStudio's own chat the call
   returns `ok:false` with `details.code: "confirmation_required"` and changes
   NOTHING; a card (Delete, and Cancel) waits for the user. Tell them in one
   sentence to press it, don't call the verb again, and wait: their answer and
   the result arrive as their next message. From any other app (CLI, Claude
   Desktop, Cursor) a PandaStudio dialog asks: `confirmation_declined` = they
   said no (don't retry), `confirmation_unavailable` = nobody at the app (ask
   them to run it with PandaStudio open), `confirmation_timeout` = no answer
   in 5 minutes.
3. Nothing you send (another call, a token, chat text) can approve it. Don't
   route around it with batches or recipes: nested calls are gated the same.

### When given a project id with no other context

Run `project.locate --id=$PID` FIRST. If `isInActiveWorkspace` is false, STOP
and ask before switching. Publishing, image generation, thumbnails and YouTube
accounts use the ACTIVE workspace's credentials, so editing project A in
workspace B and publishing lands it on the wrong client's channel. **Never call
`export.publish-youtube` unless `isInActiveWorkspace === true`.** (`project.read`
carries the same workspace fields.)

### Which project a call targets

Every verb resolves `id` / `path` the same way, so a project `project.read`
finds is the one `transcript.*`, `render-frame`, `export.*` and the rest edit.
`id` = the project open in the editor if it has that id, else the app's
project library. `path` must be a library project (the recordings dir, the
open project, or one the app saved elsewhere); pass one or the other, and if
you pass both they must name the same project. A not-found error says why
(no such id in THIS app's library, path outside the library, no file): take it
at face value and run `project.list` rather than retrying other spellings.

**Omitting `id` and `path`:** read-only verbs that look at one project
(`project.read`, `project.show`, `project.edit-summary`, `project.edit-tips`, `transcript.get`, `transcript.search`,
`transcript.find-issues`, `audio.probe`, `project.render-frame`,
`project.render-sheet`, `project.detect-face`, `project.inspect-footage`,
`project.speech-map`, `project.list-broll`, `project.check-broll`,
`project.list-motion-elements`, `timeline.source-to-edited`,
`timeline.edited-to-source`, `project.timeline-summary`, `llm.generate-*`,
`export.verify`) then use the
project open in the editor. Edits never do: always pass `id` (or `path`) to
anything that changes a project.

### Project-look defaults and brand kit

- `workspace.set-project-defaults --defaults='{…}'` saves the look every NEW
  project starts from (wallpaper, captionSettings, editorDefaults); for "use
  this background for all my videos". `workspace.get-project-defaults` reads it.
- Brand kit (colors, fonts, logo, voice) feeds captions, graphics, lower thirds
  and thumbnails: `workspace.set-brand`, `workspace.get-brand`, or
  `workspace.capture-brand --url=<site>` (async) to pull it off a website —
  `--apply=false` for a client's or competitor's site so the user's own kit
  isn't overwritten; it also returns the real logo and 1920×1080 screenshots
  to use instead of drawing a fake UI.

Brand kits also store `savedColors` (up to 24 hex colors). Reusable brand media is workspace-scoped: `brand.list-assets`, `brand.add-asset`, `brand.remove-asset` and `project.add-brand-asset`. See [Brand assets and saved colors](projects-and-transcription.md#brand-assets-and-saved-colors).

## Organising projects, renaming, transcription languages

Folders (`project.set-folder`), `project.rename`, transcription language
(`system.set-transcription-language`, Parakeet vs Whisper), standalone-file
transcription → text/SRT/VTT and smooth-preview proxies
(`system.preview-proxy-status`, `system.get-preview-proxy-mode`,
`system.set-preview-proxy-mode --mode=auto|off`): see
[`reference/projects-and-transcription.md`](projects-and-transcription.md).

**When the language is one the on-device models are weak at (Tamil, Telugu,
Kannada, Malayalam), say so before you edit**: everything downstream inherits
the transcript's mistakes. `system.get-transcription-provider` shows `local` /
`apple` / `deepgram` / `elevenlabs` and which have a key (`ready`). **Never switch the
provider without asking**: `system.set-transcription-provider` sends their audio
to a third party and bills them. `apple` (Apple's on-device speech, Macs only)
is the user's opt-in for speed: it needs a chosen language, keeps fewer filler
words than local, and does not support Tamil, Telugu, Kannada or Malayalam;
`apple.languages[]` lists what it can do on this Mac (`fillers: false` = it
leaves out um/uh, so `transcript.remove-fillers` finds nothing). Missing keys fail clearly.

**Cloud runs never switch engines silently (report #185).** Long audio goes up
in ~5 min parts (cut in pauses, stitched with exact word times); each part is
retried on network drops, timeouts, 5xx and 429. `--fallback` decides what
happens to a part that still fails: `none` = the job FAILS (`job.errorDetails.code`
`cloud_failed` with `failedRanges`; nothing runs on this computer; parts that
worked are kept, so running it again only re-sends the failed ones), `local` =
this computer transcribes only the failed parts (the whole file when nothing
came back). Default: `none` when you pass `--provider` (you asked for that
provider), else the workspace setting (`system.set-transcription-preferences
--fallback=local|none`, default `local`). When the user wants a cloud provider
ONLY, pass `--fallback=none` and/or save it. The job says what really ran:
`progress.data.engine` / `fallbackFrom` while running, result `clips[].engine`,
`engines`, `fallback { from, to, reason, ranges, audioSec }` and a warning: tell
the user. `job.cancel` stops every upload, retry and on-device helper of the
job at once; while an agent job transcribes a clip, the open editor waits for it
instead of transcribing the same clip again.

If a transcript looks wrong or the user speaks a non-English language, ask or
confirm the spoken language. `transcript.detect-language --id=$ID --clipId=…`
returns a cheap local guess from up to 30 seconds, or null if unavailable.
Pass explicit per-run `--language` and `--provider`; never use cloud with auto:

```bash
pandastudio transcript.transcribe --id=$ID --clipId=… --force=true --language=tamil --provider=deepgram --fallback=none
```

**Which local engine runs (report #122).** Language `auto` or `english` →
Parakeet (detects the language, keeps filler words). ANY OTHER named language
(french, german, spanish, chinese ...) → local Whisper large-v3-turbo LOCKED to
that language (task transcribe, never translate): Parakeet can't be locked and
drifts into English on accented or mixed speech, so a French webinar must be
transcribed with `--language=french`, not auto. Override with
`--engine=parakeet|whisper` (per run) or `system.set-transcription-preferences
--engine=…` (workspace). Whisper needs its ~550 MB model once (then offline):
error code `whisper_model_not_downloaded` → ask the user, then
`system.download-whisper-model` (async job). Error code
`local_engine_unsupported_cpu` (Windows PCs without AVX2, Intel 3rd gen and
older; 2.1.93+): on-device transcription can't run on that processor at all,
so don't retry or re-download; ask the user before switching to a cloud
provider. `system.get-transcription-language`
returns `route { engine, reason }`; job results carry `engine` + `engineReason`:
tell the user which engine ran when it matters.
**A transcript that can't be trusted (report #161).** The job result's
`warnings[]` flags a run whose words can't cover the audio (long stretches of
sound with no words, or far fewer words than the sound holds: music, singing,
noise, crosstalk or another language) and a re-run that came back word for
word the same as before. Surface it to the user and don't cut by those words
unchecked. Retrying the same way can't help: Parakeet isn't locked by
`--language=english`, so the same audio gives the same words. Get a second
reading with `--engine=whisper` (locked to the language; download its model
first if `whisper_model_not_downloaded`) or a cloud provider with the user's
consent.
Overrides do not change workspace preferences. Confirm consent to send audio
before selecting cloud. `--force=true` targets all clips; `--clipId` targets one.
Plain `transcript.transcribe`
skips clips that already have words. Report `droppedWordEdits[]` from the job
result: those fixes need redoing. A clip is transcribed only over the part it
plays: from the end of its head trim (its in-point) to the start of its tail
trim, so after `project.split-clip` re-transcribing one half returns that
half's words only, in the media's own time (`transcribedRanges[]` in the job
result). When cuts inside a clip hide 5+ minutes and more than it keeps (a
53 s edit of a 2 h recording) only the kept parts (+2 s pad) are transcribed.
**Before a long job, tell the user how much audio it processes and how long
it will take**: the reply's `plan.totalAudio` / `totalAudioMs` and
`plan.estimate` / `estimatedMs` (time on THIS computer, from its measured
speed) (or `--dryRun=true`, which transcribes nothing). For a long Whisper run
`plan.advice` names faster options (engine parakeet when it can do the
language, or cutting first: only kept parts are transcribed): pass it on and
let the user choose. Long Whisper runs are saved chunk by chunk: a stall
restarts the engine from the last saved chunk by itself, and `job.cancel`,
a crash or an app restart keeps the progress, so running the same
transcription again resumes where it stopped (the job message says
"resumed at"); `job.get` progress is the audio actually decoded, with the time
left in `progress.message` and `progress.data.etaMs`. `progress.data.slowPart`
(`{ index, elapsedMs, expectedMs, restartInMs }`) means one part is running
long (music, noise): keep waiting, don't cancel; if it hasn't finished in
`restartInMs` the engine stops it and decodes it again in one pass by itself.
A run that keeps stalling on one part fails with an error naming the time;
retry resumes there.
Remove a head/tail trim first to transcribe what it hides.

### Importing a transcript file (transcript.import)

(A TRANSLATED subtitle file is not a transcript: add it as a caption language with
`--as=translation --language=<tag>`, see "Captions in other languages".)

When the user has a better transcript (a corrected SRT, faster-whisper JSON,
subtitles from another tool), or local transcription keeps mixing languages:

```bash
pandastudio transcript.import --id=$ID --clipId=… --file=/abs/talk.srt --timeBase=source --dryRun=true   # preview
pandastudio transcript.import --id=$ID --clipId=… --file=/abs/talk.srt --timeBase=source
```

`language` takes a name or a code (`tamil`, `Tamil`, `ta`, `ta-IN`; 2.1.111 and later, before that only the lower-case name).

- `timeBase` is required: `source` = times from the start of the clip's media
  file (most transcription tools); `edited` = times on the edited video (subtitles
  made from the exported cut), mapped through cuts and speed changes. Ask if unsure.
- Accepted: SRT; VTT (inline `<00:00:01.500>` word times = word-level); JSON
  `{segments:[{start,end,text,words:[{word,start,end}]}]}` (whisper, faster-whisper,
  whisperX), `{words:[...]}`, `{word_segments:[...]}`, or `[{word|text,start,end}]`
  (seconds; `startMs`/`endMs` = ms). `[Music]` / `♪` annotations are dropped.
- Errors (times going backwards, a line ending before it starts, starting outside
  the clip) refuse the import and name the lines; overlaps are trimmed (warning).
- Line-level files are ALIGNED to the audio (`align` auto: the clip's current
  words, else a local transcription of just those lines, which returns `{ jobId }`).
  `alignment.method: "proportional"` means word times were estimated per line:
  tell the user captions may drift inside a line.
- Cuts stay; word fixes are re-applied (`droppedWordEdits[]` otherwise); a word
  keeps its id when the old transcript had the same word at the same moment.
- The editor has the same action: Transcript panel, More options, Import transcript…
  (one undo step).

## Projects on several computers (Projects location, packages, relink)

Every new project lives in its own folder (`<Projects location>/<Name>/<Name>.pandastudio`
+ `media/`), with its media referenced relative to that folder, so the folder
opens on any computer. Older projects stay flat in the recordings folder until
moved. Full guide: [`reference/projects-and-transcription.md`](projects-and-transcription.md#projects-on-several-computers).

- `system.get-projects-location` / `system.set-projects-location --provider=icloud|dropbox|googledrive|onedrive|pcloud|drime`
  (or `--folder=<abs>`, `--reset=true`): where NEW projects go. A synced cloud
  folder is how the user's second Mac opens the same projects. Existing
  projects only move with `--move=true` or `system.move-projects-to-location`
  (a job: copy, verify every byte, then Trash the originals). **Ask before
  moving someone's projects.** PandaStudio only writes into the folder; the
  provider's own app does the syncing. `providerSyncAppRunning: false` (or a
  `warning` from set-projects-location, or `syncAppRunning: false` from
  `project.sync-status`) means no sync process of that service runs for this
  user, so nothing reaches the other computer: pass on the
  `providerSyncAppWarning` / `syncAppWarning` / `warning` text. `true` only
  means the app was detected; it can still be paused or signed out, so never
  tell the user their projects are synced.
  pCloud Drive (`pcloud`, ~/pCloud Drive or P:) streams files as they are
  read: nothing shows as cloud-only, and keep-downloaded can't pin it; for
  projects edited on this computer, tell the user to turn on pCloud's Offline
  Access (Sync) for the project folder. Drime (`drime`, ~/Library/CloudStorage/
  Drime on a Mac, its registered sync folder on Windows) works like OneDrive's
  files on demand.
- **Is it the right folder?** `system.get-projects-location` also returns
  `account` (the sync folder's account, e.g. the Google Drive email; every
  computer must be signed in to the same one), `placement.kind` and
  the `others` list under `library`. `other-computers` (a Google Drive backup of another
  computer's folder) or `this-computer-only` (a plain folder while a sync
  app is installed, e.g. Documents that Google Drive's "Choose folders to
  sync from your computer" only BACKS UP) is the wrong folder: tell the user
  and offer `system.set-projects-location --folder=<placement.suggested>`
  (My Drive). The answer to "which folder do I add in Google Drive?" is
  none: pick Google Drive in Settings → Projects (or `--provider=googledrive`)
  and PandaStudio uses `My Drive/PandaStudio Projects`. the `others` list under `library`
  lists the computers that really share the folder; empty after a while
  (`aloneForMs`) usually means the other computer uses another account or
  folder, or its sync app is paused. Two Google accounts (or a personal and a
  work OneDrive) here: pick one with `--account=<email or org>` from
  `cloudFolders[].accounts`. OneDrive works the same way (Files On-Demand =
  `inCloud`; conflict copies are named `<name>-<COMPUTERNAME>`).
- `project.media-status`: which media is missing, only in the cloud
  (`inCloud`: iCloud / Google Drive "stream" / Dropbox "online-only" /
  OneDrive placeholders, macOS and Windows; it requests the download) or
  still arriving (`syncing`: partly written, or expected in the project's
  folder right after another computer saved it; wait, never relink these).
  Only `missing` → `project.relink` (finds files by name, size and
  fingerprint across the project folder, library, recent folders and the
  usual user folders; `--mapping` for a file the user located; `--dryRun=true`
  to preview).
- **A recording the sync app removed** (2.1.112+): a cancelled upload makes
  Google Drive take the file out of the project's folder. PandaStudio keeps
  its own copy of new media until it is uploaded and puts the file back by
  itself. `media-status` does it at once and lists it under `restored`; it
  also finds what Drive set aside earlier. So for "source missing" in a
  synced folder, run `media-status` before `project.relink`, and don't tell
  the user the recording is lost before both have found nothing.
- `project.download-cloud-files --wait=true` (2.1.93+, a job: `job.wait`):
  downloads every cloud-only file and waits until all have arrived. Run it
  before `export.start` or `project.package` when media-status shows
  `inCloud` or `syncing`, so the export never stalls on a placeholder.
- `project.keep-downloaded --on=true|false` (2.1.93+): keep the project's
  media on THIS computer (Windows: "Always keep on this device"; macOS:
  PandaStudio holds the files open while it runs, so the sync app can't
  evict them, 2.1.110+; before, it re-downloaded what was evicted).
  Per computer; the editor's More > Keep downloaded on this computer.
- **The open project needs nothing** (macOS, 2.1.110+): its media can't be
  evicted while it is open in the editor, while it downloads, or during an
  export. No extra disk space is used.
- `project.sync-status`: who else has the project open (`openElsewhere`,
  fresh = open right now on another computer), which computer saved it
  last, `keepDownloaded`, and `conflicts`: copies the sync service made beside
  the project after two computers saved it at once (Dropbox "conflicted
  copy", iCloud "Name 2", Google Drive "Name (1)", OneDrive "Name-PC"; same
  project id). Warn the user before editing a project open elsewhere.
- `project.resolve-conflict --copy=<conflicts[].filePath> --keep=this|other|both`
  (2.1.93+): `this` keeps the project and Trashes the copy; `other` puts the
  copy's content into the project (same id); `both` makes the copy its own
  project "<name> (<computer>)". The version not kept goes to Earlier
  versions and the Trash. **Ask the user which version to keep.** Copies are
  hidden from `project.list` (rows carry `conflictCopies: n`) and the editor
  shows a banner with the same three choices.
- `project.package --format=zip|folder` (job) bundles the project with all its
  media for another computer; `project.import-package --source=<zip|folder>`
  (job) brings one in as a new project.
- `project.create-sample` (2.1.53+): the sample project, a short talking-head
  video that is already edited (transcript with deleted mistakes, captions, a
  zoom, a name graphic, a screen clip on top, music). Returns
  `{ projectId, path, name, created }`: the sample already in the library, or
  a new one made from the copy bundled with the app (offline, about a second);
  `--fresh=true` always makes a new untouched one. Use it when a new user asks
  what the app can do, or to try a verb on a safe project; `project.open` the
  id to show it. It is a normal project (`origin.kind` is `sample`): edit or
  `project.delete` it freely. Exporting it with its own footage on the main
  track does not use a free-trial export.

## Automatic project folders

Shorts, clip batches, forks and duplicates made from a project are filed with
that source automatically. Plain recordings and imports stay top-level until
they have children. Agents should not manually create one folder per Short.
Use `project.new --name="Short" --parentProjectId=<source-id>` for agent-created
projects and `--originKind=recipe` for a recipe with a known source.

- `pandastudio folder.list --json`: active-workspace folders, counts and activity.
- `pandastudio folder.create --name="Campaign" --json`: create a flat folder.
- `pandastudio folder.rename --id=<folder-id> --name="Launch"`: rename it and mirror the name into its projects.
- `pandastudio folder.contents --id=<folder-id> --json`: list its projects.
- `pandastudio folder.delete --id=<folder-id> --deleteProjects=false`: keep projects and move them to top level.
- `pandastudio folder.delete --id=<folder-id> --deleteProjects=true`: delete the folder and project files using project.delete. Media and exports are kept.
- `pandastudio project.set-folder --id=<project-id> --folderId=<folder-id>`: move a project. `--folder="Name"` creates a missing named folder; `--folderId=null` clears it.
- `pandastudio project.list --folderId=<folder-id> --json` or `--topLevel=true`: filter projects. Rows include folderId, folderName and parentProjectId (`--full=true` adds origin). 50 per page: `--offset=<nextOffset>` for more, `--query=<name>` to find one.

`project.new`, `project.duplicate` and `project.fork-from-shot` accept an optional
`--folderId` destination. Folders are workspace-scoped and have no nesting.
Migration changes only metadata, never file locations.

For a plain blend between shots, use `project.add-transition --id=<id>
--transitionId=cross-dissolve --atMs=<edited-cut-ms> --durationMs=1000
--sound=none`. Required: project id and cut time. Place repeated loop clips
next to one another and dissolve their junction. See reference/fx-transitions.md.

### Cutout camera

Cutout and Speaker remove/image automatically bake the whole source in the background, including on project open. `project.read` reports `clipStates[].matte.main/camera` (none / baking with percent / ready). Use `matte.status --id=PROJECT --clip=CLIP [--source=camera|main]` to inspect (it also reports `engine`: vision or rvm, and any `fallbackReason`), or `matte.bake --id=PROJECT --clip=CLIP [--engine=auto|vision|rvm] [--quality=accurate|balanced]` to trigger; await its jobId with `job.wait`, cancel with `job.cancel`. On macOS 12+ the default engine is Apple Vision accurate (about 1 s per video-second); elsewhere, or if Vision fails, RVM bakes at reduced resolution (about 1 to 1.5 s per video-second). Only pass `--engine`/`--quality` when the user asks: an explicit choice becomes that source's matte and rebakes if it differs (`--quality=balanced` is ~3x faster, softer edges). Completed prefixes are usable; uncovered frames keep the exact live-matte preparing behaviour. Completed bakes survive restart; interrupted bakes restart on demand. A very long source (roughly an hour or more of camera footage) can be too big for the 5 GB matte cache: the bake stops early with error code `MATTE_TOO_LONG` (job `errorDetails`, or `matte.status` `errorCode` and `error`) and is not retried automatically. Nothing is broken and there is nothing to fix: Speaker background and Cutout keep working, with the preview and the export matting each frame live (slower). Only `matte.export-cutout` and `project.add-3d-captions` need a prepared matte; tell the user they need a shorter recording for those.

### Person cutout for other tools

When the user wants the person on their own, outside PandaStudio (a transparent clip for Premiere / Final Cut / Resolve / After Effects / Keynote, an OBS or stream overlay, a thumbnail or Canva cutout): `matte.export-cutout --id=PROJECT [--clip=CLIP] [--format=webm|mov|png] [--startMs --endMs | --atMs] [--inverse] [--audio=false] [--outPath]`, then `job.wait`. Pick `mov` (ProRes 4444) for editing apps and Keynote, `webm` (VP9 alpha, the default) for OBS and the web, `png` (one frame at `atMs`) for thumbnails and design tools. The clip defaults to the camera clip; times are edited-timeline ms and cuts are skipped (speed changes play at 1x). `--inverse` also writes the background plate with the person removed. It bakes the matte first when needed. Give the user the job result's `outputPath` (and `backgroundPath`) and its `usedIn` note. Not for in-app looks: text behind the person, backdrop swap and blur stay `project.add-title-behind` / `project.add-background-effect`.

Use Cutout for a screen recording + camera when the presenter should stand over the screen without a camera box. `project.set-webcam-layout --preset=cutout` removes the camera background; use the same command with `--scale=1` (default height 55% of the frame) and `--cx=0.8 --cy=0.9` to resize and position the person, including partly below the bottom edge. Preview shows the raw camera with Preparing background progress until that source frame’s matte is ready.

Annotation restyling: `project.update-region --regionType=annotation --regionId=ann-1 --fontSize=48 --fontFamily=Poppins --textColor="#ff8800" --backgroundColor="#111111"`. Style fields also include color (alias textColor), fontWeight, fontStyle, textDecoration and textAlign. A `patch` object may supply flat fields or nested `style` / legacy `styles`; these merge into canonical `style`, preserving unspecified fields. Flat values win over `styles`, then `style`. Existing projects with legacy annotation `styles` heal on normalization (legacy values win).

Saved conversations: `agent.session-search --query="text"` searches Home and project history and returns each match's metadata (id, title, status, project); `agent.session-read --sessionId=<chat-or-backend-id>` reads messages and tool results, including interrupted calls. Reopen History in the app to continue; continuation requires an explicit user message.

### Checking audio before export

Use `pandastudio audio.preview-mix --id=$ID [--fromMs=0 --toMs=30000] --json`,
then `job.wait --id=<jobId>`. It renders the export mix (cleaned/trimmed/speed-adjusted
voice, podcast/overlay video audio, ducked music, region sounds/SFX and project loudness)
to a temporary `.m4a` in `temp/previews`. Default is the whole edited project; calls
longer than 10 minutes require a smaller range. `fromMs`/`toMs` are edited ms inside
0..`editedDurationMs` from `project.read` (`--toMs=<editedDurationMs>` is the whole edit;
ranges may start or end on cuts). The mix is exactly as long as the export, which ends on
its last whole video frame, so a `toMs` a few ms past that is cut to it and the result
carries `clampedToMs` + `rangeNote`. A range outside 0..editedDurationMs fails at once. The result includes `describe`,
500ms voice/music/SFX RMS, `audibleUnderVoice` flags, and `tracks[{id, kind, basis}]`:
which stem each audio overlay went to and why. The kind comes from how the track was
added, the same answer `project.edit-summary` (`audioTracks`) gives: its stored
`audioKind` (library music, sound cues, `project.add-audio --audioKind`), what a
generated file was made as (narration = voice, music / score = music, sound effect =
sfx), words on the track (voice), a voiceover / narration file name, the bundled music
library (music) or sound library (sfx). Only an upload with none of that falls back to
length (10 s or longer = music). Add an uploaded song with `--audioKind=music` (or fix a
track later with `project.update-region --regionType=audio-overlay` patch
`{"audioKind":"music"}`). Overlay video audio belongs to voice. Music is sensible at -6 to -30 dB relative to
speech; flags mark music above voice, music below -30 dB relative, and SFX masked by
more than 18 dB by speech or music at their strongest 20ms moment within each 500ms window. These are heuristics; inspect the numbers and
surface warnings. Final stem RMS estimates common normalization gain; raw levels
are also supplied. Stems never normalize independently.

Use `pandastudio audio.describe --path=/absolute/reference.mp3 --json` (audio or video),
or `audio.describe --id=$ID [--fromMs=... --toMs=...]`, then `job.wait`. Returns
integrated LUFS, true peak dBTP, LRA, decoded clipping count, short-term loudness
(one point/second, at most 600), silence spans (-50 dBFS for at least 300ms),
low-confidence speech/music windows, estimated BPM/beats, attacks and centroid.
Times in a description are relative to the analyzed file/excerpt; stem times are
edited project times. Analysis is capped at the first 10 minutes and reports truncation.
A video with no audio track (a motion-graphics render) returns `hasAudio:false`,
the whole length as one silence span and null loudness, not an error.
Short-term LUFS needs a 3s warm-up. Energy activity is not speech recognition, and
attacks can be words or percussion as well as SFX. Never identify a specific song,
whoosh or click from these numbers. Reference studies now include `audioDescription`
for each excerpt and its source `audioStartMs`; use that evidence without claiming
that the agent listened or recognized a sound. A project range renders only that
range (sources read from where it starts, trims and speed regions applied), so a few
minutes of a long edit cost those minutes; the job reports progress and `job.cancel`
stops it. The whole project is loudness-normalized exactly as the export does it; a
range is normalized on its own (`loudnessScope: "range"` + `loudnessNote`), since the
export's gain comes from the whole mix, so its level in the export can differ by the
gap between its loudness and the project's.

Audio FX racks, voiceover carve and mix groups (details and examples in
[Audio, colour and music](audio-color-music.md) "Voiceover carve,
FX racks and mix groups"):
- `project.set-audio-fx --trackId=<audio id>|main --fx='[...]'` replaces a
  track's ordered rack (highpass, lowpass, lowshelf, highshelf, peaking,
  compressor, deesser, reverb, gain); `[]` clears. `main` is one rack for the
  whole main voice. Export applies every effect. Preview: audio tracks hear
  EQ, gain and reverb as exported and the compressor approximately; the
  de-esser is export only; the main voice previews its gain only.
- `project.set-audio-carve --trackId=<music id> [--amount=0..1 --lowHz --highHz]`
  dips the music's speech band (default 1000-4000 Hz, up to 2 + 16 x amount
  dB) while the main voice or a voiceover speaks, so the music keeps its body
  instead of dropping as a whole. Pair it with a lighter duck (6-8 dB).
  Export accurate; the editor preview does not carve, so say so when you
  describe the result.
- `project.set-audio-buses --voice --music --sfx` (dB, -60..12) turns whole
  groups up or down, after each track's own level, ducking and FX.

Undo an agent run: every in-app agent turn that changed a project is
snapshotted. `agent.run-list --projectId=ID` lists them (runId, prompt,
undone); `agent.run-restore --projectId=ID --runId=RUN` restores the whole
project to before that run, or redoes it when it is undone. If anything was
edited after the run, it changes nothing and answers `confirmationRequired`
with `laterEdits` and a `revision`: tell the user what would be lost and only
after they agree call again with `--confirmRevision=REVISION`.

### Graphic element edits

`motion.edit-element --id --regionId --selector='#headline' --patch='{"text":"New title","x":20,"y":0,"rotation":5}'`
re-renders a placed graphic in place, preserving timing. It returns `jobId`;
wait and inspect a frame. Read the source and selector rules in
`reference/motion-templates.md`, section Direct element edits. A text-only edit
on a mapped template slot keeps the template; any other edit converts it to HTML.
