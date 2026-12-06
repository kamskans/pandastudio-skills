# Command reference

The canonical list lives at `pandastudio commands --json` (run it — the registry grows). This file is a snapshot for offline reading.

Every command takes args as `--key=value` flags. Object/array values must be JSON: `--slots='{"a":1}'`.

## Argument shape

Flags are **scalars** (`--name=value`) or **JSON** (`--slots='{"title":"x"}'`).
Anything starting with `{` or `[` is parsed as JSON; `true` / `false` / numbers
auto-coerce; strings stay strings. Unknown arguments are rejected with the
valid list (they used to be silently dropped). `patch: {...}` is accepted by
every update verb and flattened into top-level args.

**JSON without shell quoting (always works, and the only safe way on Windows):**
- `--keyframes=@keyframes.json` reads one argument's value from a file (JSON if
  it parses, otherwise the text). A literal leading `@` is written `@@`.
- `--args-file=args.json` (or `pandastudio <verb.noun> @args.json`) reads ALL
  arguments as one JSON object; `--args-stdin` reads it from stdin. Flags on
  the command line override the file.
- A list argument can be given one item per flag, no JSON at all:
  `--withMedia=C:\clips\a.mp4 --withMedia=C:\clips\b.mp4` sends
  `withMedia: ["C:\clips\a.mp4", "C:\clips\b.mp4"]` (each item is read like a
  single flag: numbers parse, `@file` reads). Any flag given twice becomes a
  list.
- Value types: every command coerces its arguments to the types it declares,
  nested lists and objects included, whatever the transport (CLI, MCP, HTTP):
  a number sent as text (`"1500"`) is the number, `"true"` / `"false"` a
  boolean, JSON text for a list or object the parsed value. Text that is not a
  number for a number is refused with the argument named (`details.code`
  `INVALID_ARGUMENT_TYPE`); `project.update-region` checks each patched field
  against its region type the same way (`INVALID_FIELD_TYPE`), so a value is
  never stored as the wrong type.
- `--dry-run` prints the exact `{command,args}` that would be sent, without
  calling the app: use it when an argument error looks wrong.
- `--json` returns the raw `{ ok, data, error, details }` envelope (use it
  whenever you parse or chain); `--no-launch` fails instead of auto-launching
  the app.

**Windows:** cmd.exe and Windows PowerShell 5.1 strip the double quotes inside
a JSON argument, so `--keyframes=[{"timeMs":0}]` arrives as `[{timeMs:0}]`. The
CLI detects that and stops with `looks like JSON that the shell changed`
(nothing is sent). Write the JSON to a file and pass `--key=@file.json` or
`--args-file=file.json`, or give a list one item per flag. A list of plain
paths that arrives as `[a,b]` (the quotes stripped, which the CLI can't always
tell apart from text) is refused by the app with `is not a valid JSON array`
and the same options (`details.code` `INVALID_ARRAY_ARGUMENT`). Inline only if
you must: cmd.exe
`"--keyframes=[{\"timeMs\":0}]"`, Windows PowerShell 5.1
`'--keyframes=[{\"timeMs\":0}]'`, PowerShell 7.3+ `'--keyframes=[{"timeMs":0}]'`.
`pandastudio --help-windows` prints this. The command on Windows is
`pandastudio.exe` (install paths with spaces work); `'C:\Users\…' is not
recognized` means an old `pandastudio.cmd`: update PandaStudio.

## Error model

Every response: `{ ok: boolean, data?, error?, details? }`. HTTP 4xx/5xx =
transport problem (CLI exits ≥ 1 to stderr). HTTP 200 + `ok: false` = handler
error (CLI exits 1 with `error: <msg>`). Useful codes: `license_required` /
`trial_expired` (show the license activation flow), `unknown command` (code
`unknown_command`; the message names close commands for a typo, or says the
app is older than this skill: then do it another way and tell the user an
update adds it; `skill.read` lists such commands in `notInThisApp`; run
`pandastudio commands` for the full list), `invalid or out-of-tree project path` (project
paths must live under the recordings dir), `UNKNOWN_ARGUMENT`,
`revision_conflict`, `confirmation_required` / `confirmation_declined` /
`confirmation_unavailable` / `confirmation_timeout` (destructive verbs). A
connection error auto-launches PandaStudio and waits up to 60 s; `invalid or
missing bearer token` means `~/.config/pandastudio/{token,port}` rotated
mid-flight: wait 2 s and retry once.

## system.*

| Command | Args | Purpose |
|---|---|---|
| `system.status` | — | App version + license block + `mediaEngine` (`ready`, `installing`, `lastError`, `fix`). Always run this first. |
| `system.install-media-engine` | — | Install / repair FFmpeg (~80 MB, verified by running it); joins an install in flight. Async `{ jobId }` → `job.wait` → `{ ready, version, path }`; already working → `{ ready: true }` at once. Run it on `mediaEngine.ready: false` or a `MEDIA_ENGINE_UNAVAILABLE` failure, then retry. |
| `system.list` | — | List every available `verb.noun` with summaries. Same as `pandastudio commands`. |
| `skill.read` | `section` (id or title words), `file` (`shorts`, `reference/shorts.md`, `SKILL.md`) | This skill, in pieces, for agents that can't install skills (MCP-only clients: `skill_read`). No args: version, opening, section outline with sizes, reference docs. Works without a license. |
| `system.ping` | — | `{ pong: true }`. Heartbeat. |
| `system.echo` | `payload` (any) | Echo for transport debugging. |
| `system.get-projects-location` | — | `{ location, isDefault, defaultLocation, provider, account, placement {kind, suggested}, library {others, aloneForMs}, projectsHere, cloudFolders (each with account + accounts), roots, copyImportedMedia, elsewhere, machine }`. placement.kind other-computers / this-computer-only = wrong folder: offer `suggested`. |
| `system.set-projects-location` | `provider?` (icloud\|dropbox\|googledrive\|onedrive), `account?` (with provider: which signed-in account), `folder?` (abs), `reset?`, `move?` | Where new projects are created. Returns the info + `move: { projects, bytes }`; with `move=true` also `jobId` of the move. |
| `system.move-projects-to-location` | `paths?`, `dryRun?` | Async job: copy each project + media into the location, verify, re-save (same id), Trash originals. Skips projects open on another computer. |
| `system.set-copy-imported-media` | `mode` (req: auto\|always\|never) | Copy media imported from elsewhere into the project folder (auto = only in synced cloud folders). |

## project.*

Project files are JSON on disk in the project library: the Projects location (Settings; maybe a synced iCloud Drive / Dropbox / Google Drive folder), the recordings folder, and earlier locations. New projects each have their own folder (`<Name>/<Name>.pandastudio` + `media/`) and store media relative to it. Paths outside the library are rejected. Most commands accept either `--id=<uuid>` (preferred — stable across renames and moves) or `--path=...`.

### Lookup + lifecycle

| Command | Args | Purpose |
|---|---|---|
| `project.list` | `allWorkspaces` (bool, default false), `sortBy` (modifiedAt\|createdAt\|name), `order`, `limit`, `query` | Projects in the active workspace (or all, with `allWorkspaces=true`), newest-first: `{ id, revision, path, name, clipCount, modifiedAt, createdAt, sizeBytes, workspaceId }`. Top-level response also returns `currentWorkspaceId`. |
| `project.locate` | `id` (req) | Look up a project's owning workspace WITHOUT reading the body. Returns `{ id, filePath, workspaceId, workspaceName, isInActiveWorkspace }`. Pre-flight check before any edit/export/publish on a bare project id — prevents publishing to the wrong client's YouTube channel. See projects-and-transcription.md "When given a project id with no other context". |
| `project.read` | `id` \| `path`, `only?` (part names), `includeTranscript?` | Full JSON. **Pass back `project.revision` as `expectedRevision` on save.** `only` (1.325.0+) returns just `{ path, revision, parts }`: editor keys (`motionElements`, `motionRegions`, `trimRegions`, `mediaOverlayRegions`, `captionRegions`, `zoomRegions`, `clipTransformRegions`, ...) or `audioOverlays` (no transcripts), `captionSettings`, `stylePack`. |
| `project.show` | `id` \| `path` (or no args) | Resolve to path + summary. With no args, returns recordingsDir + userDataDir. |
| `project.edit-summary` | `id` \| `path` (or the open project) | What the edit contains now: `{ name, aspectRatio, editedDurationMs, sourceDurationMs, removedMs, cuts, speedChanges, captions {on, template, hiddenSpans}, zooms, motionElements, graphics, transitions, brollBeats, mediaOverlays, annotations, spotlights, fx, layouts, audio {narration, music, soundEffects}, audioTracks[{id, kind: voice\|music\|sfx, basis}], mutedSpans, voiceEnhancedClips, loudnessNormalizedClips, highlights[] }`. Use it to report a pass; it keeps no history, so removedMs = source minus edited length. sourceDurationMs counts each recording once (split halves share it) and cuts are stretches no clip plays, so splits change neither. A loudness-only pass (audio.normalize) is loudnessNormalizedClips, never Enhance voice. Audio tracks are counted by the same kind the export mix and `audio.preview-mix` route them by (narration = voice tracks). |
| `project.edit-tips` | `id` \| `path` (or the open project) | Quick health check (no AI): `{ tips: [{ id, kind: slow-start\|dead-air\|clicks-without-zoom\|fillers\|duplicate-takes\|long-static, severity, message, params, ranges: [{ startMs, endMs, sourceStartMs?, sourceEndMs?, wordIds? }], fix: { action, calls: [{ verb, args }] }, dismissed? }], dismissedKinds, editedDurationMs, notes }`. The same tips the editor points out while the user edits. Run `fix.calls` with the project id to fix one (duplicate-takes: keep the LAST take). `dismissed` = the user turned that kind off for this project. App 2.1.94+. |
| `project.media-status` | `id` \| `path` (or the open project), `download` (bool, default true) | `{ total, ok, missing: [{path,name,size,fp}], inCloud: [...], syncing: [...], provider, downloadRequested }`. inCloud = synced but not downloaded (iCloud / Google Drive / Dropbox / OneDrive placeholders, macOS + Windows; a download is requested). syncing = still being delivered (wait; don't relink). |
| `project.relink` | `id` \| `path`, `folders?` (abs paths searched first), `mapping?` ([{from,to}]), `dryRun?` | Find missing media by name, size and content fingerprint (project folder, library, recent folders, other media folders, ~/Movies, ~/Desktop, ~/Downloads, ~/Documents, ~/Pictures, ~/Music) and relink every reference in one locked write. `{ matches: [{from,to,confidence}], notFound, ambiguous, relinked, stillMissing, applied }`. |
| `project.sync-status` | `id` \| `path` (or the open project) | `{ folder, location, provider, syncAppRunning, syncAppWarning, lastWrittenBy {machineName, at, thisMachine}, openElsewhere: [{machineName, heartbeatAt, ageMs, fresh}], keepDownloaded, conflicts: [{filePath, fileName, style, machineName, savedAt}], thisMachine }`. |
| `project.download-cloud-files` | `id` \| `path` (or the open project), `wait?` (bool), `timeoutMinutes?` (default 360) | Ask the provider to download every cloud-only media file. `wait=true` is a job (`job.wait`) that returns once all have arrived: `{ requested, complete, timedOut, status }`. Use before export / package. (2.1.93+) |
| `project.keep-downloaded` | `id` \| `path` (or the open project), `on` (bool, required) | Keep the project's media downloaded on this computer, or let the cloud take it back. Windows pins it with the provider; macOS re-downloads while PandaStudio runs. `{ keepDownloaded, provider, pinnedWithProvider, inCloud, syncing }`. (2.1.93+) |
| `project.resolve-conflict` | `id` \| `path`, `copy` (abs path, required), `keep` (`this` \| `other` \| `both`, required) | Settle a sync-service conflict copy: keep this one, use the copy's content under the project's id, or keep both (the copy becomes "<name> (<computer>)"). The version not kept goes to Earlier versions + Trash. `{ kept, projectFile, copy, newProject?, remaining }`. Ask the user first. (2.1.93+) |
| `project.package` | `id` \| `path`, `destination?` (.zip path or parent folder; default ~/Desktop), `format?` (zip\|folder) | Async job → `{ path, files, bytes, missing }`: the project plus every media file it uses, references relative to the package. |
| `project.import-package` | `source` (req, .zip or folder) | Async job → `{ projectFile, projectId, name, files, newId, missing }`. Lands as a new folder in the Projects location; a taken id gets a new one. |
| `project.create-sample` | `fresh?` (bool) | `{ projectId, path, name, created }`: the sample project (a short, already edited talking-head video). The one in the library, or a new one from the copy bundled with the app; `fresh=true` always makes a new one. A normal project: `project.open` it, edit or delete it. 2.1.53+. |
| `project.current` | — | The project open in the editor (`{id,path,name,revision,clipCount}` or `null`) and the editor's LIVE playhead read at call time: `playhead { ms, timeBase: "edited", durationMs, inCut, playing }` (`null` + `playheadNote` when the editor can't answer). Use `playhead.ms` as `atMs` for "here" / "at the playhead". |
| `project.new` | `name` (req), `withMedia` (array of paths or `{path, sourceStartMs, sourceEndMs}` items, or a comma-list of paths), `speakers` (2-4 audio files, host first), `autoSync`, `parentProjectId` | Create v3 project; if `withMedia` set, FFmpeg-probes each video and adds it as a clip (a ranged item plays only that part of its file: excerpts / previews). Returns `editedDurationMs` and `warnings` (same footage repeated on several clips, longer than the parent). Audio files make an audio-only project (podcast episode); `speakers` makes one multi-speaker audio clip synced by audio. |
| `project.save` | `id` \| `path`, `project` (req), `expectedRevision` (optional) | Overwrite. Returns `{ ok:false, details:{ code:"revision_conflict" } }` if expectedRevision is stale. |
| `project.delete` | `id` \| `path` | Permanent delete (no trash). |
| `project.open` | `id` \| `path` (optional) | Open the editor on this project. An editor already showing another project switches to it in place (saving that project's pending edits first; the agent chat stays). Returns `mode`: `refreshed` (was already open), `switched`, `created` (new window) or `recreated` (the editor didn't answer and was reopened). |

### Edit primitives (no schema knowledge required)

All accept `id` or `path`, plus optional `expectedRevision` for conflict-safe writes. Returns the updated `project` (with bumped `revision`).

| Command | Args | Purpose |
|---|---|---|
| `project.add-clip` | `media` (path), `atIndex` (optional, 0 = prepend), `sourceStartMs` / `sourceEndMs` (optional in / out point, ms in the file's own time) | Insert a video clip (or, in an audio-only project, an audio file) on the main track, whole or only the given range. Probes duration. Default: append at end. Later clips' trims/regions/anchors move with them. Mid-recording insert: `split-clip` first, then `atIndex=<rightClipIndex>`. |
| `project.set-clip-range` | `clipId`, `sourceStartMs` and / or `sourceEndMs` (clip's own source ms) | Set a clip's in / out point (like dragging its edges): head + tail cut, old edge cuts replaced, inner cuts kept. Turns a full-length clip into an excerpt. |
| `project.remove-clip` | `clipId` | Drop a clip by id. |
| `project.replace-clip-media` | `clipId`, `media` | Swap a clip's image or video in place (same id, place, settings); narration and everything around it stays. Use it to change a scene, not remove + add. |
| `project.batch` | `commands` (array of `{command, args}`), `stopOnError` | Run up to 200 project/transcript/caption/timeline/audio commands on one project in one call; per-step `createdIds`/`removedIds`. Not atomic. |
| `project.set-clip-webcam` | `clipId` \| `clipIndex`, `webcam` (path, `''` removes), `audio` (auto\|camera\|keep) | Attach, replace or remove a clip's camera video (makes it a Screen + camera clip that follows the project camera layout). For camera footage made elsewhere, e.g. a Seedance AI presenter. The camera layer plays muted; `audio=auto` muxes the camera's sound into a copy of a silent main video (then re-transcribe). Warns when lengths differ. Not for podcast clips. |
| `project.move-clip` | `clipId`, `toIndex` | Reorder a clip on the main track. Every region moves with the clip it sits on (a trim spanning two clips is cut at the boundary, each piece follows its clip), so zooms/trims/etc. stay attached to the same content. Never drops a region. |
| `project.timeline-summary` | `id` \| `path` (or the open project), `fromMs`/`toMs` (EDITED window) | The edit's layout in edited ms as tuples with a `legend`: `cuts` `[atMs, removedMs, sourceMs]` (+ `cutCount`, `removedMs`), `clips` `[clipId, startMs, endMs]`, `layouts` `[regionId, startMs, endMs, preset, participants?]`, `overlays` `[regionId, startMs, endMs, kind, name]` (graphics, images, videos, motion elements, annotations), `zooms` `[regionId, startMs, endMs, depth]`, `audio` `[overlayId, startMs, endMs, voice\|music\|sfx, name]`. A few KB on a long podcast; use it instead of `project.read --only clipTransformRegions,trimRegions`. |
| `project.split-clip` | `clipId`, `atSourceMs` (clip's own source time; `timeline.edited-to-source` → `clipSourceMs`) | Split a clip in two without changing the output. Left keeps the id and ends at the split; right (`rightClipId`, `rightClipIndex`) covers the full media with a head trim over the left's part. Anchors/trims after the split move with the right half; transcript words divide at the split. The split snaps to the nearest pause in the audio that plays (within 300 ms, never across a cut), like a split in the editor, so it never lands inside a word; `result.split` = `{requestedMs, ms, movedMs, by}` (`silence` moved / `in-silence` / `no-silence` and `no-audio` kept exact). `--snapToAudio false` = exactly `atSourceMs`. |
| `project.add-motion-graphic` | `file` or `fromJob`, `durationMs`, `atMs` (optional, defaults to end-of-timeline), `muted` (default true), `volume` (0–1), `loop`, `blendMode` (default normal) | Drop an MP4/WebM (typically from `motion.generate`) as a media-overlay region; a `fromJob` render keeps its source so it stays editable. Animated GIF / WebP / APNG files are converted to a looping transparent WebM. An overlay VIDEO's own audio is muted by default; pass `muted=false` to hear it in preview and export. Timeline mute regions still silence it. `blendMode` composites it over the video (screen/add drop black, multiply drops white, overlay/softLight lay a texture in); see native-motion.md "Blend modes". |
| `project.set-overlay-chroma-key` | `regionId` (req), `color` (`auto` default \| `#RRGGBB`), `similarity`, `smoothness`, `spill` (0–1), `enabled` (false removes) | Green screen on an image/video overlay: removes a flat-colour backdrop. `auto` detects the colour from the frame edges. Check with `render-frame`. |
| `project.remove-overlay-background` | `regionId` (req; `overlayId` alias), `restore` (bool), `engine` (`auto` \| `vision` \| `birefnet`) | Cut the subject out of an IMAGE overlay on this computer (any background: people, products, pets, logos). Writes `<name>-cutout.png` next to the original, swaps the overlay's `src` at the same canvas size (position and size unchanged) and keeps `originalSrc`; `restore=true` puts the original back. Returns `{ src, originalSrc, cutoutPath, engine, warnings? }`. |
| `project.set-volume-keyframes` | `target` (`clip`\|`audio`\|`overlay`), `clipId`/`clipIndex` (clip) or `regionId` (audio / overlay; `overlayId` alias), `keyframes` (`[{timeMs, volume 0–2, easing?}]`, `[]` clears) | Replace a volume curve. Clip times are clip SOURCE ms; audio / overlay times are ms from the overlay start. |
| `project.add-volume-keyframe` | same target args, `timeMs`, `volume` (0–2), `easing` | Add or update one volume keyframe (same time merges). |
| `project.remove-volume-keyframe` | same target args, `timeMs` | Remove the volume keyframe at that time. |
| `project.set-audio-ducking` | `regionId` (audio overlay, or a media overlay with `target=overlay`; `overlayId` alias), `amountDb`, `attackMs`, `releaseMs`, `source` (`transcript`\|`energy`), `enabled`, `remove` | Lower music (or an overlay video's sound) under the voice automatically. |
| `project.set-audio-carve` | `trackId` (music overlay id), `enabled?`, `amount?` (0..1), `lowHz?`, `highHz?` (160..6000), `remove?`, `expectedRevision?` | Dip the bed's speech band while the voice plays (up to 2 + 16 x amount dB). Export accurate; preview does not carve. |
| `project.set-audio-fx` | `trackId` (overlay id or `main`) or `main=true`, `fx` (ordered array, [] clears), `expectedRevision?` | Replace a track's FX rack (EQ, compressor, de-esser, reverb, gain). |
| `project.set-audio-buses` | `voice?`, `music?`, `sfx?` (dB, -60..12), `reset?`, `expectedRevision?` | Mix group gains, preview and export. |
| `project.set-clip-chroma-key` | `clipId` (req), `target` (`screen` default \| `camera`), `color` (`auto` default \| `#RRGGBB`), `similarity`, `smoothness`, `spill` (0–1), `keepCard` (camera only), `enabled` (false removes) | Green screen on a main-track clip: the main video (wallpaper / background overlays show through) or its camera layer (the person stands on the screen; no card box unless `keepCard`). Keyed before the clip's grade. Check with `render-frame`. |
| `project.set-overlay-crop` | `regionId` (req), `x`, `y`, `width`, `height` (0–1 of the overlay SOURCE; omit or pass 0,0,1,1 to clear) | Crop an image/video/graphic overlay's source pixels: cut black bars off B-roll, take the centre of a wide clip for a vertical short. |
| `project.set-overlay-flip` | `regionId` (req), `horizontal`, `vertical` (booleans; omitted keeps the current value, both false removes the flip) | Mirror an image/video overlay (a person facing the wrong way, a mirrored selfie camera) or turn it 180 degrees. An existing crop (`set-overlay-crop`) mirrors with the flip, so the framing stays the same; crops set later are read in the flipped picture. Needs app 2.1.82. |
| `project.set-overlay-backdrop-blur` | `regionId` (req), `strength`, `tint` | Frosted-glass blur of whatever is under an overlay, shaped by the overlay's alpha (use a transparent overlay; opaque ones show nothing). |
| `project.set-region-sound` | `regionId` (req), `regionType` (req: `zoom` \| `motionGraphic` \| `fx`), `soundUrl` (req; `none` removes), `soundVolume` | Swap, add or mute the sound effect on a placed zoom, motion graphic or FX. |
| `project.set-graphic-sound` | `overlayId` (req: a motion graphic overlay id or a motion element id), `sound` (`bundled:sound/<id>`, a bare bundled id, a path, or `none`), `volume` (0-1), `beats` (bool) | The sound a graphic owns: plays when it appears, or with `beats=true` on each flowchart step / list item / comparison card / steps-element item; moves with the graphic. Fields left out stay. |
| `project.update-motion-graphic` | `overlayId` (req), `slots` (template), `background` (`solid`\|`transparent`\|`glass`), `html` (HTML graphics), `templateId` (switch to another template, e.g. a retired one's replacement; slots map across, the result lists `switched.carried`/`dropped`), `durationMs` (variable-length templates such as `text-behind`: the end follows), `still?` (the graphic is MEANT to hold still: skip the frozen-render check, kept for re-renders; never fake a drift) | **Async.** Re-render a placed generated graphic with edits, in place (timing, position, sound kept). Needs `generatedFrom` on the overlay. |
| `project.add-emoji` | `emoji` (req: 🔥, `1f525` or `fire`), `atMs`, `durationMs` (default 3000), `x`/`y` (center %, default 50), `size` (height %, default 25), `soundUrl` | **Async.** Place a looping Google Noto animated emoji overlay. Discover with `asset.list-emoji`. |
| `project.update-region` | `regionType`, `regionId`, then only the fields to change (flat args, or inside `patch`: same names either way) | Patch a placed region in place. Every type takes `startMs`/`endMs` (edited ms; trim and speed are source ms); a retimed region is re-anchored at its new place, so later cuts and editor reloads keep it there. Patchable by type: zoom: depth/focusX/focusY/followCursor/focusMode/scale/rampMs/easing/bezier/release/shake; trim: startMs/endMs/afterWordId/fromWordId/beforeWordId/throughWordId (source ms or word anchors snapped to the audio); speed: speed/rampIn/rampOut/preservePitch/freezeMs/holdMs/reverse/reverseAudio; annotation: text/content/textContent/x/y/width/height/fontSize/fontFamily/textColor/color/backgroundColor/fontWeight/fontStyle/textDecoration/textAlign/style/zIndex/callout; fx: opacity/blendMode/speed/zIndex; overlay: x/y/width/height/layer/opacity/blendMode/muted/volume/loop/motionBlur/zIndex; adjustment: blendMode/fadeIn/fadeOut; motion: motionBlur; clip-transform: preset/transitionMs/easing/bezier/cameraFit/backgroundColor/rect/framing/popOut/frame; background-effect: mode/strength/backgroundImage/backgroundFit/outline/outlineWidth/outlineColor/outlineShadow/matteContract/matteFeather/plateBlur; audio-overlay: sourceStartMs/volume/fadeIn/fadeOut/fadeInMs/fadeOutMs. Overlay `x`/`y`/`width`/`height` are percent of canvas; overlay `volume` is the overlay video's own audio (0–1), audio-overlay `volume` is 0–2; `fadeIn`/`fadeOut` are ms (0 or null removes; `fadeInMs`/`fadeOutMs` are aliases). `blendMode`: `normal` or null clears it. `zIndex` (overlay / annotation / fx): stack order, higher on top; overlays and annotations share one stack with front motion elements at group base + zIndex (B-roll 0, overlays 1000, annotations 2000, motion elements 3000). An annotation's `callout` (a shape name or callout object, as `project.add-annotation`) is validated, merged over the current one, and makes the annotation a callout. `startMs`/`endMs` inside `patch` mean exactly what the flat args mean (a trim's edges are snapped to the audio unless `snapToAudio` is false). Every patched value is stored as its field's type: numbers sent as text become numbers, a value that can't be the type is refused (`INVALID_FIELD_TYPE`). Keys the type doesn't have come back in `ignoredKeys`. |
| `project.duplicate-region` | `regionType` (zoom/speed/annotation/fx/overlay/clip-transform/background-effect/spotlight/motion/adjustment/motion-element/audio-overlay), `regionId`, `atMs?` | Copy a region with all its settings and a new id, right after the original or at `atMs` (EDITED ms; SOURCE ms for speed). Link groups copy as a new group. Zooms/speed shift to the next free gap (`shiftedMs`) or fail when none fits. |
| `project.center-camera-on-face` | `clipId?` (default: every clip with a camera), `stepMs?` (default 500), `clear?` | **Async.** Keep the presenter's face centred in the camera card: detects the face through the camera video and stores a smoothed face track that preview, render-frame and export follow. `clear=true` removes it. |
| `project.set-clip-color` | `clipId` (req), `target` (`screen` default \| `camera`), `preset` (`flat-footage` \| `none`), `brightness`, `contrast`, `saturation`, `warmth` (each −1..1, 0 = unchanged), `reset` | Color-correct a clip BEFORE any LUT look. `flat-footage` fixes flat, washed-out camera footage (log / flat picture profiles). Merges with the current correction; `reset=true` or `preset=none` clears. Same result in preview and export. |
| `project.set-camera-filter` | `clipId` (optional: omit = every clip with a person on camera), `look` (none \| natural \| warm \| cool \| vivid \| soft \| studio \| film \| bw), `intensity` (0..1, default 1), `smooth` (touch up 0..1), `reset`, `target` (auto default \| camera \| screen), `participant` (podcast: index, speaker id or label) | Camera filter on the person: a one-tap look plus touch up (edge-preserving skin smoothing). Auto finds the camera layer (camera of screen + camera, main video of camera footage, every podcast person); `participant` sets one podcast person. Runs after the grade. Merges with the current filter. Returns `{ changed: [{ clipId, layer?, participant?, filter }] }`. 2.1.67+. |
| `recording.set-camera-filter` / `recording.get-camera-filter` | `look`, `intensity`, `smooth`, `reset` | The recorder's camera filter, shown live in the camera preview; the recording's clip starts with it (files unfiltered). |
| `recording.browser-inspect` | `url` (req), `steps`, `width`, `height`, `scale` | Opens a page in the demo browser and lists its title, headings, buttons, links and fields (`sensitive: true` = password / code / card) plus a `screenshot` path; `steps` are played first to inspect a later screen. 2.1.78+. |
| `recording.browser-demo` | `url` (req), `steps` (req), `name`, `rehearse`, `createProject`, `fps`, `width`, `height`, `scale` | Records a product demo with nobody at the mouse: plays the steps in the offscreen demo browser, records 1920×1080 by default with cursor telemetry (auto-zoom + drawn cursor work), makes a project. ASYNC `{ jobId }`; the job returns `{ ok, steps, script: [{atMs, say}], screenPath, projectId, projectPath }`, or `ok: false` + `failedStep` (error, suggestions) + `failureScreenshot`. Refuses password / code / card fields. 2.1.78+. |
| `recording.browser-sign-in` | `url` (req), `wait` | Opens a window on the demo browser's session for the USER to sign in to their app (never type credentials yourself); the session is kept for later demos. 2.1.78+. |
| `recording.browser-sign-out` | — | Clears the demo browser's sign-ins and cookies. 2.1.78+. |
| `project.align-cursor` | `clipId` (default: the clip under the first pin), `points` (JSON `[{atMs\|sourceMs, x, y}]`, x,y 0-1 of the recorded frame), `add`, `reset`, `moveZooms` (default true), `dryRun` | Fix a recorded cursor track saved with the wrong mapping (cursor / auto-zooms off to one side or in a corner) without re-recording. 1 pin = offset, 2+ pins far apart = per-axis scale + offset (least squares). Stored on the clip with its pins (non-destructive), applied in preview, export, auto-zoom and every cursor reader; cursor-placed auto-zooms are re-pointed. Returns `{ cursorCorrection, fit, residual, zoomsMoved }`. |
| `project.add-title-behind` | `text` (req, 1–3 words), `atMs` (req), `style` (`3d`\|`bold`\|`serif`), `durationMs` (default 3000, 1500–8000), `accentColor` (default brand accent, else white), `position` (`auto`\|`top`\|`center`), `animation` (`in-out`\|`in`\|`none`), `behind` (default true), `anchorSourceMs` | **Async.** Text behind you in one call: renders the `text-behind` template at the project's aspect, finds the face over the span, sets the words at head height and places the overlay with `behindPerson` on. `job.wait` → `{ regionId, face, y, via, durationMs }`. No face fails unless `behind=false` (then in front, upper third). |
| `project.add-3d-captions` | `id` (req), `startMs` + `endMs` (req, edited ms, 5-20 s), `style` (`bold`\|`editorial`), `heroWords` (array), `accent` (hex), `grade` (default true), `hideCaptions` (default true), `force` | **Async.** 3D camera captions over a talking-head hook, rendered from the clip's footage, matte and transcript and placed as a full-frame overlay (link group `cam3d-N`, the caption hide over the range goes with it). `job.wait` → `{ overlayId, linkGroupId, outputPath, beats[{kind, startMs, endMs, restMs, text, hero, heroBehind, still}], qc, footage, warnings }`. Works on 16:9 and 9:16 projects (also 1:1, 4:5; 9:16 is built from the crop the Short shows, laid out inside the Shorts-safe area). Refuses other aspects, a moving camera and an extreme close-up (`force` overrides the footage checks). See 3d-captions.md. |
| `project.add-lower-third` | `name` (req), `title`, `atMs` (req), `templateId` (`lt-vox-marker` default \| `lt-glass-card` \| `lt-minimal-line` \| `lt-bold-bar` \| `lt-logo-name` \| `lt-duo`), `aspectRatio` (default: the project's), `slots` (exact slot values, e.g. `accentColor`; `logo` for lt-logo-name; `name2`/`title2` for lt-duo), `colors` (`{ primary?, accent?, ink?, background? }` hex: brand roles over the workspace brand kit), `brand` (default true; false = the template's own palette), `anchorSourceMs` | **Async.** Renders a nameplate template for the project's aspect, in the brand kit's colours (text on a plate flips to black / white when it would not read), and places it as a transparent overlay in one call. Returns `{ jobId }`; `job.wait` resolves once placed with `colors` (the colour slots used). A retired design still renders and returns `warnings` naming its replacement. |
| `project.add-transition` | `transitionId` (bundled) OR `file`, `atMs` (req, the cut time), `durationMs` (default: catalog; native 120-2000), `snapMs` (default 500), `sound` (default the catalog sound, `none` = silent), `soundVolume` | Place a transition centered on a cut (clip boundary or jump cut). Overlay kind draws a WebM over the cut; native kind (zoom-blur, whip-left/right/up, spin) moves the footage itself, captions and graphics stay put. Returns `regionId`, `kind`, `effect`, `centerMs`, `snappedToCut`. See fx-transitions.md. |
| `project.add-fx` | `fxId` (bundled) OR `src` (custom URL/path), `atMs`, `durationMs`, `speed` (0.25–4, default 1), `blendMode`, `opacity` | Drop an FX overlay. Bundled FX inherits blend mode + opacity from the manifest; `blendMode` / `opacity` override them. `speed` sets the loop playback rate. |
| `project.add-zoom` | `atMs`, `durationMs`, `depth` (1-6, default **2** = 1.5× soft modern), `focusX/Y` (0-1), `soundUrl` (default `bundled:sound/motion-swoosh-up`) | Highlight a UI moment with a zoom region. Ships with a default swoosh SFX; pass `soundUrl=none` to silence. Camera moves: `scale` (exact factor 1-5 overriding depth: 1.066 a gentle push on a face, 1.09 / 1.17 a full-height push-in, 1 = shake only), `rampMs` (zoom-in length, default 500; the zoom's duration = a continuous push-in), `easing` / `bezier` (the zoom-in curve), `release=cut` (hold to the end, never zoom back out: a push held until a cut), `shake` (`{amount px at 1080p, durationMs?, axis? x|y|both}`: a landing shake at the start). |
| `project.add-clip-transform-region` | `startMs`, `endMs`, `preset` (`custom` with `screenX`/`screenY`/`screenScale` and/or `webcamCx`/`webcamCy`/`webcamScale` moves the video or camera for just that window, any recording / `cam-bottom-half` / `cam-top-half` / `cam-right-portrait` / `cam-left-portrait` / `cam-bottom-right-quarter` / `cam-bottom-left-quarter` / 16:9 splits `cam-{left,right}-{50,55}` / 9:16 Shorts splits `cam-{top,bottom}-{50,55}` / podcast `podcast-solo` / `podcast-pair` / `podcast-grid` / `podcast-screen-share` / `podcast-three-column`), `participants` (podcast presets: JSON array of `host`/`guest`/`guest-2`/`guest-3`, one for solo, two for pair or three-column (left, right), a subset or all for grid, the people beside the share for screen-share), `transitionMs` (default 320, animates at region edges), `easing`, `cameraFit` (`layout-guest-full` on screen + camera: `fill` default, no card chrome \| `centered` over `backgroundColor`, default `#F4F0E8`), `backgroundColor` (also the centre panel of `podcast-three-column`; default the brand primary, else `#F4F0E8`) | Time-bounded layout transform. `cam-*` presets shrink the camera to make room for a motion graphic during an explainer beat: **camera-only / user-uploaded recordings only, never on screen recordings** (see video-authoring §5b). Podcast presets pick which participants are on screen for that window. `podcast-three-column` adds a solid centre panel between the two people and returns `centerPanel` (`x`, `y`, `width`, `height` fractions, `zone` for add-motion-element, `color`). See visual-edits.md. |
| `project.add-trim` | start: `afterWordId` (cut starts after this word, kept) \| `fromWordId` (cuts it too) \| `startMs` (SOURCE ms); end: `beforeWordId` (cut ends before this word, kept) \| `throughWordId` (cuts it too) \| `endMs` (SOURCE ms); `snapToAudio?` (default true) | Cut a section the exporter skips. Name edges by WORD when you can: no ms maths, no time-base mix-ups. Every edge snaps to the quietest point nearby without clipping a kept word (an edge inside a word keeps it past its middle, cuts it before); `edges` reports where each landed, `notes` say when an edge cut a word. For an EDITED-time range use `project.close-gap`. Check with `project.review-moment` before telling the user it is fixed. |
| `project.apply-edit-plan` | `plan` (JSON array string), `expectedRevision?` | BATCH: apply many timeline ops in ONE call, atomically (all-or-nothing). Ops: `add-trim (startMs/endMs SOURCE ms, or afterWordId/fromWordId + beforeWordId/throughWordId, snapped like project.add-trim)`, `add-zoom`, `add-speed`. ALWAYS prefer this over sequential add-* calls when executing a beat map. |
| `project.review-moment` | `atMs` (EDITED ms) \| `wordId`, `spanMs?` (each side, default 1500, max 5000), `frames?` (default 12, max 24), `listen?` (default true) | **Async.** LOOK AND LISTEN to a moment as the viewer gets it: a contact sheet of the frames, the EXPORTED mix of that stretch transcribed and compared with what the edit should play (the clips' words AND narration / voiceover track words, minus what the mix silences: a muted clip, a mute region, a track at volume 0; `extra` = leftover of a cut word or line, `missing[]` = a word not heard, with `cause`: `cut` (a cut or clip change is next to it: probably clipped), `track` (an audio track's word: check its level, ducking, mute regions) or `not-heard` (no edit near it: most likely a mis-hearing, check by ear before changing anything)), `recognition { heardWords, expectedWords, reliable }` (`reliable: false` = the recogniser heard nothing or almost nothing of a span that should be speech: a recognition failure, not a cut problem, so `extra` / `missing` are left empty; listen with `audio.preview-mix` / `audio.audition`), `listenNote` when the audio could not be checked (the frames and edits still come back), `cuts[{atMs, kind: cut\|clip, lands: quiet\|speech, levels: {before, after, quietBelow}}]` (levels, 1.325.0+: the main track's loudest level 0-1 in the 150 ms each side, and the quiet line; no need to measure a cut with ffmpeg) judged on the clips' own sound alone (narration or music playing across a join is not clipped by it, so a join of image clips under narration lands in quiet), `wordId` may be a narration word, nearby `edits`, `stutters`, and a plain `verdict[]`. Run it after every cut / pause / insert fix BEFORE saying a spot is fixed, and when the user names a moment ("at 16 seconds"). |
| `project.screen-text` | `atMs` (EDITED ms) + `spanMs?` (default 1500) \| `fromMs` + `toMs` (EDITED ms) \| `query` alone (whole edit); `query?`, `clipId?`, `limit?` (default 40, max 200) | **Async when frames aren't read yet** (`{ jobId }`, then `job.wait`; cached moments answer at once). Read-only, open project by default. The on-screen text of a screen recording with exact positions (on-device OCR: Apple Vision / Windows OCR, read before every click, every 2 s and at `atMs`, cached per recording) plus the recorded clicks. `items[{text, line?, score?, rect, paddedRect, center, annotationBox?, atMs, firstSeenMs, lastSeenMs, sourceRect}]`: `rect` / `paddedRect` / `center` in VIDEO space (crop applied) = `project.add-spotlight` x / y / width / height and `project.add-zoom` focusX / focusY; `annotationBox` = canvas % for `project.add-annotation` at `atMs` (zoom included). `clicks[{atMs, sourceMs, clipId, point, annotationPoint?, sourcePoint, nearestText?}]`. Use these numbers for boxes, blurs, spotlights and zooms on named on-screen things; never guess positions. |
| `project.render-sheet` | `fromMs?`, `toMs?`, `count?` (default 12, max 24; the minimum with scene sampling), `sampling?` (`scenes` default \| `even`), `cols?` (default 4), `outPath?` | ONE call → tiled contact-sheet PNG of verified preview frames across a range (row-major; cell k = `frames[k]`). THE pacing/motion verification tool — replaces N render-frame calls. Frames follow the picture: the range is split into shots at clip boundaries, cut joins and scene changes inside the sources (a window switch in a screen capture, a slide change) and every shot gets a frame, more than `count` (up to 24) when there are more shots; `changes[{atMs, kind}]` lists them. `unsampledChanges` (over 24 shots) = changes with no frame: sheet the stretch after each before calling the range checked. `sceneScanWarning` = a source's scan didn't finish. A sheet darker than its own frames is not returned: `sheetPath` null with `sheetWarning`, read `frames[]` one by one. |
| `project.add-speed` | `startMs`, `endMs` (source ms), `speed` (0.25 to 100, 0.01 steps), `rampIn?` / `rampOut?` (`{durationMs (source ms), speed? (default 1), easing?}`), `preservePitch?` (default true) | Speed up or slow down a span; with ramps it EASES into and out of the speed. 8 to 100 timelapses installs/renders/loading. Regions faster than 4 play silent in preview and export. Returns `regionId`. |
| `project.add-reverse` | `startMs`+`endMs` (source) or `atMs`+`durationMs` (edited), `speed?` (default 1), `audio?` (`mute` default \| `reverse`) | Play the span backwards in the same output time (constant speed; no ramps / freeze / overlap). Returns `regionId`, `startMs`, `endMs` (a speed region with `reverse: true`). |
| `project.add-freeze-frame` | `atMs` (edited) or `sourceMs`, `holdMs` (100..60000 output ms) | Hold one frame, then continue. Adds holdMs to the video. Returns `regionId` (a speed region with `freezeMs`). |
| `project.add-speed-ramp` | `startMs`, `endMs` (source ms), `fromSpeed`, `toSpeed`, `easing?`, `preservePitch?` | Eased A to B speed ramp over the span. Returns `regionId`. |
| `project.add-motion` | `target?` (`screen`\|`camera`\|`webcam`\|`frame`), `atMs`, `durationMs?`, `keyframes` (array) or `preset` (`push-in`\|`pull-out`\|`slide-in-left/right/up/down`\|`fade-in`\|`fade-out`\|`spin-in`\|`pop-in`\|`shake`), `anchorSourceMs?` | Keyframe-animate the MAIN video (x/y fraction of canvas, scale, rotation deg, opacity 0-1, easing). Returns `regionId`. See reference/native-motion.md. |
| `project.convert-to-keyframes` | `regionId` (a zoom) or `startMs` + `endMs` | Bake zooms (incl. cursor-follow) and camera tracks over the span into one editable camera track. Returns `regionId`, `keyframes`, `removedZoomIds`. |
| `project.set-overlay-mask` | `regionId` (the overlay; `overlayId` alias), `source` (`shape`\|`person`\|`layer`\|`none`) or `behindPerson`, shape: `shape` `x` `y` `width` `height` `roundness`; layer: `matteOverlayId` `mode`; `invert` `feather` `expand` `keyframes` | Mask an overlay; behindPerson puts it behind the presenter. |
| `project.track-focus-face` | `regionId`, `stepMs?`, `padding?`, `smoothing?` | Focus region follows a face (writes keyframes). |
| `project.track-region` | `regionId`, `atMs?` (frame the box marks, default the region start), `stepMs?` (default 66) | Track this area: the focus region follows the content in its box, both ways from `atMs`; stops (and holds) where the track is lost. Returns `keyframes`, `samples`, `lostForwardAtMs`, `lostBackwardAtMs`. |
| `project.set-keyframes` | `target` (`main`\|`overlay`\|`annotation`\|`adjustment`), `regionId`, `keyframes` (array; `[]` clears an overlay, annotation or adjustment layer) | Replace a motion region's, overlay's, annotation's or adjustment layer's keyframe track. Only for motion `set-animation` can't express; entrances and exits are `project.set-animation` / `--enter` `--exit`. |
| `project.add-keyframe` | `target`, `regionId`, `timeMs`, any of `x`/`y`/`scale`/`rotation`/`opacity` (motion) or effect values `lookIntensity`/`amount`/`blur`/`saturation`/... (adjustment), `easing`/`bezier` | Add one keyframe (same `timeMs` merges). Returns `keyframeId`. |
| `project.remove-keyframe` | `target`, `regionId`, `keyframeId` | Remove one keyframe. |
| `project.add-adjustment` | `atMs`, `durationMs` (both default to the clip with `clipId`), any of `exposure` `contrast` `saturation` `temperature` `tint` (-1..1), `blur` (0..60 px@1080p), `vignette` `grain` `glow` `smooth` `sharpen` `posterize` `glitch` `lightRays` `shake` (0..1), `chromaticAberration` (0..20 px@1080p), `raysOrigin` ({x, y} layer fractions), `look` (LUT id) + `lookIntensity`, `correction` / `correctionPreset=flat`, `clipId` + `layer` (`screen`\|`camera`), `keyframes`, `fadeInMs?`, `fadeOutMs?`, `blendMode?` | Adjustment layer: effect stack over everything beneath it (not captions), or over one clip's screen / camera layer. Returns `regionId`. |
| `project.update-adjustment` | `regionId`, any effect (0 / null removes), `look` (null removes), `lookIntensity`, `correction`, `clipId` (null = whole frame), `layer`, `keyframes` (`[]` clears), `fadeInMs`, `fadeOutMs`, `blendMode` (null / normal clears) | Edit an adjustment layer. |
| `project.add-annotation` | `startMs`, `endMs`, `type` (text/figure/callout), `text`, `callout` (type callout: a shape name or object, see native-motion.md "Animated callouts"), `x/y/width/height` (%; x/y = the box's TOP-LEFT corner, not its centre: centre a box of width w with x = 50 - w/2, keep x + width ≤ 100; omit x and y to centre it), `anchor` (`top-left` default \| `center`: x/y give the box centre), `enter`/`exit`. Returns the resolved top-left `position`, `size`, and `warnings` when the box runs past a frame edge | Drop a text, figure or animated callout annotation on canvas (always in front of the presenter; behind-the-person titles are motion graphics). |
| `project.set-behaviors` | `regionType` (`annotation`\|`overlay`\|`motion`), `regionId`, `loop?` (`repeat`\|`pingpong`\|`none`), `wiggle?` ({amount 0..1, speed 0.1..12, properties, seed} or null) | Loop a layer's keyframes and / or wiggle it. Returns `behaviors`. |
| `project.pin-to-motion` | `regionType` (`annotation`\|`overlay`), `regionId`, `atMs?`, `target?` ({x, y, width, height} frame %), `followScale?`, `stepMs?`, `clear?` | Follow motion: pin the layer to what moves under its target in the video; placed live every frame, so later zooms and layout changes keep it on target. Slow. Returns `trackKeyframes`, `lostForwardAtMs`, `lostBackwardAtMs`. |
| `project.update-spotlight` | `regionId` (req), then only what changes: `startMs`, `endMs`, `kind` (spotlight\|blur), `x`/`y`/`width`/`height`, `shape` (rectangle\|ellipse), `style` (gaussian blur\|pixelate), `blurAmount`, `pixelSize`, `maskOpacity`, `roundness`, `feathering` | Edit a focus region placed with `project.add-spotlight`. |
| `project.remove-spotlight` | `regionId` (req) | Remove a spotlight/blur region (ids under `editor.spotlightRegions[]`). |
| `project.add-sound-cues` | `cues` (req, array ≤500 of `{ sound (req: bundled id / bundled:sound/<id> / absolute path), atMs (req, edited ms; startMs accepted), volume (0-2), durationMs (cut shorter, auto fade-out), sourceStartMs, fadeInMs, fadeOutMs, anchorSourceMs }`), `group` (cue-set name), `volume` (default for cues without one, 0.8) | Place many SFX in ONE write (one revision, one undo step). Each cue is an audio overlay (same lane as `project.add-audio`) playing the whole sound unless `durationMs` cuts it. With `group`, the call replaces that group's previous cues (`cues=[]` clears it), so re-run it after retiming. Returns `{ overlayIds, count, cues: [{ overlayId, sound, startMs, endMs }], replaced?, warnings? }`; warnings flag cues past the timeline end and one sound repeated 4+ times in a row. Unknown ids fail with suggestions. |
| `project.set-aspect-ratio` | `ratio` (16:9/9:16/1:1/4:3/4:5/16:10/10:16/native) | Switch project aspect ratio. `native` = the first clip's own shape: use it for sources that are no standard ratio (4096x2160 cinema 4K, 21:9) so they fill the frame with no bars; a `high` (source resolution) export then keeps the exact source size. |
| `project.set-vertical-screen-layout` | `fill` (`follow` default \| `fit`), `corner` (`top-left` \| `top-right` \| `bottom-left` \| `bottom-right`) | Vertical layout for SCREEN RECORDINGS: screen fills the frame panning with the mouse (`follow`) or shows whole over a blur (`fit`); camera as a corner square. Set 9:16 first. Returns `{ followed, centered, skipped }`. |
| `project.set-wallpaper` | `wallpaper`, or `source` (`desktop`\|`edges`) | Set project background wallpaper id, colour, gradient or 'none'. `source=desktop` = a kept still of the user's desktop wallpaper; `source=edges` = Match video edges (gradient from the video's border colours, value `video-edges`). `mesh:<id>` (aurora\|sunset\|ocean\|candy\|forest\|midnight\|peach\|graphite) = animated mesh gradient; `motion` 0-2 = drift speed (0 still). |
| `project.set-cover-art` | `image` (path or `none`) | Audio-only project cover art: shown on the audio canvas, embedded in MP3 / M4A exports. |
| `project.set-episode-info` | `show`, `title`, `episode` | Audio-only project: canvas titles and the exported audio tags (empty string clears). |
| `project.set-audio-stage` | `style` (`waveform`\|`cover`), `accent`, `showTitle`, `showSpeaker` | Audio-only project canvas look. |
| `project.set-style` | `padding/shadowIntensity` (0-100, the slider percentage; 0-1 also accepted)`/borderRadius/motionBlurAmount/showBlur`, `cursorScale`, `cursorStyle` (classic\|modern\|bold\|soft), main-video frame `shape` (rounded\|circle) / `borderWidth` (0-40) / `borderColor` / `resetFrame` | Bulk-set cinematic style preset fields + the main-video frame (border ring, circle). Camera-only videos get their border here. Also the screen's device frame `deviceFrame` (browser\|window\|laptop\|phone\|tablet\|none) / `deviceFrameTheme` (light\|dark) / `deviceFrameUrl`, and 3D `tilt` (flat\|left\|right\|above) / `tiltFollowCursor` / `tiltClickBounce` / `tiltStrength` (0-100); screen recordings and images only. |

## asset.*

Bundled sound effects + FX overlays that ship inside the app installer.

| Command | Args | Purpose |
|---|---|---|
| `asset.list-emoji` | `query` (optional) | Animated emoji available to `project.add-emoji` (char, Noto code, name, keywords). |
| `asset.list-sound-patterns` | `query` (optional) | Bundled motion recipes with sounds, quiet default gain and timing guidance. Shared by all users. |
| `asset.plan-sound-pattern` | `pattern`, `atMs`, `endMs`, `eventOffsetsMs` (array of actual offsets from atMs), `sounds` (optional array), `volume` (optional) | Read-only plan returns `{pattern,cues,guidance}`. Apply cues with `project.add-sound-cues` and a unique group per animation. Tails stop at next event or settle. |
| `asset.list-sounds` | `category` (ui \| notification \| motion \| digital \| impact \| typing \| outcome \| ambience; comma-separate several), `tag` (all must match, e.g. `click,soft`), `mood`, `group` (variant group), `query`, `summary` (bool) | Bundled sounds (~190): `{ sounds: [{ id, name, category, file, absolutePath, tags, mood, durationMs, variantGroup, legacy? }], count, total, categories }`. `summary=true` returns only the categories with counts and variant groups. Filter rather than listing all 190. |
| `asset.list-fx` | — | Every FX overlay: `{ id, title, blendMode, defaultOpacity, durationSeconds, defaultSoundId, absolutePath }`. |
| `asset.list-transitions` | — | Every bundled transition: `{ id, title, kind, effect?, category, durationSeconds, defaultSoundId, file, absolutePath }`. kind `overlay` = a WebM over the cut; `native` = an effect on the footage (its absolutePath is only the gallery demo). Use the id with `project.add-transition`. |
| `asset.resolve` | `id` (string, required) | Resolve a bundled-asset id to its on-disk path. Returns `{ kind: "sound" \| "fx", path }`. |

## motion.*

Motion-graphic templates (title cards, lower thirds, end screens, etc.) with optional style packs.

| Command | Args | Purpose |
|---|---|---|
| `motion.list` | `family`, `tags`, `query`, `aspect`, `includeRetired`, `includeBlocks` (all optional) | Returns `{ templates, families, registryBlocks }`. `templates`: live slot-parameterized templates `{ id, name, family, tags, slots, defaults, variables, aspectRatios, durationMs, fileUrl }` (`variables` = the typed model: `{ id, type, label, default, min, max, step, maxLength, options }`, type one of text / multiline / number / color / image / font / boolean / enum / list), filtered by family / tags / aspect and ranked by `query`; retired ones only with `includeRetired` (they carry `retired` + `replacement`). `families`: `[{ family, label, count }]` (render with `motion.generate`). `registryBlocks`: standalone Hyperframes blocks `{ name, kind, title, tags, durationMs, dimensions, htmlPath, variables }` (render the `htmlPath` with `motion.render-html`; no slots). |
| `motion.themes` | — | Every style pack: `{ id, name, swatch, colors }`. |
| `motion.generate` | `templateId` (string, required), `slots` (object), `variables` (object, typed values validated against `templates[].variables`; override slots), `preset` (saved preset name for this template), `aspectRatio` (`16:9` \| `9:16` \| `1:1`), `outputName` (string), `still?` (the graphic is MEANT to hold still: skip the frozen-render check, kept for re-renders; never fake a drift) | **Async.** Returns `{ jobId, outputPath }`. Poll `job.get` or block on `job.wait`. |
| `motion.variables` | `source` (req: an overlay's `generatedFrom`) | Typed variables of a placed graphic `{ schema, values, templateKey }`, for templates and for HTML that declares HyperFrames `data-composition-variables`. |
| `motion.list-presets` | `source` or `templateId` (optional filter) | Saved variable presets of the active workspace `{ presets: [{ name, templateKey, values }] }`. |
| `motion.save-preset` | `source` (req), `name` (req), `variables` (req) | Save a named variable set for the same template in this workspace; same name replaces. Images are embedded. |
| `motion.delete-preset` | `name` (req) + `source`, `templateId` or `templateKey` | Delete a saved preset. |
| `motion.render-film` | `frames` (req: `[{id, html|htmlPath, durationMs, transitionIn?}]`), `aspectRatio` or `width`+`height`, `groundColor`, `assets` (paths referenced by file name), `frameRate`, `outputName` | **Async.** Render a graphics-led film from per-beat frame compositions with between-frame transitions (`crossfade`, `blur-crossfade`, `push-slide DIR`, `zoom-through`, `squeeze`, `chromatic-wipe DIR`, `whip-pan DIR`, `iris`, `cut`; optional `0.4s`). Transitions extend the outgoing frame, so frame starts never move. Each frame renders as it does alone in `motion.screenshot`: its ids, CSS, scripts and local `.js`/`.css` files are scoped to it, so frames may reuse ids and share one script file. Up to 180s. Result `{ outputPath, durationMs, frames[{id, startMs, durationMs}], transitions[], warnings[] }`. See reference/launch-video.md. |
| `motion.render-scene` | `scene` (object) or `scenePath`, `outputName`, `audioPath`, `audioVolume`, `transparent`, `frameRate` | **Async.** Render a 3D scene (three.js world from JSON: set pieces, popping sets, screens with the user's screenshots and cursor/text/box/highlight/tick overlays, camera shots, headlines, end card). Images are copied to a content store so the graphic re-renders later. Result `{ jobId, outputPath, scenePath }`; job result as `motion.render-html`. Invalid scenes fail with `details.errors` listing every problem. See reference/scene3d.md. |
| `motion.place-scene` | `scene` or `scenePath`, `overlayId` (update in place), `mode` (`draft` default \| `final`), `atMs`, `layer`, `transparent`, `outputName`, `expectedRevision`; or `overlayId` + `mode` alone (switch, no render) | Put a 3D scene on the timeline as a LIVE graphic with no render: the editor draws it live in Draft with the other layers; export renders it in its mode (Final over 2 min needs `export.start --confirmFinalScenes`). Result `{ overlayId, scenePath, mode, live, posterPath, durationMs, pathTraced }`. The default for path-traced scenes. See reference/scene3d.md "Draft first". |
| `motion.render-scene-graphic` | `overlayId` (or editor `source`), `mode`, `estimate`, `confirm`, `farm`, `frameRate`, `expectedRevision` | Render a placed scene graphic in its mode and swap the video in place. `estimate: true` first (minutes on this computer); local Final over 2 min needs `confirm: true`; `farm` returns a quote unless confirmed with the user's yes to its price. **Async** once rendering: `{ jobId }`; `job.wait` resolves after the swap. |
| `motion.scene-stills` | `scene` or `scenePath`, `times` (seconds, up to 12) | **Async.** PNG frames of a scene plus a contact sheet: `{ sheetPath, frames[{ t, path, previewPath }], warnings }`. |
| `motion.scene-kit` | `starter?` | Kinds with params, materials, patterns, screen kinds, overlay types, fields, units and starter scenes (`popup-book-promo`, `device-hero`; `starter=` returns one in full). |
| `motion.catalog` | `query`, `kind` (`component`\|`block`), `tag`, `limit` | Search the ~390-item HyperFrames catalog (camera moves, transitions, kinetic type, stats, device mockups, logo stings, CTAs). Returns `{ total, items[{name, title, description, tags, variables}] }`. |
| `motion.catalog-item` | `name` (req) | One item: `variables` (raw HyperFrames declarations) and `typedVariables` (the shared typed model), `htmlPath` (the recipe), `demoPath` (a working mount), `mount` snippet. Mount in any composition with `data-composition-src="catalog:<name>"`; renders stage it offline and hold it for the mount's `data-duration`. |
| `motion.craft` | `id`, `kind` (`guide`\|`blueprint`\|`rule`\|`preset`) | Launch-film craft docs. No id lists topics; with id returns the doc (`story-design`, `visual-design`, `motion-language`, `cut-catalog`, `blueprints`, `rules`, `transitions`, `design-presets`, any blueprint, rule or preset). Ids tolerate case, spaces and `.md`; an unknown id fails with `details.didYouMean` and every valid id in `details.ids`. Not the custom motion-graphic HTML contract: that is SKILL.md "Custom motion graphics" (`skill.read --section="custom motion graphics"`) and `reference/custom-html.md`. |
| `motion.render-html` | `html` OR `htmlPath` (one required), `aspectRatio` (`16:9`/`9:16`/`1:1`) or explicit `width`+`height`, `durationMs` (optional: the root `data-duration` sets the length and wins, a mismatch warns; default 2500 only when the HTML declares none; max 600000 = 10 min), `frameRate` (default 30), `outputName`, `still?` (the graphic is MEANT to hold still: skip the frozen-render check, kept for re-renders; never fake a drift) | **Async.** Render arbitrary HTML/CSS/JS to MP4 — for custom scenes, and for rendering a `registryBlocks` block by its `htmlPath` (from `motion.list`). Returns `{ jobId, outputPath }`. |

Theme application: pull `motion.themes`, find the theme the user wants, merge `theme.colors` into `slots` before sending. The backend doesn't know about themes — they're a pre-render layer.

## media.*

Project-agnostic media generation. `media.generate-image` runs GPT Image 2.6 on the user's image connector for B-roll, concept stills, reference frames and stickers.

| Command | Args | Purpose |
|---|---|---|
| `media.generate-image` | `prompt` (required), `aspectRatio` (`1:1` \| `3:2` (default) \| `2:3` \| `4:3` \| `3:4` \| `16:9` \| `9:16`), `quality` (`low` \| `medium` (default) \| `high`), `referenceImagePath` (path/URL, optional), `transparent` (bool: trimmed PNG sticker with the background removed), `provider` (`auto` (default) \| `replicate` \| `higgsfield`), `outputName` (slug, optional) | Generate one image on the user's OWN image connector: `auto` = GPT Image 2.6 on Replicate when connected, else on Higgsfield (Flare for new images, Sunburst when a reference image is passed); billed to their credits there, and each call is a paid generation (never repeat one). Returns `{ imagePath, prompt, aspectRatio, provider, model, generationId, predictionId, transparent, transparency?, warnings? }` (`transparency`: `native` \| `keyed` \| `none`). No image connector → fails with `details.code: "NO_IMAGE_CONNECTOR"`: ask the user for their own images (or use images in the project folder) instead. A named provider that isn't connected → `PROVIDER_NOT_CONNECTED`; the connector's service refused its sign-in (HTTP 401, e.g. a stale Replicate API token) → `CONNECTOR_NEEDS_RECONNECT` (`details.needsReconnect: true`; nothing ran or was charged): relay the message, the user presses Reconnect in Settings → Connectors, and it is never swapped for the other connector; a service refusal → `GENERATION_FAILED` (not retried). B-roll: `media.generate-image` → `media.image-to-video` (Ken Burns) or a `motion.render-html` wrap. Use `16:9` / `9:16` for full-frame stills. |
| `project.inspect-footage` | `id`/`path`, `clipId` (optional) | Import checks per clip: `flat` (log / washed-out: suggests `project.set-clip-color --preset=flat-footage`), `backdrop` green\|blue\|none (suggests `project.set-clip-chroma-key`), `rotation` (vertical camera clips, shown upright), plus contrast / blackLevel / saturation and `suggestions:[{why, verb, args}]`. |
| `project.speech-map` | `id`/`path`, `minGapMs` (2500), `everyMs` (5000), `words` (bool) | The words the speaker stresses, from the audio (any language): `{ durationMs, moments:[{ atMs, text, phrase, strength 1-3, emphasis, reasons, suggest }] }`. Cues for zooms, keyword graphics and hits. Needs a transcript. [speech-timing.md](speech-timing.md) |
| `project.style-edit` | `id`/`path`, `style` (bold-short \| editorial-long \| clean-tutorial), `format` (short \| long; default from the aspect), `applyFixes`, `backdrop` (background behind a keyed-out speaker), `texts` ({ wordId: "English keyword" }), `endCard` ([line1, line2]), `accent` / `highlight` (colours; default the brand kit), `zooms` (true), `score` (true), `mood`, `dryRun`, `expectedRevision` | One call: inspect-footage (+ fixes), speech-map, native motion elements + silent zooms on the stressed moments in a house style, compose-soundtrack. Re-runs replace only what it placed. `dryRun` returns the plan. [motion-elements.md](motion-elements.md) |
| `project.add-motion-element` | `id`/`path`, `type` (keyword \| chip \| stamp \| count \| steps \| slam \| behind \| lowerThird \| highlight \| endCard \| progress \| iconPop \| cardStack \| chapter \| … all types in motion-elements.md), `content`, `atMs` \| `wordId`, `offsetMs?`, `durationMs?` \| `endWordId?`, `cueWordIds?` (steps, cardStack, the data types), `style?` ({family, accent, highlight, text, surface (the plate / pill / band colour), font, size, outline}), `zone?` (auto \| top \| upper \| center \| lower \| bottom \| {x,y,w?}), `layer?` (front \| behind), `sound?` (auto \| none \| pop \| whoosh \| hit \| tick \| bell), `zIndex?`, `anchor?` (auto \| free), `expectedRevision?` | Native motion element drawn by the engine (preview = export). Returns `elementId`, `element`. [motion-elements.md](motion-elements.md) |
| `project.add-motion-elements` | `id`/`path`, `elements` ([{…add-motion-element fields}], max 200), `expectedRevision?` | Batch add, one revision, all or nothing (`element <i>: <reason>`). Returns `elementIds`. |
| `project.update-motion-element` | `id`/`path`, `elementId`, any add-motion-element field | Patch: style merges (null field = default), zone/layer/sound/zIndex null = default, atMs/wordId re-anchor keeping the length. Clears the style-edit origin. |
| `project.remove-motion-element` | `id`/`path`, `elementId`, `expectedRevision?` | Remove one (also `project.remove-region --regionType=motion-element`). |
| `project.list-motion-elements` | `id`/`path`, `type?`, `catalog?` | Placed elements with one-line summaries; `catalog` adds every type's content shape and defaults. |
| `project.keystrokes` | `id`/`path` | The keystroke overlay: `settings` { enabled, look, position, size, importedClipIds }, keystroke `elements` [{ id, startMs, endMs, keys, hidden, clipId, strokes }], `recorded` [{ clipId, keyPresses, imported }]. 2.1.94+ |
| `project.set-keystrokes` | `id`/`path`, `enabled?`, `look?` (dark \| light \| glass \| accent), `position?` (bottom \| top \| bottom-left \| bottom-right \| top-left \| top-right), `size?` (s \| m \| l), `hide?` / `show?` / `remove?` (ids or "all"), `resetElementStyles?`, `import?`, `force?`, `clipIds?`, `expectedRevision?` | Settings for every keystroke element plus per-element hide / show / remove; `import` turns recorded keys into elements (`force` re-imports). 2.1.94+ |
| `project.compose-soundtrack` | `id`/`path`, `style` (talking-head \| short \| promo \| calm), `mood` (minor \| major), `bpm`, `sfx`, `useSpeech`, `cues` ([{atMs,strength,label}]), `musicVolume`, `takeOverSounds`, `dryRun`, `seed` | Score this edit from its own timeline (zooms, graphics, pops, cuts, speech, stressed words), render the music locally and place it under the voice with ducking; its sound effects are library sounds placed as cues (group `score-sfx`, sparse under a voice; `useSpeech` hits on bare spoken words default to promo only); clears zoom/overlay/graphic sounds; replaces the previous score and its cues. Call last; re-run after changing graphics (`project.read` composedScore.stale). `dryRun` returns the score and `sfxCues`. |
| `media.compose-soundtrack` | `score` (object) or `scorePath` (JSON file), `name` (optional) | Compose + render an original soundtrack (music, beats, SFX) from a score on the edit's own timeline: `cues`, `events` on cues, beat `sections` (chords, drums, bass, arp, melody, `downbeat`; same-bpm sections share one grid), `accents` (stab, hit, chime, rise, change, stop: the music answering a moment, in key), `master`. Synthesized locally (no key), deterministic, ~1 s per 15 s. Returns `{ audioPath, scorePath, durationMs, lufs, truePeakDb, events, cues, grid: { moments [{ name, at, offMs, beatAt, onBeat }], onBeat, total, suggestion }, warnings }`; place with `project.add-audio`. Full format: [soundtrack.md](soundtrack.md). |
| `media.beat-grid` | `duration`, `bpm?`, `downbeat?`, `cues?` ({ name: seconds }) | The beat grid to time a film on BEFORE scoring it: beats and bar lines for a tempo, each cue's nearest beat and miss, or (cues, no bpm) the tempos that put the most cues on a beat. Returns `{ bpm, beat, bar, downbeat, bars, beats, cues [{ name, at, beatAt, bar, beatInBar, offMs }], tempos [{ bpm, onBeat, total, meanOffMs }] }`. Instant, writes nothing. |
| `media.generate-sound-effect` | `prompt` (required), `durationMs` (optional), `provider` (`auto` (default) \| `elevenlabs` \| `replicate`), `loop` (ElevenLabs only), `promptInfluence` (0-1, ElevenLabs only), `seed` (Replicate only) | Generate one sound effect (key press, typing burst, click, whoosh, riser, impact, UI pop, ambience). Returns `{ audioPath, durationMs, provider, model }`. `auto` uses ElevenLabs Sound Effects when ElevenLabs is connected, otherwise Stable Audio 2.5 via Replicate. Short effects are generated longer, then leading silence is removed and the clip is cut to `durationMs`. Place with `project.add-audio` at the frame of the action. Check `asset.list-sounds` first. |
| `voice.list` | none | The user's own voices (Your voice: cloned and spoken on this computer, free, offline, 44 languages): `{ voices:[{id,name,createdAt,sampleDurationMs,source?,languageSamples:[{language,sampleDurationMs}]}], engine:{available,modelDownloaded,downloadBytes}, languages:[{code,name,weak?}] }` (`weak`: often unclear, offer a cloud voice). Speak one with `media.generate-narration --model=zonos3-local --voice=<id or name> [--language]`. 2.1.65+. |
| `voice.record` | `name` (optional, prefilled); `voice` + `language` to record a sample in that language for an existing voice (2.1.67+) | Opens PandaStudio's Your voice recorder for the user in the window they're using (Home or a project; no project needed), Record tab. They record (at least 8 s, about 20 s is best, up to 60 s), name it and tick consent there; the app makes the voice. ASYNC `{ jobId }` → `job.wait` gives `{ made:true, voice:{id,name,sampleDurationMs} }` or `{ made:false, reason:"closed"\|"replaced"\|"window-closed"\|"cancelled" }`. In-app chat: end the turn after calling it; the outcome arrives as the user's next message. 2.1.66+. |
| `voice.add-language` | `voice`, `language`, `sample` (required), `sampleStartMs`, `sampleDurationMs` | ASYNC `{ jobId }` → `job.wait` gives `{ voice }` with `languageSamples`. A sample of the SAME person speaking another language: voiceovers in that language then use it and sound most like them. Gated by a consent card. Replaces an earlier sample in that language. 2.1.67+. |
| `voice.remove-language` | `voice`, `language` | Removes that language's sample; it uses the first sample again. 2.1.67+. |
| `voice.create` | `name`, `sample` (required, absolute audio/video path), `sampleStartMs`, `sampleDurationMs` (8000-60000, default 20000) | ASYNC `{ jobId }` → `job.wait` gives `{ voice }`. Clones the voice from a stretch where ONLY that person speaks; the first voice downloads the ~1.2 GB model once (job progress). Gated: the user confirms on a card that it is their voice or they have the speaker's permission. |
| `voice.rename` | `voice` (id or name), `name` | Rename a voice. |
| `voice.delete` | `voice` (id or name) | Delete a voice and its recording (asks the user). Voiceovers already made with it stay. |
| `voice.download-model` | none | ASYNC: download the ~1.2 GB Your voice model ahead of first use. |
| `media.regenerate-narration` | `id`, `regionId` (the narration's audio overlay), optional `text`, `model`, `voice`, `style`, `language`, `speed`, `accent` (zonos3-local, Indian languages: native|own), `pronunciations` | Regenerate a narration in place from its stored source (`audioOverlays[].generatedFrom`, recorded by `media.generate-narration` + `project.add-audio` and the editor's AI voiceover) with only the given changes; keeps id / start / volume / mix, length = new audio, re-times its transcript words from the new script (`transcribeJobId`) unless it opted out. No stored source → pass `text`. Every generated or regenerated take (any engine) is levelled to -16 LUFS speech loudness, so lines voiced one at a time match; the result's `loudness` reports it. |
| `project.add-narrated-scenes` | `id`/`path`, `scenes` (req: `[{ say, prompt } \| { say, image }]`, one per picture, max 150), `style` (the one look added to every prompt), `styleReference` (absolute path, or `first`: ONLY for one character in every picture; copies its people into all, ~4x slower), `aspectRatio` (`16:9` \| `9:16` \| `1:1` \| `4:5`, set on an empty project), `imageQuality` (`low` \| `medium` (default) \| `high`), `provider` (`auto` \| `replicate` \| `higgsfield`), `audioPath` (the user's own recording of exactly these lines), `model` / `voice` / `language` / `voiceStyle` / `speed` / `pronunciations` (as `media.generate-narration`), `zoomAmount` (default 0.12), `expectedRevision` | A narrated picture video (faceless story mode) in ONE call: voices the whole script as one take, generates the pictures 4 at a time meanwhile (paid, the user's image connector), times the script against the take and places it all in one write: full-frame image clips with slow moves changing on each line's first word, appended in order, plus the narration as the voice track with its words in the transcript. Fails before spending anything on bad scenes, a missing picture file or no image connector (`NO_IMAGE_CONNECTOR`). ASYNC: returns `{ jobId }`; `job.wait` gives `{ scenes: [{ index, say, startMs, endMs, clipId, imagePath, borrowedPicture? }], overlayId, startMs, endMs, durationMs, narration, pictures: { generated, own, failed: [{ scene, error }], provider, model }, timingsMs, warnings? }`. A picture that failed twice borrows its neighbour's (swap later with `project.replace-clip-media`). Then `style.plan` with faceless-long (story mode). |
| `project.add-voiceover` | `id`/`path`, `audioPath` (req: absolute path to the user's OWN recording, audio or a video of them speaking), `startMs` (default 0), `volume` (default 1), `minBeatMs` (default 2500), `maxBeatMs` (default 12000), `frameRate` (default 30), `expectedRevision` | The user's own voice as the narration of a narration-driven video (whiteboard, faceless): adds the whole file as the voice track, transcribes it (the user's engine) and splits it into scene beats. Use INSTEAD of a script + `media.generate-narration` when the user gives their recording. ASYNC: returns `{ jobId, overlayId, durationMs }`; `job.wait` gives `{ overlayId, durationMs, wordCount, text, beats: [{ index, text, startMs, endMs, durationMs, frames, speechStartMs, speechEndMs, wordCount }] }` (edited ms; scene windows gapless on the frameRate grid: render / place each scene with `durationMs` at that frame rate and they never drift). Fails when the file has no speech. Never cut or re-voice the take: scenes follow it. |
| `transcript.narration-beats` | `id`/`path`, `overlayId` (default: the longest voice track), `minBeatMs`, `maxBeatMs`, `frameRate` | Beats of a narration already on the timeline (own voiceover, transcribed voiceover or generated narration): words split at sentence ends and pauses into scene-sized beats `{ index, text, startMs, endMs, speechStartMs, speechEndMs, wordCount }`. Errors (`no_words`) until the track has words. |
| `media.regenerate-music` | `id`, `regionId` (the music track's audio overlay), optional `prompt`, `negativePrompt`, `seed` / `newSeed` | Regenerate a generated music track in place with Lyria from its stored source (`audioOverlays[].generatedFrom`, from `media.generate-music` + `project.add-audio` or the editor's Generate music panel) with only the given changes; keeps id / start / level / fades / ducking; a looping bed keeps its window, otherwise length = new audio. A track made with MusicGen (removed: non-commercial licence) regenerates with Lyria and keeps its window by looping. MusicGen arguments (`model=musicgen`, `reference`, `continuation`, `durationSec`) return `MUSICGEN_REMOVED`. One write. PAID Replicate run. |
| `media.regenerate-image` | `id`, `regionId` (the picture's overlay), optional `prompt`, `aspectRatio`, `quality` | Regenerate a generated picture on the timeline (a B-roll beat's image) in place from its stored prompt (`mediaOverlayRegions[].generatedImage`, recorded when a `media.generate-image` file is placed with `project.add-broll`); keeps timing, push, transitions, shutter and link group. Paid generation: only when the user asks. No stored prompt → pass `prompt`. |
| `media.import` | `url` (required, https), `name` (optional) | Download a video, image or audio file from a link into PandaStudio's storage. Returns `{ path, kind, bytes }`. Use for anything a generation service returns as a URL (Higgsfield outputs expire after about a week), then place it with `project.add-clip` / `project.add-motion-graphic` / `project.add-audio`. Refuses non-https and private-network links; 2 GB max. |
| `media.remove-background` | `path` (req, absolute image), `trim` (bool, default true), `outPath` (absolute `.png`), `engine` (`auto` \| `vision` \| `birefnet`) | Remove a still image's background on this computer, no service or key. `auto` = Apple Vision subject lift for photos on macOS 14+ (~0.2-2 s), BiRefNet for logos / text graphics / flat artwork and on Windows / older macOS (downloads once, ~115 MB; ~5-15 s on CPU, faster on a Windows GPU). Writes `<name>-cutout.png` next to the original (never overwrites; `-cutout-2`... if taken). `trim=true` crops the transparent margin (sticker); `false` keeps the canvas size. Returns `{ path, width, height, engine, engineReason, trimmed, ms, warnings? }`; relay warnings (no clear subject). If a logo's lettering is missing, rerun with `engine=birefnet`. |
| `media.download-url` | `url` (required, http/https page link), `format` (`video` (default) \| `audio`), `maxHeight` (default 1080), `startMs` / `endMs` (source ms; download only that part), `maxMinutes` (length cap, default 120, max 600), `name`, `addToProject` (project id or path), `as` (`clip` (default) \| `overlay` \| `audio`), `atMs` (overlay / audio start, edited time) | Download a video or its audio from YouTube, Vimeo, archive.org and the other sites yt-dlp supports. ASYNC: returns `{ jobId }`; `job.wait` gives `{ path, kind, title, durationMs, sourceUrl, uploader, bytes, imported? }`. Saved under the recordings folder (`downloads/`). Only for content the user owns or has rights to use; ask when unsure. Errors carry a code: `unsupported_site`, `private`, `age_restricted`, `sign_in_required`, `geo_blocked`, `unavailable`, `live`, `playlist`, `too_long`, `too_large`, `network`, `disk_full`. The yt-dlp engine downloads (checksum-verified) on first use and keeps itself current. |
| `connector.list` | `state` (optional) | Every MCP connector for this workspace and whether it is connected. Read-only; only the user can connect one. |
| `connector.tools` | `connector`, `tool`, `search`, `sizes` (all optional) | Browse a connected service's tools: one line per tool, or one tool's full input schema (`tool`). `sizes` reports schema cost in tokens. |
| `connector.call` | `connector`, `tool` (required), `args`, `timeoutMs`, `async` | Run one tool on a connected service. Returns `data`/`text`/`structured`, `links` (media.import them) and `files` (inline images/audio saved to disk). `async` returns a jobId for job.wait. |

## vfx.* (VFX that follow a person: reference/vfx.md, 2.1.94+)

| Command | Args | What it does |
|---|---|---|
| `vfx.list` | none | The effect library: description, where it is drawn (behind / front / both), default body anchor; the anchors. |
| `vfx.track-people` | `clipId`, `force` | ASYNC. Track the people in video clips (cached per file). Result per clip: `people [{ person, firstMs, lastMs, coverage }]` (source ms). |
| `vfx.add` | `effect` (required), `atMs` \| `wordId`, `durationMs`, `color`, `color2`, `intensity`, `size`, `amount`, `text`, `subtitle`, `layer`, `follow`, `point`, `person`, `anchor`, `scaleWithDistance`, `smoothing`, `tilt`, `look` | ASYNC. Add a vfx effect that follows a person. Result `{ elementId, element, follow: { person, anchor, offset, samples }, revision }`. Errors carry `no_people`, `person_not_seen`, `person_not_found`, `no_video`. |
| `vfx.follow` | `layerId` (required), `layerType` (`element` \| `annotation` \| `overlay`), `atMs`, `point`, `person`, `anchor`, `centre`, `scaleWithDistance`, `smoothing`, `tilt`, `look` | ASYNC. Make any layer follow a person, or re-bake a following one (keeps its person and anchor). |
| `vfx.set-follow` | `layerId` (required), `layerType`, `untilMs` (number \| null), `scaleWithDistance`, `tilt`, `offset` | Change how it follows without tracking again: Stop following from `untilMs`, size, head tilt, offset in body heights. |
| `vfx.unfollow` | `layerId` (required), `layerType` | Detach the layer from the person. |
| `vfx.lock-camera` | `clipId`, `person`, `point`, `atMs`, `mode` (`steady` \| `locked`), `strength` (0..1), `zoom` (1..3), `off` | ASYNC. Keep a person in frame: the clip's framing follows their body (a reframe track; replaces auto-reframe). `off` removes it. |
| `vfx.set-look` | `layerId` (required), `layerType`, `matchColour`, `motionBlur` (`auto` \| `off` \| 1..360), `grain` (0..1), `look` (null clears) | Blend a layer into the shot. |

## sketch.* (2D cartoon sketches: reference/sketches.md)

| Command | Args | What it does |
|---|---|---|
| `sketch.starters` | `copy` (ids or `["all"]`), `picture` (bool, default true) | The twelve ready characters with their voices, and a PNG line-up; `copy` puts them in this workspace's cast. |
| `sketch.character` | `id` (required), `fields` (object), `from` (starter id), `replace`, `remove`, `sheet` | Create or change a character (fields merge; null removes; `voice` = `kokoro:<id>` \| `yourvoice:<id>` \| `elevenlabs:<id>` \| `none`) and draw its sheet PNG. Returns `{ character, created, sheet }`. |
| `sketch.list` | `cast` (bool) | The cast, saved sketches with renders, the voices a character can take; `cast: true` draws everyone side by side. |
| `sketch.options` | `kind` (required: hair \| face \| props \| rooms \| reactions \| gestures \| expressions \| poses \| moments), `id` | Pictures (hair/face/props/rooms) or names and catalogues of every choice. |
| `sketch.script` | `sketch` (object) or `name`, `save` | The sketch as a readable script with its estimated length; every problem listed with the allowed values. |
| `sketch.render` | `sketch` or `name`, `draft`, `captions` (bar \| box \| outline \| pop \| auto \| off), `into` (project \| none), `projectId`, `atMs`, `projectName` | ASYNC `{ jobId }`. Speaks every line (Kokoro by default), lip-syncs, renders 1920x1080 24 fps, mixes sounds. Result: `videoPath`, `contactSheet`, `subtitles`, `planPath`, `durationMs`, `voice`, `lipSync`, `listen`, `warnings`, and `projectId` / `clipId` / `transcript` (a new project, or a clip in `projectId`, with the spoken words as its transcript). |
| `sketch.say` | `character`, `text` (required), `face`, `pose`, `frame`, `set`, `voice`, `draft`, `captions`, `into`, `projectId`, `atMs` | ASYNC: one character saying one line; files only unless `into`/`projectId`. |

## export.*

The export library (MyExports view). Read + patch only — there's no `export.start` yet; new exports require the editor.

| Command | Args | Purpose |
|---|---|---|
| `export.list` | `limit?` `offset?` | Export entries newest-first, 50 per page (`total`, `hasMore`). No transcript; use `export.get` for it. |
| `export.get` | `id` (string, required) | Single entry by id. |
| `export.update` | `id` (string, required), `patch` (object, required) | Patch entry fields (e.g. `generatedTitle`, `generatedDescription`). |
| `export.delete` | `id` (string, required) | Delete the library row (does NOT delete the underlying MP4 on disk). |
| `export.publish-social` | `id` (required), `channelIds` and/or `networks`, `caption`, `captions` ({channelId: text}), `settings` ({channelId: {...}}), `when` (now \| schedule), `scheduledAt` | Publish an export to the active workspace's connected social accounts (Instagram, TikTok, Facebook, LinkedIn, X). Returns `{ jobId }`; `job.wait` → `{ postId, state, channels[{ platform, name, status, permalink, error }], summary }`. Public and irreversible; runs without a confirmation card (2.1.58+), so call it when the user asked to publish. |
| `export.publish-instagram` | `id` (required), `caption` | Same as `export.publish-social --networks=instagram`. Returns `{ jobId }`; `job.wait` → `{ postId, state, permalink, channels, summary }`. |

## social.*

Instagram, TikTok, Facebook, LinkedIn and X through PandaQueue. Every verb acts on the ACTIVE workspace's own accounts (an isolated tenant per workspace). Requires an activated license.

| Command | Args | Purpose |
|---|---|---|
| `social.channels` | — | `{ channels[{ id, platform, network, name, username, status, limits, settings }], networks[{ id, label, connected }] }`. |
| `social.connect` | `network` (required: instagram \| tiktok \| facebook \| linkedin \| x) | Opens the network's sign-in in the browser; returns `{ sessionId }` at once. Poll `social.connect-status`. |
| `social.connect-status` | `sessionId` (required) | `{ state: pending \| connected \| failed, error, channels }`. |
| `social.set-x-premium` | `channelId` (required), `premium` (boolean, required) | Mark an X account as X Premium (posts up to 25,000 chars) or standard (280). Only when the user says it has Premium. Returns the updated channel. |
| `social.disconnect` | `channelId` (required) | Disconnect one account (the user confirms in PandaStudio). Published posts stay up. |
| `social.post-status` | `postId` (required), `exportId` | `{ state, channels[{ platform, name, status, permalink, error }], summary }`; updates the export's record when `exportId` is given. |

## instagram.* (older aliases of social.*)

| Command | Args | Purpose |
|---|---|---|
| `instagram.connect` | — | Same as `social.connect --network=instagram`; returns `{ connectionId }`. Poll `instagram.status`. |
| `instagram.status` | `connectionId` (optional) | `{ status, active, error }`: active once an Instagram account is connected in the active workspace. |
| `instagram.account` | — | `{ account: { ig_user_id, username, name, publishable } \| null }` (the first Instagram account; `social.channels` lists all). |
| `instagram.disconnect` | — | Disconnect every Instagram account in the active workspace (the user confirms). |

## transcript.* (v1.9.1)

The editorial primitive that makes PandaStudio PandaStudio. Every operation that "deletes words" actually adds trim regions the export pipeline skips.

| Command | Args | Purpose |
|---|---|---|
| `transcript.transcribe` | `id` \| `path`, `clipId`, `overlayIds` (audio tracks, any kind), `force`, `language`, `provider`, `engine` (`auto`\|`parakeet`\|`whisper`), `dryRun` (optional) | **Async.** Transcribes the main clips AND the voice tracks without words (default); a track it can't tell from music is listed in `skippedOverlays` (name it in `overlayIds`); result `transcribedOverlays` / `overlayFailures`. Transcribe with per-run language/provider/engine overrides or workspace preferences. Local: auto/english = Parakeet, any other named language = Whisper locked to it. Cloud requires an explicit language. Surface result `warnings` (local fallback; a transcript whose words can't cover the audio's sound; a re-run that heard the same words as before: then use another engine, `engine: whisper` or a cloud provider, not the same retry). Returns `{ jobId, plan }` (plan: engine + reason, ranges, `totalAudioMs`); `dryRun` returns only the plan. The job result has `engine`, `engineReason`, `transcribedAudioMs`. Re-transcribing a clip keeps its word fixes (find-replace / insert-words / app edits): the job result reports `wordEditsReapplied`, `wordEditsDropped`, `droppedWordEdits[]`. |
| `transcript.import` | `id` \| `path`, `clipId` (optional with one clip), `file` \| `content`, `timeBase` (`source`\|`edited`, required), `format` (`auto`\|`srt`\|`vtt`\|`json`), `align` (`auto`\|`existing`\|`transcribe`\|`proportional`), `language`, `dryRun` | Replace a clip's transcript from an SRT / VTT / word-timed JSON file. Validates (errors list lines; nothing changes), maps edited time through cuts, aligns line-level timing to the audio (async `{ jobId }` only when it must transcribe), keeps cuts / word fixes / ids of unchanged words. Returns `{ format, timing, lines, words, alignment { method, aligned, interpolated, proportional }, problems, sample, droppedWordEdits? }`. |
| `transcript.align-narration` | `id` \| `path`, `regionId` (optional: one narration), `include` (false = out of transcript + captions), `force` | Generated narrations into the transcript: the script timed against the audio (local recognition), so the words are exactly the script; stored on the overlay (`audioOverlays[].transcript`) and merged where it plays. New narrations are aligned by `project.add-audio` automatically; this does older projects (default: every narration with a script but no words), re-times one (`force`), or opts one out / in. Async `{ jobIds: [{overlayId, jobId}] }`; each job returns `{ overlayId, wordCount, alignment }`. |
| `transcript.detect-language` | `id` \| `path`, `clipId` (optional) | Local language ID over up to 30 seconds of the clip. Returns `{ guess: { language, confidence } \| null }`. Confirm the guess before cloud transcription. |
| `transcript.get` | `id` \| `path` (default: open project), `fromMs`/`toMs` (EDITED-timeline window), `format` (`compact` default \| `text` \| `words` \| `full`), `includeCut` (compact: also list cut words; default false) | `compact`: only the words that play (cut ones counted in `cutWordsOmitted` and per segment `cut`; `includeCut=true` lists them with null edited times), segments with words as `[id, text, editedStartMs\|null, editedEndMs\|null, sourceStartMs]` (edited = as it plays, the playhead's clock; null = cut; sourceStartMs for `anchorSourceMs`) and segment `editedStartMs`/`editedEndMs`/`sourceStartMs`/`sourceEndMs`, ids shortened to a unique prefix. Cut by word id, not by ms. `text`: `"[m:ss.s] segment text"` lines in edited time, cut words left out (best for reading/planning). `words`: flat `words[]` with full ids and both time bases (use for jq scripts). `full`: the old `{words[], segments[]}` shape. Ids (full or prefix ≥4 chars) feed `delete-words` / `restore-words` / `insert-words`; unknown or ambiguous ids fail. |
| `transcript.delete-words` | `id` \| `path`, `wordIds` (string[]) | Translate word IDs into trim regions. Coalesces adjacent deletions. |
| `transcript.remove-fillers` | `id` \| `path`, `includeRepeats` (bool, default true), `force` (bool, default true: fillers fused to a word are cut at the word boundary with a fade; false keeps them in `kept[]`) | Auto-detect filler words ('um','uh','you know',…) plus back-to-back repeats. Bulk-trims them. |
| `transcript.search` | `id` \| `path`, `query` | Find a phrase across the merged transcript. Returns matches with their word IDs. |
| `transcript.insert-pause` | `id` \| `path`, `afterWordId` \| `sourceMs`, `ms` (30..60000) | Add `ms` of room-tone pause after a word (video holds the frame); a pause already there gets the new length. Placed at the real end of the word in the audio (`snappedTo`: measured / before-next / transcript). Returns `{ regionId, anchorMs, snappedTo, roomTone, updated }`. |
| `transcript.space-out` | `id` \| `path`, `preset` (natural \| relaxed \| tight), `fromMs`/`toMs` (edited), `dryRun` | Natural pacing: tops up gaps after commas, sentences and paragraph / speaker changes to the preset's targets with room-tone pauses. Never shortens; idempotent. Returns `{ pauses, addedMs, description, added, lengthened, skipped, items }`. Run after generating TTS narration. |
| `project.remove-pause` | `id` \| `path`, `regionId` \| `regionIds` \| `afterWordId` \| `all` | Remove inserted pauses (never freeze frames or speed changes). Returns `{ removed, notFound }`. |

## audio.* (v1.9.1)

| Command | Args | Purpose |
|---|---|---|
| `audio.normalize` | `id` \| `path`, `clipId` (required), `targetLufs?` (-16; range -70 to -5) | **Async**, poll `job.wait`. Loudness only (two-pass, -1.5 dBTP ceiling), no other processing. Skips an enhanced clip (already -16 LUFS); prefer `audio.enhance`. Silent/below -60 LUFS skipped with warnings. |
| `audio.enhance` | `id` \| `path`, `strength?` (light \| natural \| strong; default light), `keepBackground?` (bool), `echo?` (bool), `restore?` (bool, "Studio mic sound" in the app; unset = on on Apple silicon with macOS 14+, off on Windows and Intel Macs; TF-Restormer on Apple silicon, AP-BWE on Windows and Intel Macs; result `restoreEngine`), `reference?` (clip id or file), `off?` (bool), `clipId?`, `source?` (all \| host \| guest id); deprecated: `preset` (voice \| noise-reduction \| podcast \| off), `intensity`, `engine` | **Async**, poll `job.wait`. THE voice cleanup step: noise removal (engine automatic: studio model when downloaded, else DeepFilterNet3), event removal, click repair, tone match, boom control, leveller, de-esser, pause expander, -16 LUFS / -1 dBTP. Per source (podcast host and each guest). Always processes the original media; re-running replaces the result. Result: before/after metrics, `denoiser`, `denoiserReason`, `echo` per source. Enhance voice already removes room echo with the Studio AI model; only use `--echo` when the result reports the model did not run (fallback); when the model runs, `echo` is skipped and the source reports `echoSkipped: "ai-model-removes-echo"` + `echoSkippedReason`. |
| `audio.clean` | `id` \| `path`, `clipId?`, `echo?` (bool), `normalize?` (ignored) | **Deprecated alias** of `audio.enhance --strength=light` (`--echo` passes through; skipped with `echoSkipped` when the Studio AI model ran). Without clipId, clips already enhanced are skipped. Async. |
| `audio.reset-clean` | `id` \| `path`, `clipId?` | Synchronous alias of `audio.enhance --off` on every source: the original audio plays again. Omit clipId for all clips. Files kept. |
| `audio.probe` | `id` \| `path`, `clipId?`, `noiseDb?` (-30), `minSilenceSec?` (0.5), `startMs?` / `endMs?` (clip-source range), `offset?` / `limit?` (50, max 1000) | EARS without export: per-clip hasAudio, integratedLufs (null if unavailable/silent), tooQuiet (< -30 LUFS), mean/max dB, silence spans (clip-source time, paged: `silenceCount` all, `silencesInRange`, `silencesOmitted`, `nextOffset` until null), + the project's music-bed overlays. Synchronous. |
| `audio.audition` | `id` \| `path` (+ `clipId?`) or `file`, `spans?` `[{startMs,endMs}]` (clip-source ms, <= 30 s each) or `startMs?`/`endMs?` + `noiseDb?` (-30) / `minSilenceSec?` (0.15) to audition detected silences, `offset?` / `limit?` (50, max 200) | LISTEN to spans before a pause edit: per span `levelDb`, `peakDb`, `noiseFloorDb`, `verdict` (digital-silence / room-tone / breath / click / speech / mixed), timed `events` (breath, click, speech with levels), `quietCoreMs`, `startsInSpeech` / `endsInSpeech`, `beforeDb` / `afterDb`, `summary`. `file` audits any audio file (e.g. the export). Heuristic; synchronous. |
| `audio.detect-beats` | `id` \| `path`, `regionId?` (audio overlay; default the longest music track), `fromMs?`, `toMs?` (edited ms), `force?` (bool, re-analyse) | Synchronous (first analysis of a file takes a few seconds, then cached per file). Beats on the EDITED timeline: `beatsMs`, `downbeatsMs` (bar starts, 4/4 estimated), `tempoBpm`, `confidence`, `downbeatConfidence`, `beatsPerBar`, `track` window. Follows trim, in-point (`sourceStartMs`) and `loop`. No beats or confidence < 0.2 = no steady beat. |
| `project.place-on-beats` | `id` \| `path`, `regionIds` (overlay ids, play order) \| `paths` (image / video files to add), `every?` (1 \| 2 \| 4; default 2), `fromMs?`, `toMs?` (default the music's span), `musicRegionId?`, `expectedRevision?` | Synchronous. Item i plays from cut i to cut i+1 on the chosen beats (every bar starts on a downbeat). Existing overlays are retimed and re-anchored (a B-roll beat's transitions re-centre on its new edges); new files are added full-frame (stills with a gentle push). Returns `{ placed: [{ regionId, startMs, endMs, path? }], unplaced, tempoBpm, every, musicRegionId }`. |

## caption.* (v1.9.1)

| Command | Args | Purpose |
|---|---|---|
| `caption.toggle` | `id` \| `path`, `enabled` (bool) | Show/hide captions for the whole project. |
| `caption.set-template` | `id` \| `path`, `templateId` | New projects start by shape: vertical `hormoziEmphasis`, everything else `classic`. Static: `classic, modern, minimal, bold, spotlight, boxed, neon, colored, coloredWords, editorial, glowStack`. Animated (word by word as spoken): `kineticSlam, clipWipe, gradientPop, matrixDecode, glitchRgb, blendDifference`. Emphasis (key word, not spoken word; detects emphasis on apply): `hormoziEmphasis, tiltedBox, serifItalic, condensedCaps, scriptKeyword, wordBoxes, goldSerif, keywordBox, limeItalic`. More looks: `mutedBox, blackBar, oneWordPop, stickerTilt, spokenTilt, typewriterMono, softPill` (captions-metadata.md) (kebab-case aliases accepted). |
| `caption.set-style` | `id` \| `path`, color/font/stroke/positionY/wordsPerLine overrides, `highlightMode` (spoken\|emphasis\|both), `emphasisColor`, `emphasisBackgroundColor`, `emphasisScale` (0.5-2), `emphasisItalic`, `emphasisFontFamily`, `boxRotation` (0-15°) | Per-template style overrides. `positionY` is PERCENT of frame height from the top (0-100, default 85) — not a 0-1 fraction (fractions are auto-converted, but write percent). |
| `caption.set-look` | `id` \| `path`, `enabled`, `templateId?`, `wordsPerLine?`, `positionY?`, `style?` (caption.set-style's look fields as an object) | A COMPLETE caption look in one call that REPLACES the current one: anything it leaves out goes back to the template's own, never an earlier style's. How recipe captions are applied; use it to copy a look exactly. |
| `caption.set-punctuation` | `id` \| `path`, `preset` (`clean`\|`all`\|`none`), `remove` (marks: period, comma, question, exclamation, colon, ellipsis, quotes, dashes, brackets), `keepQuestionMarks` | Captions without full stops etc. (`clean` keeps `?`). Changes the caption rendering only, never the transcript text; words never merged; one undo step in the editor. |
| `caption.mark-emphasis` | `id` \| `path`; `wordIds` + `emphasis` (default true) to mark/unmark by hand, or none to detect; `detect`, `reset`, `minGapMs` (1200), `everyMs` (2500) | The key words emphasis styles mark (`word.emphasis`). Detection = speech-map strength ≥ 2 moments + numbers; hand marks survive re-detection unless `reset`. |
| `project.add-caption-region` (alias `project.hide-captions`) | `atMs` + `durationMs` or `startMs` + `endMs` (edited ms) | HIDE captions for a stretch, e.g. under a full-frame statement card or a UI demo. Returns `regionId`. |
| `project.remove-caption-region` (alias `project.show-captions`) | `regionId` (req; ids under `editor.captionRegions[]`) | Show captions there again. |

## export.* (v1.9.1 — the centerpiece)

| Command | Args | Purpose |
|---|---|---|
| `export.verify` | `exportId` \| (`exportPath` + project `id`/`path`) \| project only (newest export), `samples?` (default 8, max 24), `ssimFactor?` (2), `blockMargin?` (0.08), `colorFloor?` (0.025) | **Async.** Check an export matches the editor preview: picture length vs the edit (2-frame tolerance), sound present / not silent / same length as the picture, and editor-vs-export frame pairs at even moments plus inside every layout section's edges and near the end. Frames are compared perceptually (luma SSIM + region colour) against a re-encode baseline of the same preview frame at the export's own quantizer, so fine detail that H.264 roughens is not a mismatch; a wrong moment, a missing overlay or a colour shift is. Result `{ ok, summary[], durationOk, mismatches, frames[{atMs, reason, ssim, worstBlockSsim, worstBlockColor, baseline{qp,ssim,worstBlockSsim}, match, reasons[]}], audio{ok, lengthDiffMs, silent}, sheetPath }`. Run it after every export you hand over. |
| `export.timeline` | project `id`/`path`, `outputPath?` (.xml or a folder; default recordings folder), `captions?` (default true) | **Sync.** The edit as an editable timeline for Premiere Pro / DaVinci Resolve / Final Cut: FCP 7 XML (xmeml v5) on the ORIGINAL files, every cut of the main track (multi-clip seams, speed as Time Remap), camera on V2, image / video overlays above at their edited times, the voice (cleaned / enhanced file when there is one) on A1, music and SFX on their own tracks, at the export frame rate and aspect; an `.srt` of the kept words beside it. Result `{ xmlPath, srtPath, fps, width, height, durationMs, cuts, videoTracks, missingFiles, notes }`. `notes` lists what stayed in PandaStudio (zooms, caption styling, motion graphics, layouts, grade, freeze frames); tell the user. |
| `export.start` | `id` \| `path`, `outputPath` (optional), `quality` (`draft \| standard \| high \| ultra`; standard/high/ultra need a license, a free trial gets `quality_requires_license`; omitted = high, or draft on a trial), `normalizeLoudness` (optional: `streaming` \| `podcast` \| `spoken` \| `off`, or `true`/`false`, `-14`/`-16`/`-19`; default = the project setting, streaming), `format` (`mp4` \| `mp3` \| `wav` \| `m4a`), `bitrate`, `channels` (`source` default \| `stereo`\|`mono`), `sampleRate` (`source` default \| 22050 … 96000; MP3 <= 48000), `audiogram` (`true`\|`waveform`\|`cover`), `aspectRatio`, `rangeStartMs` / `rangeEndMs` (a layer already playing at the range start carries on from that moment: its video, keyframes and follow-motion keep their timing and it does not re-enter), `captions` (true burns them in, false leaves them out of this export only; omit = the project setting), `title` / `show` / `episode` (audio tags), `confirmFinalScenes` (the user's yes to path tracing live 3D scenes set to Final first) | **Async.** Live 3D scene graphics (`motion.place-scene`) render in their mode before the export; Final ones over 2 minutes fail with `final_scenes_need_confirm` and their estimate until `confirmFinalScenes: true`. Audio formats export the same mix as audio only (MP3 CBR, WAV 24-bit, M4A AAC), cut sample-accurately (exact-ms pauses and trims, no video-frame rounding) at the source's sample rate and channels unless overridden, tagged, cover art embedded. Audio-only projects as video: an audiogram or cover-art video, optionally a range. Render the project to MP4 on the native render engine the editor's Export Video button uses (no editor window needed). Returns `{ jobId, outputPath }`. Honours every region/style/caption/FX/motion-graphic in the project. The final mix is loudness-normalised (two-pass, -14 LUFS / -1 dBTP by default); the job result's `loudness` reports input/output LUFS or why it was skipped. |
| `export.list` | `limit?` `offset?` | Export library newest-first, 50 per page (`total`, `hasMore`). Entries carry `transcriptWords`, not the transcript; `export.get` returns the full entry. |
| `export.get` | `id` | Read a single library entry. |
| `export.update` | `id`, `patch` | Patch fields like generatedTitle. |
| `export.delete` | `id` | Delete library row (NOT the underlying MP4). |

## llm.*

PandaStudio bundles Gemma 4 E2B (~2B params). Good for summarisation / classification / short structured output. Bad for long prose or visuals.

| Command | Args | Purpose |
|---|---|---|
| `llm.status` | — | `{ downloaded, downloading, path, size }`. |
| `llm.infer` | `prompt` (string, required), `maxTokens` (number, default 256) | One-shot inference. Returns `{ text }`. |
| `llm.generate-title` | `id` \| `path`, `maxChars` (default 70), `instruction` | **Project-aware.** Reads the edited transcript, returns a YouTube-ready title. Names known speakers (podcast participants); `instruction` steers it. |
| `llm.generate-description` | `id` \| `path`, `maxChars` (default 1200), `instruction` | **Project-aware.** Returns a 3-5 sentence description naming known speakers; `instruction` = what to focus on. |
| `llm.generate-timestamps` | `id` \| `path`, `maxChapters` (default 8), `instruction` | **Project-aware.** Returns `[{ timeMs, label }, …]` chapter markers on the EDITED timeline (cut words skipped; first 0:00, each >= 10 s, all before the end). The LLM only writes labels. |
| `llm.generate-caption` | `id` \| `path`, `maxChars` (default 2200) | **Project-aware.** Returns a short social caption (punchy hook + hashtags) for `export.publish-social`. |

## ideas.* (what to film next, from YouTube outliers)

No UI: these give an agent the evidence (videos that beat their own channel's median views; 10x = ten times that channel's normal) and the agent writes the ideas. Public data through the app's yt-dlp, no YouTube account.

| Command | Args | Purpose |
|---|---|---|
| `ideas.research` | `query`, `seedChannel`, `creators`, `format`, `minMultiplier`, `maxAgeDays`, `maxChannels`, `period` | Outliers across a niche, each with a `why` line. YouTube: searches the topic (comma-separate several angles) and/or expands from a seed channel the audience watches, reads every channel found and ranks their recent uploads by multiplier. Trending: period month, maxAgeDays 30. With maxAgeDays, undated outliers are kept only once their publish date checks out (the rest count in stats.undatedSkipped). TikTok / Instagram (2.1.78+): creators (profile URLs or tiktok:@x / instagram:@x); unreadable ones land in stats.unreadCreators. Async (~20-40 s): returns { researchId, jobId }; job.wait, then ideas.get. |
| `ideas.list` | — | Every research in this workspace, newest first, with options, status, stats and top multiplier. |
| `ideas.get` | `researchId` (req), `limit`, `offset`, `onTopicOnly` | One research: outliers best first (25 per page), channels read (median views, hit rate, uploads a week), title patterns (phrases, hook shares, formulas). |
| `ideas.cancel` | `researchId` (req) | Stop a running research. |
| `ideas.delete` | `researchId` (req) | Forget a research. Confirm with the user first. |
| `ideas.channel` | `channel` (req), `platform`, `format`, `minMultiplier`, `limit`, `recent` | One creator's baseline (YouTube, TikTok, or signed-in Instagram) (median views, hit rate, uploads a week, subscribers) and its breakouts, best first. Works on the user's own channel. ~10 s. |
| `ideas.similar` | `channel` (req), `format`, `max` | Channels competing for a channel's audience (they keep showing up for the searches its best uploads rank for), each with its baseline. ~30-60 s. |
| `ideas.video` | `video` (req), `baseline`, `comments` | A video's stats, description, tags and chapters; baseline adds its multiplier against its channel's median; comments > 0 adds top comments by likes. |
| `ideas.transcript` | `video` (req), `language`, `timestamps` | A video's transcript from its captions, to study an outlier's hook, structure and pacing. |
| `ideas.keywords` | `seed` (req), `expand` | What people type into YouTube search around a seed phrase (autocomplete, a-z and question prefixes). |
| `ideas.demand` | `keywords` (req) | How much 1-15 search terms pull: median and top views of each term's top 20 results, share under a year old, the 3 most-viewed. ~30 s for 10. |
| `ideas.competitors` | — | The channels this workspace tracks, each with its last-scan baseline and breakouts (last 90 days, 2x or more). |
| `ideas.track` | `channel` (req), `tracked`, `format`, `platform` | Start tracking a YouTube channel, TikTok or (signed in) Instagram profile as a competitor (tracked: false stops). Up to 40. |
| `ideas.scan` | `limit` | Re-read every tracked competitor; returns the breakouts across all of them, best first. |
| `ideas.sources` | — | Which networks Ideas can read now: YouTube and TikTok always, Instagram once the user signed in. 2.1.78+. |
| `ideas.instagram-sign-in` | `wait` | Opens Instagram's sign-in page in a PandaStudio window for the USER to sign in (never type their credentials). 2.1.78+. |
| `ideas.instagram-sign-out` | — | Clears the Instagram session Ideas reads profiles with. 2.1.78+. |

## board.* (the weekly content board, 2.1.78+)

| Verb | Args | What it does |
|---|---|---|
| `board.get` | `week` | One week (Monday first) and the ideas tray; each card with stage, source (outlier + why), slot, accounts, caption, post and `missing` (what it needs before the user can approve). Exports of a card's project attach on read. |
| `board.add` | `title`, `angle`, `hook`, `notes`, `date`, `time`, `caption`, `networks`, `channelIds`, `youtubeAccountId`, `researchId` + `outlierId`, `breakoutId`, `why`, `routineRunId` | Adds an idea card (from an Ideas outlier when researchId + outlierId are given, from a tracked competitor's breakout with breakoutId, 2.1.90+). In a routine run, routineRunId links the card to the run. |
| `board.update` | `cardId` (req), the card fields, `exportId` | Edits a card; date "" takes it back to the tray; exportId attaches a finished video. An approved card's post is frozen. |
| `board.fill` | `cardId` (req), `overwrite` | Fill in with AI: the connected AI writes the card's empty angle, hook, notes, caption (and its own title in place of a copied one). 2.1.90+. |
| `board.make` | `cardId` (req), `projectId` | Creates (or links) the card's project. Returns `{ projectId, projectPath }`. |
| `board.remove` | `cardId` (req) | Takes a card off the board (project and export stay). Confirm first. |

Approving a card (which posts it) is only the user's Approve on the board: no verb does it.

## job.*

| Command | Args | Purpose |
|---|---|---|
| `job.get` | `id` (string, required) | Snapshot of one job's status + progress + result (a finished job as `job.wait` returns it). |
| `job.list` | — | Every job in memory (last hour after completion). |
| `job.wait` | `id` (string, required), `timeoutMs` (number, default 300_000 = 5 min, hard cap 30 min) | Block server-side until terminal state. Returns `{ job, timedOut? }`; `timedOut: true` is NOT a failure, call again with the same id. **Prefer this over client-side polling.** |
| `job.cancel` | `id` (string, required) | Cancel a running or queued job. Idempotent. |

## review.*

Review items are the numbered pins and drawings the user places on the editor preview (Draw `D`, Comment `C`, also as buttons in the row above the preview frame; `Esc` exits). Stored in `editor.reviewAnnotations` until resolved. Times are edited ms; `position` and `drawing` points are 0..1 of the frame; `targetIds` are the overlay / motion element / annotation region ids under the mark, or the clip under the point.

| Command | Args | Purpose |
|---|---|---|
| `review.list` | `id` \| `path` (default: the open project), `includeResolved` (bool) | Open items: `{ id, timeMs, range?, position, kind, drawing, targetIds, note, sentAt?, resolved, imagePath? }`. `imagePath` is a PNG crop of the composed frame with the drawing burned in. |
| `review.resolve` | `id` \| `path` (req), `annotationIds` (string[], req) | Mark items done after applying them; their pins leave the preview. Unknown ids fail the whole call. |
| `review.add` | `id` \| `path` (req), `annotation` (req: `timeMs`, `position`, `note`, `kind`, optional `range`, `targetIds`, `drawing`, `id`) | Add an item (id generated when omitted). |
| `review.update` | `id` \| `path` (req), `annotationId` (req), `annotation` (fields to change) | Edit note, range, position, targetIds or resolved; other fields kept. |
| `review.delete` | `id` \| `path` (req), `annotationId` (req) | Remove an item. Prefer `review.resolve` for completed work. |

## share.*

Hosted share links with comments (PandaStudio 2.1.53+). The app uploads a lighter 1080p copy of a finished export to share.writepanda.ai; viewers watch and comment without an account; comments come back as review pins. Storage is capped per plan and lifetime-plan links expire unless renewed. Every failure is `ok:false` with `details.code` (`trial_not_included`, `license_expired`, `subscription_ended`, `offline`, `quota_exceeded`, `video_too_long`, `file_too_large`, `not_video`, `file_missing`, `expired_deleted`, `removed`, `not_found`, `rate_limited`).

| Command | Args | Purpose |
|---|---|---|
| `share.status` | (none) | `{ available, reason, account }`. `account`: `tier` (lifetime \| subscription), `quotaBytes`, `usedBytes`, `remainingBytes`, `shareCount`, `expiryDays` (0 = never), `canRemoveBranding`, `maxBytes`, `maxDurationS`. |
| `share.create` | `exportId` \| `filePath` (one req), `title`, `password`, `copyLink` (bool, default true), `reviewPoints` (array), `suggestReviewPoints` (bool) | Async. Returns `{ jobId, taskId, reviewPoints? }`; the job result is `{ shareId, url, expiresAt, title, exportId, projectId, reviewPoints (count set), warning? }`. Job progress `data.stage`: checking, preparing, uploading, finishing. `reviewPoints` are set as soon as the link is ready (bad ones fail up front with `bad_review_points`); `suggestReviewPoints: true` with no `reviewPoints` uses `share.suggest-review-points`. A failure setting them leaves the link working and puts `warning` on the result. |
| `share.resume` | `taskId` (req) | Continue an interrupted upload. Async: `{ jobId, taskId }`. |
| `share.cancel` | `taskId` (req) | Cancel a running share or discard an interrupted one. |
| `share.list` | (none) | `{ account, shares, uploads }`. A share: `id`, `url`, `title`, `status` (ready \| expired \| removed), `sizeBytes`, `durationS`, `views`, `commentCount`, `openCommentCount`, `expiresAt` (epoch s \| null), `restorableUntil`, `hasPassword`, `commentsEnabled`, `branding`, `exportId`, `projectId`, `reviewPoints` (`[{ id, startS, endS, title, note, rect, approvals, changes }]`). |
| `share.update` | `shareId` (req), `title`, `password`, `removePassword` (bool), `commentsEnabled` (bool), `branding` (bool) | Rename, password, comments on or off, footer (hiding it needs Pro or Agency: `plan_required`). |
| `share.renew` | `shareId` (req) | Another full period from now; restores an expired link until `restorableUntil`. |
| `share.delete` | `shareId` (req) | Deletes the link, the hosted video and its comments. The local export stays. |
| `share.comments` | `shareId`, or `id` \| `path` (default: the open project), `importToReview` (bool, default true) | With `shareId`: `{ durationS, reviewPoints, threads }`. For a project: `{ shares: [{ shareId, title, url, reviewPoints, threads }], imported, added, removed, resolvedSentBack, pins }` and the comments become review pins (`source.kind: "share"`). A thread answering a review point has `pointId`, `pointTitle` and `verdict` (`approved` = Looks good, body may be empty, never a pin; `changes` = Change this, pinned with the point's title first). |
| `share.reply` | `shareId` (req), `body` (req), `commentId`, `timeS`, `name`, `pointId` | Owner reply to `commentId`, or a new owner comment at `timeS` (`pointId` ties it to a review point). |
| `share.set-review-points` | `shareId` (req), `points` (req, array; `[]` clears) | Replaces the link's review points in order. A point: `{ id?, startS, endS, title, note?, rect? }`, seconds into the shared video (or "m:ss"), title 1 to 80 chars, note up to 500, `rect` `{ x, y, w, h }` frame fractions or null, at least 0.5 s, at most 30. Keep `id` to keep the viewers' answers. Returns `{ shareId, reviewPoints }`. The link must be ready (`not_ready`). PandaStudio 2.1.93+. |
| `share.suggest-review-points` | `exportId` \| `filePath` \| `projectId` (one req) | Draft points from the edits (lower thirds, graphics, quote cards, text, elements, layout changes; speaker-following layouts and captions are not points), merged within 1.5 s, padded 0.5 s / 1 s, at most 12, in the export's clock (a range export is offset to its start). Uploads nothing. Returns `{ points, projectId, durationS, warning }`. PandaStudio 2.1.93+. |
| `share.resolve-comment` | `shareId` (req), `commentId` (req), `resolved` (bool, default true) | Mark a comment done or reopen it. |
| `share.delete-comment` | `shareId` (req), `commentId` (req) | Remove a comment and its replies (moderation). |

## preview.* (v1.9.2)

Floating, always-on-top overlay window that mounts the editor's WYSIWYG canvas. ~1-2s boot, same render code path as the in-app preview pane. Singleton — second `preview.show` reuses the existing window.

| Command | Args | Purpose |
|---|---|---|
| `preview.show` | `id` \| `path`, `atMs` (optional), `autoplay` (bool, default true), `width` (default 800), `height` (default 450) | Open or refocus the preview overlay on a project. |
| `preview.seek` | `atMs`, `id` \| `path` | Move the open editor's playhead to an edited time; waits until it lands. Read it back with `project.current` (`playhead.ms`). |
| `preview.hide` | — | Close the overlay. |
| `preview.list` | — | `{ open, size?, position?, url? }` — what's visible right now. |

## workspace.* / youtube.* (the rest: reference/projects-and-transcription.md "Workspaces", reference/publishing.md)

| Command | Args | Purpose |
|---|---|---|
| `workspace.get-brand` | — | The active workspace's brand kit (colors, fonts, logoPath, voice). Read it before authoring custom graphics and use its values. |
| `workspace.set-default-graphic-sound` | `sound` (id, path or `none`), `volume`, `scope` (`cards` default \| `all`), `reset` | The sound NEW motion graphics and motion elements start with (built-in: mouse-click on card / callout graphics). Placed graphics keep theirs. |
| `workspace.rename` | `id` (req), `name` (req) | Rename a workspace. |
| `youtube.list-channels` | `accountId` (req) | Re-pull a connected account's channels from YouTube (a just-created channel missing from `youtube.list-accounts`). Fails with `details.code` `youtube_permission_missing` when the channel permission wasn't allowed; `canStillPublish: true` = publish without `channelId`. |
| `youtube.disconnect` | `accountId` (req) | Remove a YouTube connection from the active workspace. Confirm with the user first. |

## window.*

| Command | Args | Purpose |
|---|---|---|
| `window.editor` | — | Open (or focus) the editor window. |
| `window.home` | — | Open (or focus) the home/dashboard window. |
| `window.exports` | — | Open (or focus) the MyExports library window. |
| `window.preview` | `id` \| `path` (optional) | **v1.9.1** — open the editor focused on a project so the user can SEE what an agent is doing visually. No rendering cost beyond the existing live preview pane. Chromeless overlay variant ships in v1.9.2. |
| `window.focus` | — | Bring the front-most app window to the foreground. (Available even when license-gated.) |
| `window.list` | — | Every open window: `{ id, title, url, visible, focused }`. |

## Details and edge cases

The MCP tool descriptions are kept short to save context. These are the details they leave out.

**Workspaces and projects**
- `workspace.set-brand`: empty-string fields are dropped; an unknown `voice` value is ignored.
- `workspace.capture-brand`: the first run downloads the HyperFrames capture CLI, so give it a long timeout.
- `project.duplicate`: the copy sits in the source's project folder and shares its media (not copied).
- `project.versions [--id|--path]` / `project.open-version --versionId [--id|--path]`: earlier versions of a project (a snapshot about every 10 minutes of editing: all from the last 2 hours, one per hour for 2 days, one per day for 30 days). `open-version` writes the chosen one as a NEW project "<name> (<date, time>)" beside the original and never changes the original; open it with `project.open`. Use when the user lost edits or wants an earlier state back; show them the times and ask which one when several fit. The editor has the same list under More (⋯) > Earlier versions.
- `project.package` / `project.import-package` / `system.move-projects-to-location` run as jobs: `job.wait` them; moving and packaging gigabytes takes minutes.
- `project.rename`: the file on disk keeps its name (files are keyed by project id), so renaming is safe while the project is open.

**Podcasts**
- `podcast.open-host [--sessionCode --projectPath]`: open or focus the live host window. Then run `podcast.status` for its guest link and readiness.
- `podcast.schedule [--sessionCode|--path|--id] --title --date=YYYY-MM-DD --time=HH:MM --timeZone=<IANA> [--scheduledAt=<ISO> --noDate --durationMin --guests=[{name,email,role,bio}] --topic --notes --streamTitle --draftRundown]`: create a planned episode (own join link) or update one. Guests replace the list; `--draftRundown` drafts the run of show from topic, notes and guests.
- `podcast.list-upcoming [--includeRecorded --timeZone]`: planned episodes not recorded yet, soonest first, undated last, with `day`, `displayStatus` (scheduled / prepared / live), `missed`, guests and `joinLink`.
- `podcast.get-episode --sessionCode|--path|--id`: one episode with links, guests, topic, notes, run of show and stream title.
- `podcast.invite --sessionCode|--path|--id [--out=/abs/invite.ics --hostName]`: join link, invite text and an .ics calendar invite (needs a date); `--out` writes the file.
- `podcast.status`: report the session code, guest link, connected guests, recording, sharing, upload, and finalization state. The host's `micMuted`, `cameraOff`, `cameraFilter` (+ `cameraFilterLive`: false = this computer can't run it live, guests see the plain camera) and `devices` (microphoneId, cameraId), and per guest `name`, `role`, `state`, `micMuted`, `cameraOff`, `cameraFilter`, `sharing`. The host's camera filter is `recording.set-camera-filter` (guests and the live stream see it; recordings stay as filmed and the take carries each person's filter into the episode). Guests choose their own look on the guest page; agents can't set a guest's look. A muted guest is silent in the call and their recording (on purpose: don't "fix" it); camera off sends no video, their recording keeps black frames so every track stays in sync.
- `podcast.start-recording` / `podcast.stop-recording`: the take. Everyone on stage records from the start, everyone else from their first time on stage (backstage stretches record as silence; a producer backstage and browser producers are never recorded). They return once recording has really started or stopped, and fail with the reason otherwise. The take goes into the episode project by itself as each track lands (also after the studio is left or closed); `stop-recording` returns `savedTo` (the episode project) and `takeId`. Wait for finalization and uploads (`podcast.status`) before editing.
- `show.list` / `show.create --name [--mode --host --crew --hostControl --recipeId --rundownTemplate --destinationIds --delivery]` / `show.update --id …` / `show.delete --id` / `show.set-delivery --id --delivery={folder, rawFiles, edit, audioMaster, shorts, youtube:{accountId, privacy}, notes}`: podcast shows (series) in the current workspace. `podcast.schedule --showId` starts an episode from the show's defaults. Raw files go to <folder>/<show>/<episode>/raw right after recording; the rest runs as the show's delivery routine (podcast.ended), proposed for the user to turn on.
- `podcast.set-mode --mode=hosting|producing`: who runs the show from the desktop. Producing: the desktop is the producer (id `producer`, backstage), the show's host joins by the host link (id `host`, on stage), guests and callers arrive backstage. Not while recording.
- `podcast.talkback --to=<ids>|stage [--active=false]`: the desktop's mic reaches only them (never on air, never recorded) until stopped.
- `podcast.cue-host --text`: a cue card on the host's page (up to 280 characters). Needs the host on the host link.
- `podcast.host-control --on=true|false`: the host gets Record, stage and next segment on their page. Off by default.
- `podcast.set-camera-flip [--horizontal=true|false] [--vertical=true|false] [--reset=true]`: mirror (horizontal) or flip upside down (vertical) the studio desktop's own camera, before or during the show. The program shows it on the next frame; it is saved per camera device. The recording file stays as the camera made it: the take hands the flip to the edit (the desk's track, `participants[i].flip`, and the clip's `flip` when it is the main source). `podcast.status` shows `cameraZoom.flip`.
- `podcast.set-camera-zoom [--trimBars=true] [--zoom=1..3] [--x=0..1 --y=0..1] [--reset=true] [--participant=<id>]`: frame a camera in the live studio, before or during the show (the program changes on the next frame). `trimBars` finds black bars on the live camera (an HDMI capture dongle's letterbox, a 4:3 camera in a 16:9 frame) and crops them, returning `barsFound`; `zoom` zooms in on the (trimmed) picture and `x`/`y` move it. The desk's camera is saved per camera device; another participant's is cropped in the program only. The take hands the crop to the edit (the participant's `cropRegion`). `podcast.status` shows `cameraZoom`.
- `podcast.start-screen-share` / `podcast.stop-screen-share`: share the host's screen with everyone in the call, any time (backstage too); it's recorded while recording is on. One person shares at a time (`activeSharer`). The start command opens the desktop source picker and waits (up to 2 minutes) for the host to choose; it returns `sharing: true` only when sharing really started, and fails with "cancelled" if nothing was chosen or with the capture error.
- `podcast.open-in-editor`: open the finished recording's episode when all guest camera and screen files have arrived (it's already in the project).
- `podcast.found-recordings [--path|--id|--sessionCode]`: recordings of an older take that never reached its episode (guest tracks by session code, plus the desktop camera recording that started nearest them), each with a `key`. No episode = all episodes.
- `podcast.missing-tracks [--path|--id|--sessionCode]`: people missing from an episode's takes: `missing` (their own recording never arrived, not in the edit) or `safety` (shown from the studio's safety copy, what the host received over the call). Each has `takeId` + `personId`.
- `podcast.add-track-file --takeId --personId --file`: put a person's own recording (they sent the file) in their place in that take; replaces the safety copy in the same tile, edits kept. The file is copied.
- `podcast.add-found-recordings --path --key`: add one to its episode (podcast clip, files moved into the project folder). Matched by time: ask the user first, and check the sync afterwards (`project.auto-sync-podcast`).
- `podcast.live-destinations`: saved stream destinations with masked keys (`keyHint`), platform, server and connected-account ids.
- `podcast.add-destination --platform --streamKey [--serverUrl --label --twitchChannel --youtubeAccountId --id]`: save or update one. YouTube/Twitch/Facebook have default servers; LinkedIn, X, Kick, relay and custom need `--serverUrl` (rtmp:// or rtmps://). Keys are encrypted on the machine (kept in memory only where the OS has no credential store). `podcast.remove-destination --id` deletes it.
- `podcast.check-upload [--destinations]`: ~6 s upload test; returns `uploadMbps`, `recommended` (720p30/1080p30), `insufficient` and a message (relay advice when several destinations don't fit).
- `podcast.go-live [--destinations=id,id --title --description --privacy --quality=720p|1080p --record --youtubeBroadcastId]`: starts the stream from the open studio (needs `podcast.open-host`). One encode (hardware H.264) goes to every destination over its own connection; one failing doesn't stop the others (`failedDestinations`). YouTube account destinations get a new broadcast (or the scheduled one) with the title, description and privacy. Guests are raised to ~720p while live. `--record` (default true) also starts the podcast recording.
- `podcast.stop-live`: ends the stream, completes YouTube broadcasts, saves the program as MP4 (`programPath`). The recording keeps going.
- `podcast.live-status`: `live`, `scene` + `sceneMode` (follow = auto), `onStage` / `backstage`, overlays, `outputs[]` (state connecting|live|reconnecting|failed, bitrateKbps, backlogMs, droppedFrames, reconnects, error, watchUrl, `viewers` where YouTube or Twitch reports them), `encoder`, `programPath`. Outputs reconnect by themselves (1-30 s backoff); one that never connected gives up after 4 tries (`failed`, usually a wrong key).
- `podcast.set-scene --scene [--participants]`: `auto` follows the speaker (cuts after ~1.2 s of talking, pair on a quick back-and-forth, screen while someone shares). Any other scene switches to manual until `auto` again. People not on stage are left out; a screen scene without a share falls back to the grid.
- `podcast.set-stage --participant [--stage=on|back --onAir --upNext --muted]`: on stage / backstage (before the show, recording or live), queue up next (they hear the show and get a cue), stream-only mute. Ids: host, producer, cohost, guest, guest-2, guest-3, caller-N, producer-web-N (browser producers can't go on stage). Hosting: guests joining during the show (and every call-in) start backstage. Producing: everyone but the host link starts backstage. Only on-stage people are in the stream, the recording and the edit.
- `podcast.show-overlay --kind ...` / `podcast.hide-overlay --kind`: lower-third (`--title --subtitle`, or `--participant` for their name), banner (`--text --style=bar|chip`), ticker (`--text`), comment (`--commentId`, default newest), logo, countdown (`--minutes`; shows the Starting soon card and, at zero, plays the intro and switches to auto). Styled with the studio look (workspace brand kit by default).
- `podcast.live-comments [--limit]`: YouTube (connected account) and Twitch (channel name) chat, newest last. Facebook, LinkedIn and X don't expose live comments.
- `podcast.play-media --which=intro|outro`: plays the studio's intro/outro video full-screen with its sound; the outro ends on the Ending card.
- `podcast.send-studio-chat --text`: private message to the guests.
- `podcast.studio-chat [--limit]`: read the private studio chat (newest last).
- `podcast.retry-output --destinationId`: retry a destination that gave up (`failed` in live-status).
- `podcast.reply-comment --destinationId --text`: reply in a live YouTube destination's chat as the channel (public: confirm the text with the user).
- `podcast.youtube-live-accounts`: connected accounts with `canLive`, plus `signIn` (false while YouTube live sign-in is coming soon: stream with a key); `podcast.youtube-connect-live [--email]` opens Google's sign-in for the live permission (the user approves; fails with "coming soon" while sign-in is off).
- `podcast.youtube-upcoming --accountId` / `podcast.youtube-schedule --accountId --title --scheduledStartTime [--description --privacy --thumbnail]`: scheduled broadcasts (default unlisted). Going live on one with `go-live --youtubeBroadcastId` keeps its own title, description and visibility unless you pass them.
- `podcast.twitch-accounts` / `podcast.twitch-connect` / `podcast.twitch-disconnect --accountId`: Twitch sign-in (only when the build has a Twitch app id, `signIn`; otherwise coming soon: use `--streamKey --twitchChannel`); `add-destination --platform=twitch --twitchAccountId` then fetches the key and sets the title.
- `podcast.set-live-look [--primary --accent --background --font --logo --logoPosition --backgroundImage --tileStyle --padding --nameTags --hostName --intro --outro --thumbnail --tickerText --startingText --brbText --endingText --title --description --privacy --lowerThirds=[{title,subtitle}] --useBrandKit]`: the Brand tab, intro/outro, thumbnail, the episode's title / description / visibility (Setup) and the saved lower thirds. Paths are absolute; an empty string clears.
- `podcast.stop-media`: stop the intro/outro that's playing.
- `podcast.eject-caller --participant=caller-N [--ban]`: remove a caller from the show (ban keeps them out). Callers come from the call-in link (`podcast.status` → `callInLink`); they always start backstage, are recorded once brought on stage during a take, and don't take the invited-guest slots.
- `podcast.events [--since=<cursor> --types=comment,transcript,… --limit --waitSec=30]`: the show's event stream (comments, studio chat, speaker, transcript, segment, health, participant, recording, live, scene, share, marker, card, approval, producer). Returns `{events, cursor, missed}`; pass `cursor` back.
- `podcast.transcript [--lastMinutes --speaker --sinceAt]`: the live transcript of every participant, transcribed locally; `transcriber` reports its state.
- `podcast.get-rundown`: the run of show, the running segment and its time left.
- `podcast.set-rundown --rundown=<json>`: replace the run of show (keep segment ids to keep the clock).
- `podcast.draft-rundown --brief [--minutes --guests --apply=false]`: the producer drafts the run of show, guest lower thirds and YouTube title/description/thumbnail idea on the assistant's model.
- `podcast.segment [--id | --next] [--waitSec]`: start a segment (autonomy applies to --next).
- `podcast.add-marker --kind=chapter|clip --title [--agoSec --waitSec]`: a chapter or a "clip this" moment; lands in the project after the show.
- `podcast.producer-status`: autonomy, run of show and clock, host cards, pending approvals, markers, summary, follow-ups, audience questions and flagged comments, transcription status.
- `podcast.set-autonomy --mode=off|suggest|auto`: the host's setting for what the producer and agents may do alone. Ask first.
- `podcast.approvals`: actions waiting for (or decided by) the host.
- `podcast.producer-refresh`: run the producer's live analysis now.
- Autonomy applies to `go-live`, `stop-live`, `stop-recording`, `set-scene`, `set-stage`, `show-overlay`, `hide-overlay`, `play-media`, `stop-media`, `set-live-look`, `eject-caller`, `segment` and `add-marker`: when the host must approve, they return `{status: "pending-approval", approvalId}` after `--waitSec` (default 45); a declined one fails with "The host declined".
- Links carry tokens: the guest link (`joinLink`) admits invited guests, the call-in link admits callers; the session code alone admits nobody. `add-destination` also takes `--authMode=account|key` (YouTube) and stores any `?token=` on a server URL encrypted like the key.
- `project.add-podcast-clip`: guests auto-sync by audio cross-correlation; preview and export draw every participant through the N-party podcast layout.
- `project.set-podcast-source-crop --id --clipId --source=host|guest|guest-2|guest-3|share:0 --x --y --width --height`: independently frame any recorded camera or screen share. Coordinates are normalized 0–1; `0,0,1,1` resets framing. Applies to preview and export.
- `project.list-podcast-screen-shares --id [--clipId]`: list each share's owner, clip-local/source timing, edited timeline timing after trims and speed changes, and whether the section remains visible. This is the data behind the editor's screen-share marks.
- `project.auto-sync-podcast --id --clipId`: cross-correlates each guest's audio against the host, stores a per-participant offset, and returns the offsets with a confidence. Use it after `add-podcast-clip --autoSync=false`, or to redo a sync.
- `project.set-participant-offset --id --clipId --speaker=guest|guest-2|guest-3 --offsetMs`: manual nudge, ±10000 ms. Positive delays that participant; 0 clears it. The host is the reference clock. Applied in preview and export. (`project.set-webcam-offset` only reaches the first guest.)

**Clips, regions and overlays**
- `project.move-clip`: a move never drops a region. A region anchored inside a cut starts where kept content resumes. Out-of-range `toIndex` is clamped.
- `project.split-clip`: clips always play their media from 0; an in-point is a head trim (the same as dragging a clip's left edge).
- `project.add-audio`: `fadeOut` only applies to bounded overlays (ignored on an uncapped full-length one). Useful to crossfade the seam of a looped music bed.
- `project.follow-speaker [--minTurnMs --pair --exchangeTurnMs --vary --varyMinMs --varyMaxMs --snapToCutMs --dryRun]` → `{ segments: [{ startMs, endMs, preset, participants }], replaced, onCuts, changes }`: podcast recordings only; cut to whoever talks (podcast-solo), both people in quick exchanges (podcast-pair), no cut for interjections. Each layout change lands on a cut within `snapToCutMs` (450). Long turns vary by default (solo / both every 15-25 s, switching on cuts; `--vary=false` turns it off). Sections are priority -1 (the base layer); overrides with `priority >= 1` survive a re-run. Run after the cuts.
- `project.set-podcast-divider [--color=#RRGGBB --width=<px at 1080p, 1-40> --clear]` → `{ podcastDivider: { color, width } | null }`: a line between podcast participant tiles (side by side, 9:16 two-shot, grids), preview = export. Default none (flush tiles, or the wallpaper between them with padding). Pass only what changes; `--width=0` / `--clear` removes it.
- `project.clear-regions --regionType [--fromMs --toMs --match=overlap|inside --linkGroupId --preset --origin --dryRun]` → `{ removed, removedIds, revision }`: remove many regions of one type in one revision (all, a link group, a preset, a placing pass, a window). Linked peers of other kinds go too. Replace = clear, then add.
- Overlapping layouts (clip-transform): the higher `priority` shows (default 0, follow-speaker -1, -10..10), then the later start, then the shorter, then the later added. Set it with `add-clip-transform-region --priority` or `update-region --priority`.
- `project.auto-reframe`: without `zoom`, each speaker's face is sized to a consistent fraction of the frame. Works on footage that already has the canvas shape too (16:9 in 16:9): the crop punches in on the speaker inside the frame, which is how to get face-tracked / active-speaker zooms on the main video (`center-camera-on-face` only tracks a separate camera card). Letterbox bars are detected once per clip and stay excluded even after `project.set-screen-transform`.
- `project.add-motion-graphic` with `file=bundled:transition/<id>`: stamps the transition id, so it cover-fits any canvas (a 16:9 sweep fills 9:16) and carries its own sound.
- `project.set-overlay-crop`: out-of-range values are clamped; the worst case is the whole source.
- `project.set-overlay-chroma-key`: first enable uses similarity 0.45, smoothness 0.25, spill 0.5; `color: auto` is read from the edges of the overlay's first visible frame. Preview, render-frame and export share one keyer.
- `project.set-clip-chroma-key`: same defaults and `auto` detection (the clip's or camera's first frame). A camera key needs a clip with a camera. `keyStrength` keyframes on an `add-motion --target=frame` (main) / `--target=webcam` (camera) track fade it.
- `project.add-mute-region` / `project.hide-captions`: regions may overlap.
- `project.check-broll --moments='[{wordId|atMs, endWordId?, durationMs?, picture?, layout?}]'` (`minGapMs`; alias `plan-broll`; `layout` full|inset, the add-broll layout you plan): checks the B-roll moments YOU picked (any language); other overlays count by where they sit and how they stack (a thin header or logo strip drawn over the picture is fine, a graphic the picture would hide or one covering most of it blocks) → `checks[]` ({ok, atMs, durationMs, phrase, sentence, problems[], suggestion?, insetSide}), `free[]`, `imageConnector`; the LAST step of an edit, and ask before any images.
- `project.add-bleep` (`wordIds` or `startMs`/`endMs`, `sound` tv|low|high|retro|silence, `volume` 0-1, `mask` stars|none, `padMs`): censor words with a tone of exactly their length, captions masked; `project.update-bleep` (`bleepId`, sound/volume/mask, `nudgeStartMs`/`nudgeEndMs`), `project.remove-bleep` (`bleepId` or `wordIds`). Overlapping bleeps merge.
- `project.add-emoji`: each emoji asset is downloaded once, then cached.

**Transcript**
- `transcript.find-replace`: a match that crosses a deleted stretch is split at the cut: the replacement goes on the kept words and the deleted words stay as they were (listed in `splitMatches`). Result: `{ replacedCount, wordsPatched, wordsMerged, trimsChanged: false, splitMatches }`.
- `transcript.restore-words`: removes the words' time from every cut covering them (silence cuts included, so a word a silence cut took comes back); a cut over a whole deleted sentence is split so the other words stay deleted. Returns `trimsRemoved` (cuts changed), `wordsRestored` (words that were cut and now are not), `notCut` (ids that were not cut). Nothing changed = no write, same revision.
- `transcript.insert-words`: timing fills the gap the dropped word left, sized to the local speaking rate, borrowing a few ms from the previous word when the neighbours touch. A voiceover / narration word id (`audio-N-w-i`) as the anchor inserts into that track's words (result `overlayId`, `insertedWordIds`; its later ids shift up).
- `transcript.transcribe`: the job result includes `wordEditsReapplied`; each `droppedWordEdits[]` entry is `{ clipId, description, reason }` with reason `no-match`, `conflict` or `crosses-cut`.
- `caption.set-style`: a px `fontSize` is converted to rem before the 1.0-5.0rem clamp.

**Media, recording, motion**
- `recording.start`: on a brand-new install that never recorded, the first call returns a "grant Screen Recording and retry" error rather than hanging.
- `recording.open-recorder [--script="…" --mode=camera|screen|both --orientation=landscape|portrait --speed=0.25-3 --fontSize=16-72]`: opens PandaStudio's recorder bar for the USER, with `script` in the teleprompter (hidden from the recording, scrolls with the take, voice tracking available). Default mode camera with a script, both without. `orientation` sets the camera shape for a camera take (portrait 9:16 for Shorts / Reels / TikTok, landscape 16:9 for YouTube); a screen take records the screen as it is and its shape is set while editing (`editNote`). Returns `{ opened, mode, teleprompter: { words, readSeconds } | false }`. The user presses Record; you never start their camera or mic. Fails while a recording runs. MCP clients that show views get a recorder card (edit the script, reopen, "I've recorded it").
- `media.generate-image`: `referenceImagePath` also accepts an https URL (uploaded to Higgsfield for you, or inlined for Replicate). `transparent=true` always returns a `.png`. `outputName` is slugified with a timestamp appended (same for `media.image-to-video`).
- `media.image-to-video`: with `--id`/`--path` it places the still natively: an image clip (kind image) with a keyframed motion region, or with `atMs` a cutaway image overlay; returns `{ mode: "native", placement, clipId?, regionId, startMs, endMs }`. Without a project, or with `--bake=true`, it writes an MP4 and returns `{ mode: "baked", videoPath }`. See `reference/native-motion.md` "Still image clips and Ken Burns".
- `project.add-clip --media=<image> --durationMs=<ms> [--fill=false]`: a still as a main-track image clip (at least 16 ms: a single frame at any rate, e.g. 40 ms at 25 fps). `project.set-clip-duration --clipId --durationMs`: how long it shows.
- `preview.seek --atMs [--id]`: moves the open editor's playhead to an edited time and waits until it lands (returns `landedMs`).
- `project.set-animation --regionType=annotation|overlay --regionId --enter --exit`: enter / exit transitions (fade, pop, rise, zoom, slide-*). `caption.move`: caption placement track over a span.
- `motion.render-html`: seek through the timeline, never `window.__hf.seek`: it skips the compositor invalidation and renders with 1-second stalls.
- `motion.verify-frames`: frames are written to `<recordings dir>/<outputName stem>/frame-<ms>.png`. The full-res `path` is ~2 MB as base64; read `previewPath`.
- `motion.screenshot`: `atMs` snaps to the 30 fps frame grid and clamps to the composition's `data-duration` (result `atMs` = time captured, `warnings` when clamped). `outputPath` is 1920x1080; `previewPath` is a 1280-wide copy.
- `system.report-issue --title --details [--kind --key --userGoal --command --workaround --agent --id|--path --userContent --userConsented]` → `{ sent, id?, fingerprint, reason? }`: report a PandaStudio problem to the team.
- `matte.export-cutout --id [--clip --source=camera|main --format=webm|mov|png --startMs --endMs --atMs --inverse --audio --outPath]` → `{ jobId, outputPath, backgroundPath?, format, clipId, source }`; `job.wait` result adds `durationMs`, `fps`, `frames`, `width`, `height`, `audio`, `engine`, `usedIn`, `warnings?`. Transparent person cutout (webm VP9 yuva420p, mov ProRes 4444, png RGBA) at the source size; edited-timeline range, cuts skipped, 1x speed. Default output `<recordings>/<project>-cutout-<time>.<ext>`.
- `asset.list-fonts [--includeSystem]` → `{ bundled, scriptFallbacks, custom, system? }`: families for caption / annotation `fontFamily`.
- `asset.import-font --path=<.ttf|.otf|.woff|.woff2> [--family]` or `--google="Montserrat"` → `{ family, fileFamilies, kind, alreadyImported, warnings? }`: imports a font the same as the font picker (copied into PandaStudio, shows in the pickers and `asset.list-fonts` custom, draws in preview and export). Use the returned `family` as `fontFamily`. Only fonts the user owns or openly licensed ones (Google Fonts are).
- `asset.list-camera-filters`: the camera filter looks (id, label, description).
- `asset.list-luts` categories: natural, cinematic, dramatic, vintage, modern. `asset.list-music` `recommendedFor`: youtube-long, shorts, linkedin, loom.
- `preview.show`: a single window, takes 1-2 s to boot.

**Export and publishing**
- `export.start`: reuses an editor window already open on the project, otherwise renders in a hidden one that closes afterwards. Loudness: -14 LUFS integrated / -1 dBTP by default, two-pass, video untouched; the result's `loudness` carries `preset`, `targetLufs`, `mode` (linear|dynamic) and, when skipped, `reason` (no-audio|silent|failed|unavailable).
- `export.verify` result: `durationMs`, `expectedDurationMs`, `durationDiffMs`, `compared`, `baselineMode` (`reencode` or `fixed`), `frames[{ atMs, reason, ssim, worstBlockSsim, worstBlockColor, meanColor, meanDiff, worstBlock{x,y}, baseline{qp, ssim, worstBlockSsim, worstBlockColor}, limits, frameOffset, match, reasons[], previewPath, exportPath }]`, `skipped[]`, `audio{ expected, present, maxVolumeDb, silent, ok }`. `reasons` say in words what differs (a region's shape/content, its colour, the whole frame); `worstBlock` points at it.
- `export.set-thumbnail`: copies the file into the managed thumbnails folder; prefer `export.generate-thumbnail` when you want iteration history.
- `export.publish-youtube`: expect roughly 30 s per 100 MB to upload. `channelId` is optional (the upload goes to the account's own channel). `details.code` `youtube_permission_missing` = the user unticked a Google permission: relay `details.message`, follow `details.howToFix` (reference/publishing.md). To replace a thumbnail, `export.generate-thumbnail` output is already 1280x720.
- Preview proxies are made for 10-bit, 4:2:2/4:4:4, HDR, ProRes/DNxHD, or over-150 Mbps sources.

## Reference style learning

| Verb | Arguments | Result |
| --- | --- | --- |
| `recipe.prepare-reference` | `file` (absolute path), `title`, `sourceUrl` (optional) | Async evidence preparation only: contact sheets, motion windows, mixed-audio excerpts, manifest and limitations. Agent inspects and saves with recipe.save; leaves projects unchanged. |
| `recipe.look-frames` | `id` | The recipe's target look: stills of its finished edit at key moments, each with `shows`. Returns `{ frames: [{ path, shows, atMs }], missing }`; over MCP the images are attached. Look before editing; compare `project.render-frame` at the matching beats before done. Match the look, never the content. |
| `reference.check-link` | `url` | Is this a YouTube / TikTok / Instagram / X single-video link? `{ url, platform }` or a clear error. No download. |
| `reference.gallery` | — | Curated references `{ entries: [{ id, title, creator (@handle), creatorName, avatar, platform, format, views, viewsLabel, durationMs, poster, sourceUrl (the original post), referenceVideo (hover preview, optional), resultVideo, recipeId, tags }] }`. `reference.prepare --galleryId` fetches the whole original from `sourceUrl`. |
| `reference.prepare` | one of `url`, `file`, `galleryId`; `title` | Async. Fetch (on this computer) + study; 30-min cap. Result `{ id, title, durationMs, manifestPath, source }`. Guards the reference. |
| `reference.analyze` | `id`, `analysis` (object, optional), `providerId`, `modelId` | Setup analysis: title, format, aspect, summary, elements, ≤5 slots. Async on the user's model, or stores the given analysis. A failed model run returns `analysisFailed: true`, `analysisError` and `warning` (default slots only). |
| `reference.render` | `id`, `slots`, `mode` (learn\|recipe\|save), `recipeId`, `saveRecipe`, `recipeTitle`, `projectId`, `note` | `{ prompt, missing }`: the rebuild → compare → score → content instruction, or with `mode=save` the study-and-save-a-recipe instruction (no video). Changes nothing. |
| `reference.compare` | `id`, `frame` (abs PNG), `atMs` (reference ms) | Side-by-side JPG `{ path, referenceFrame }`. |
| `reference.score` | `id`, `element`, `score` (1-5), `note`, `atMs` | Records a rebuild's closeness; one per element. |
| `reference.attach` | `projectId`, `id`, `recipeId`, `clear` | Writes `reference` on the project (metadata only). |
| `reference.get` / `reference.list` / `reference.delete` | `id` | Prepared references. Delete removes downloads + study files, not uploads or projects. |

### Concurrent project saves

Concurrent editor saves: `project.batch` retries only the conflicting command
(up to three attempts with a short backoff), preserving earlier steps. Async
transcription, voiceover, audio cleanup and rendered graphics, plus face tracking
and auto-reframe, plus downloaded-media placement, merge computed results onto the latest project and retry saves.
They preserve unrelated editor edits; transcription also reapplies current word
fixes and skips clips removed during the job. Explicit `expectedRevision`
preconditions still apply. Exhausted conflicts use `code: "revision_conflict"`,
`status: 409`, `expected`, and `actual`: HTTP 409 for thrown save conflicts,
`results[].details` for batch failures, and `job.errorDetails` for failed jobs.
Re-read before trying again; do not overwrite with an old project snapshot.

### Confirm language before re-transcription

`pandastudio transcript.detect-language --id=PROJECT --clipId=CLIP` runs local
language ID on up to 30 seconds and returns `{ guess: { language, confidence } | null }`.
It needs the bundled Whisper model and never downloads it or uploads audio.
Ask/confirm the language when a transcript looks wrong or speech is non-English.
`pandastudio transcript.transcribe --id=PROJECT --clipId=CLIP --force=true --language=tamil --provider=deepgram`
overrides workspace preferences for this run only. Supported language names include
English, Parakeet's European set and the Whisper languages. Provider is
`local|apple|deepgram|elevenlabs`. Never use cloud or apple with `auto`; choose a language first.
Cloud needs a connected key and user consent to upload audio. Surface job `warnings`
when a network/provider failure caused a local fallback.

`pandastudio system.set-transcription-preferences --language=tamil --provider=deepgram`
saves workspace defaults in one write (any of `language`, `provider`, `engine`).
`pandastudio system.download-whisper-model` (async job) fetches the ~550 MB Whisper
model that language-locked local transcription needs; ask the user first. Use only when the user wants future
videos to use these choices, and confirm cloud upload consent first.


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
- `pandastudio project.list --folderId=<folder-id> --json` or `--topLevel=true`: filter projects. Rows include folderId, folderName, parentProjectId and origin.

`project.new`, `project.duplicate` and `project.fork-from-shot` accept an optional
`--folderId` destination. Folders are workspace-scoped and have no nesting.
Migration changes only metadata, never file locations.


| Command | Arguments | Behavior |
|---|---|---|
| `brand.list-assets` | none | List active workspace brand media. |
| `brand.add-asset` | path, name?, role? | Copy a local image, video or audio into the library. |
| `brand.remove-asset` | id | Remove library entry, preserving media used by projects. |
| `project.add-brand-asset` | id, assetId, atMs?, placement? | Insert at edited time; outro appends. |

`workspace.set-brand` accepts `brand.savedColors`: up to 24 normalized, unique hex colors.

| Command | Arguments | Behavior |
|---|---|---|
| `motion.edit-element` | `id`, `regionId`, `selector`, `patch` (required), `expectedRevision` | Async. Edit one HTML graphic element and re-render in place. `#id` or stable `data-panda-element` selector; text runs, paired x/y, width/height, rotation, layer, allowlisted styles. Mapped text-only edits preserve template slots; structural edits become HTML. |

### Agent run undo

Every in-app agent turn that changes a project is snapshotted (the chat's
"Undo this run" / "Redo run" buttons use the same snapshots). The newest 20
per project are kept in the app's data folder and removed with the project.

| Command | Args | Notes |
|---|---|---|
| `agent.run-list` | projectId, sessionId? | Runs that changed the project, oldest first: runId, sessionId, prompt, createdAt, undone, interrupted. |
| `agent.run-restore` | projectId, runId, confirmRevision? | Undo (restore the whole project to before the run), or redo when undone. Over later edits it writes nothing and answers `{ confirmationRequired: true, revision, laterEdits }`; repeat with `confirmRevision` only after the user agrees to lose them. Generated media files stay on disk. |

MCP: `agent_run_list`, `agent_run_restore`.

### Tidy cuts a few frames apart

`pandastudio project.tidy-cuts --id=PROJECT [--dryRun=true] [--windowMs=400] [--regions=false] --json`

The fix for the stutter warnings editing verbs return ("Two picture changes N frames apart ... reads as a stutter"). Filler and silence passes on a long recording leave pairs of cuts 1-5 frames apart with a sliver of kept media between them. For each pair (two cuts, or a cut and a clip join) closer than `windowMs` (edited ms, default 400, 100-1000):

- nothing heard in the sliver (no word overlaps it by 30 ms or more): the sliver is cut too, so the two cuts are one (`action: "merged"`); nothing audible is lost;
- a word heard there (a short "I" between two pauses): the cuts on either side give back just enough of the pause they removed for the sliver to play longer than the window (`action: "widened"`, `restoredMs`, `words`); time holding a cut word is never given back (120 ms after / 80 ms before a cut word stays cut);
- neither possible: listed in `unresolved` with the words and why.

With `regions` (default true), a zoom / camera move / layout / overlay edge more than a frame and at most `windowMs` off a cut moves onto it (transitions are left; a region never gets shorter than 200 ms or newly overlaps another in its list; anchors are re-stamped so later cuts keep it on the cut). A point-anchored region whose moment was in a sliver that got cut moves to the first kept moment after it instead of being dropped.

In the editor the same pass is the Transcript panel's More options, Tidy cuts (one undo step, a toast says what changed). `--dryRun=true` reports the same result without writing. Returns `{ path, revision, merged, widened, regionsSnapped, changes: [{ action, editedAtMs, keptMs, sourceStartMs, sourceEndMs, restoredMs?, words? }], regionSnaps: [{ list, id, startMs, endMs, fromStartMs, fromEndMs }], unresolved, stuttersBefore, stuttersAfter, remaining: [{ atMs, message }] }` (`message: "nothing to tidy"` when nothing changed; no write then). `remaining` lists stutters it does not handle (two regions near each other, unresolved pairs). One revision; `expectedRevision` is supported. MCP: `project_tidy_cuts`.

`transcript.delete-words`, `transcript.remove-fillers` and `transcript.remove-silences` already merge the wordless slivers next to their OWN new cuts (`tidiedCuts` in their result; `--tidy=false` keeps the cuts exactly as made). They never widen; run `project.tidy-cuts` after the cut passes for the rest.

### Close a timeline gap

`pandastudio project.close-gap --id=PROJECT --startMs=2500 --endMs=4000 --lane=media:0 --json`

The timeline's right-click "Close gap", one revision (one undo step in the editor). Times are edited milliseconds.

- Omit `lane` (or `main`): ripple-delete the range from the video. It becomes trim cuts; inserted pauses and freeze holds inside it are shortened or removed rather than cutting footage. Anchored regions (focus regions included) are rebased; free-anchored regions ripple in edited time. A voice track (narration, voiceover) crossing the range has the same stretch cut out of it: it splits at the join (the part after gets a new `audio-N` id and an in-point past the closed stretch), only the words heard in the range go and every later word moves back with the video. Music beds play straight across the join. Each edge snaps to the quietest point nearby without clipping a kept word, like `project.add-trim` (`edges` in the result; `--snapToAudio=false` = exact ms). To cut by words, use `project.add-trim --afterWordId --beforeWordId`.
- `media[:index]`, `audio[:index]`, `effects[:index]`: the range must be empty in that sub-lane (zero based, packed by start time like the timeline row). Every later item in the lane moves left by the range length and has its source anchor re-stamped; a moved voiceover's words move with it. Speed changes are never moved and count as occupied.

Returns `{ path, startMs, endMs, lane, revision, edges?, notes? }` (the start/end actually cut). A range that is not empty (or a lane that does not exist) fails and changes nothing. `expectedRevision` is supported. MCP: `project_close_gap`.

### Give overlays their own timeline rows

`pandastudio project.set-overlay-lane --id=PROJECT --ids='["shot1","shot2","whoosh"]' --lane=separate --json`

Pins media overlays (B-roll, graphics, transitions) or audio tracks to a row of their timeline lane, so each keeps its own row; unpinned items that don't overlap share a row. Rows are zero based, top first. One revision, layout only (times, `zIndex` and `layer` are unchanged).

- `overlayId` + `lane`: one item. `ids` + `lane`: the same row for all, or `separate` for ids[i] on row i. `assignments`: `[{"id": "...", "lane": 2}, {"id": "...", "lane": null}]`.
- `lane` 0-31, or `null` / `auto` to unpin. Ids must be media overlays or audio tracks; main-track clips are one sequential track.
- A pin onto a row another pinned item holds at the same time fails with the clashing id and changes nothing; unpinned items move out of the way.

Returns `{ path, pinned: [{id, row, lane}], timelineLanes: {media, audio}, revision }`; `timelineLanes` (ids per row, also on `project.read`) uses the same numbering as `project.close-gap --lane=media:1`. `expectedRevision` is supported. MCP: `project_set_overlay_lane`.

## Agent: questions, plans, routines and memory

| Command | Args | Purpose |
|---|---|---|
| `chat.ask` | `question` (req), `options` (req, 2-5 strings or `{label,detail}`), `recommended`, `allowOther` | In-app agent only: show a multiple-choice card in PandaStudio's chat. Doesn't wait: end your turn; the answer arrives as the user's next message. External callers get `not_supported`. |
| `motion.propose` | `id`/`path`, `fromJob` or `file`, `atMs` (req), `durationMs`, `title` (req), `reason` | In-app only: play a rendered graphic in the chat with Add to timeline / Try another. |
| `post.plan` | `rows` (req: `[{exportId, channelIds|networks, caption, when}]`), `summary` | In-app only: an editable posting schedule; nothing posts until the user approves, then each row runs export.publish-social. |
| `plan.propose` | `id`/`path` or `newProject` (`{name, aspectRatio}`: a video with no project yet; creates it), `summary` (req), `steps` (req, `[{title, stage, detail, needsApproval, background}]`: one step per lane; `background` = a job that runs alongside later steps), `questions` (`[{text, options, recommended}]`), `recipeId`, `source` | Write the plan the user approves before you edit; shows the plan card. End your turn after it. |
| `plan.get` | `id`/`path`, `includeHistory` | The open plan with step statuses and the next step. |
| `plan.answer` | `id`/`path`, `planId`, `questionId` (req), `optionId` (req) | Record the user's answer to a plan question. |
| `plan.start` | `id`/`path`, `planId` | Start the plan (the card's Start editing). Only when the user said go. |
| `plan.update-step` | `id`/`path`, `planId`, `stepId` + `status` (running, done, skipped, failed) + `result`, or `updates` (`[{stepId, status, result?}]`: several steps in one call) | Report steps with the real counts. Returns a receipt (`step` or `steps`, `next`, `inBackground`, `left`). |
| `plan.finish` | `id`/`path`, `planId`, `status` (req: done, dismissed) | Close the plan. |
| `routine.templates` | — | Ready-made routines with the settings for routine.propose. |
| `routine.list` | — | Routines (proposed / on / paused), trigger in words, next run, last runs. |
| `routine.propose` | `name` (req), `prompt` (req), `schedule` or `event`, `timezone`, `precheck`, `autonomy`, `notify`, `template` | Propose a routine; created OFF, the user turns it on from the routine card. |
| `routine.update` | `routineId` (req), any of the propose fields | name/notify now; prompt, trigger, precheck, autonomy as a pending change the user approves. |
| `routine.pause` / `routine.resume` | `routineId` (req) | Stop / restart a routine. |
| `routine.run` | `routineId` (req) | Run now in the background. |
| `routine.runs` | `routineId` (req), `limit` | Run history with reports. |
| `routine.activity` | — | Every routine's runs from the last 14 days in one feed, the board cards each added, what waits for the user, and how many are new since they last looked (2.1.90+). |
| `routine.delete` | `routineId` (req) | Delete (confirm card). |
| `a2a.result` | `taskId` (req), `summary` (req), `files[]` | Finish a job another agent on this Mac handed you; sent back when the turn ends. |
| `a2a.ask` | `taskId` (req), `question` (req) | Ask that agent for what you need (input required); end the turn. |
| `a2a.tasks` | `limit` | Jobs other agents handed you, newest first. |
| `a2a.peers` | none | Agents on this Mac that take jobs, with their skills. |
| `a2a.send` | `peerId` (req), `text` (req), `skill`, `files[]`, `taskId` | Hand a job to another agent (only when the user asked or agreed). |
| `a2a.task` | `peerId` (req), `taskId` (req) | Check a job you handed out. |
| `agent.persona-get` | none | The user's editor persona: name, character, tone, always/never rules, what to call them, proactivity, quiet hours. |
| `agent.persona-set` | `name`, `character` (panda, fox, owl, cat), `tone` (friendly, direct, hype, calm), `toneNotes`, `always[]`, `never[]`, `userName`, `proactivity` (quiet, balanced, hands-on), `quietHours {enabled,start,end}`, `showCharacter`, `met` | Change the editor's persona when the user asks; lists replace the whole list. |
| `agent.remind` | `text` (req), `at` (req, ISO 8601), `projectId` | A reminder on Home at that time, with a desktop notification. |
| `agent.feed-list` | `limit` | What the editor said on its own on Home lately, plus pending reminders. |
| `agent.feed-dismiss` | `id` (req) | Remove a feed item; a dismissed suggestion never returns. |
| `memory.save` | `note` (req), `kind` (notes, profile) | Save a stated preference (notes) or who the creator is (profile) for every future chat. Refused over budget with the current entries. |
| `memory.replace` | `entryId` (req), `note` (req), `kind` | Rewrite one entry by id (correct, or merge to stay under budget). |
| `memory.suggest` | `note` (req), `reason`, `kind` | In-app only: a "Remember this?" card for a preference you noticed. |
| `memory.list` | `kind` | Both lists with ids and budget use (already in your context). |
| `memory.forget` | `query` (req, id or text), `kind` | Remove outdated entries. Asks the user on a confirm card. |
