# Shorts, clips from long videos, audio-only podcasts, live streaming

Read for clips from a long video, vertical Shorts from an export, audio-only podcasts, or going live.

## Clips from a long video (`clips.make`)

"Make clips / Shorts from this podcast / webinar / long video" with a FILE
(not an open project) → `clips.make --file=<path> [--length=short|medium|long]
[--format=9:16|1:1|16:9] [--captionTemplate=<id>|none] [--topic="<subject>"]`. One call does the whole
OpusClip-style job with no agent work: import, transcribe, title the video
from its transcript, find the strongest self-contained moments across the
WHOLE video (sentence-aligned, scored 0-100), and fork each into its own
project in that format with captions and face-following framing (whole
picture over a blur when there's no face), plus a preview still and video.
Defaults: 15-30 s clips, 9:16, Glow Stack.
The user names a subject ("only the parts about voter registration", "clips
on the pricing section") → pass it as `--topic`, a few words. Only moments
about it become clips (the local model judges meaning; with no model the
transcript must mention the topic's words), so expect fewer clips. When
nothing is about it, `clips.get` has `topicMatched:false` and the clips are
the strongest moments overall: tell the user and offer a run with other
words. App 2.1.52 and later (older apps reject the unknown arg).
Async: returns `{ clipSetId, jobId, transcription }`: `transcription.estimate`
is how long transcribing takes on this computer (tell the user; for a long
Whisper run `transcription.advice` names faster options, e.g. switching the
transcription engine to Parakeet with system.set-transcription-preferences).
Poll `clips.get --id` until status
`ready` (clips fill in best-first; a 6-min video takes about a minute; while
transcribing, `transcription.etaMs` is the time left). Then:
- show the user the titles + hook scores; `clips.export --id [--clipIds=[...]]`
  writes MP4s to Movies/PandaStudio Clips/<video>/ (async, job.wait); every
  export is recorded on the clip (`exports[]`), each with a `libraryEntryId`.
- publish a clip: export it first (`clips.export --clipIds=[id]`; job.wait
  gives `exported[].exportId`, also on the clip as `exports[].libraryEntryId`),
  then pass that id to `export.publish-youtube` (a Short; `--addShortsTag=true`)
  or `export.publish-social` (Instagram, TikTok…). The app's Publish button on a
  clip does the same in one click. Publishes without a confirmation card, like any export: do it when the user asked to publish.
- change every clip's captions: `clips.set-caption --id --captionTemplate=<id>|none`
  (finished clips are restyled in the background).
- to polish one clip, edit its `projectPath` with any project verb (recipe
  styles, zooms, B-roll), then export it with `clips.export --clipIds`.
- status `error`: `errorCode` says why (no_audio, no_speech, no_moments,
  unreadable, transcription_failed, speech_model_missing); tell the user the
  `error` text, fix the cause, then `clips.retry --id` (reuses the import and
  transcript, keeps finished clips).
- moments are picked by the AI the user connected for the agent (a
  subscription sign-in, an API key, or their Claude Code / Codex: `pickedWith:"agent"`, `aiModel` names it); the
  small local model only when none is connected or it doesn't answer
  (`pickedWith:"local"`). `usedModel:false` = neither answered, so moments
  came from the transcript alone; tell the user to connect their AI in
  Settings → AI sign-in (or download the local model in Settings → Titles
  model) for better picks and titles.
- every clip is checked to make sense to someone who hasn't seen the rest of
  the video. A moment that leans on something said earlier (opens on "this"
  without saying what, answers an earlier question) gets that earlier sentence
  stitched in front: `parts` lists what plays, in order, and `addedContext`
  counts the stitched sentences; the clip's project has the gaps cut.
  `standsAlone:false` = it may still need context (kept only because too few
  others passed): say so when you show it. Fillers and repeated takes inside
  each clip are cut too.
In chat apps that show MCP views (Claude, ChatGPT), `clips_get` / `clips_make`
also show the set as cards with Open, Export and Remove, following a running
set until it's ready. The user's clicks there arrive as context ("the user
exported ..."): don't redo them, and don't list every clip again in text.
`clips.list` / `clips.delete` manage sets (delete keeps the projects and
exports). To drop ONE clip the user doesn't want, `clips.remove-clip --id
--clipId` (its project goes to the Trash unless `--keepProject=true`; exports
stay; a retry won't make that moment again). The Home screen's Clips tab is
the same flow.

## Shorts: turning an exported video into vertical clips

Discover shots (`export.generate-shots`), fork one project per shot
(`project.fork-from-shot`), then edit it as a Short. No export yet? Pass the
project instead: `export.generate-shots --projectId=$ID`, then
`project.fork-from-shot --projectId=$ID --shotId=…`. Shots read the whole
video and are checked to stand alone: one that leans on an earlier line
comes back stitched (`parts`, `addedContext`), and the fork keeps the parts.
Read each shot's words before offering it; if one still needs context, fork
your own parts: `project.fork-from-shot --projectId=$ID
--sourceParts='[{"startMs":12000,"endMs":17500},{"startMs":301000,"endMs":338000}]'
--title=…` (source ms from transcript words, in the order said; the gaps are
cut). A fork of a podcast keeps each person's face tracking (the tiles stay
centred on the faces in 9:16); a participant the episode had no track for yet
is scanned over just the short's span, and the result's `faceTracking` says
what was copied / scanned / missing (missing: run
`project.center-camera-on-face` on the fork). Details:
[`reference/shorts.md`](shorts.md). "Convert this long video to a
Short" is this path, never `project.set-aspect-ratio` on the whole long
video (only a clip already under about 90 s goes vertical in place). Its
style comes from a recipe (`recipe.pick --id=<fork>`, see "Pick the style"
below): with no style named, a Short cut from a long-form video gets the
catalog's long-form-to-Short default, never a plain clean-up. The retention grammar behind the
recipes, for a custom style no recipe covers:
[`reference/shorts-styles.md`](shorts-styles.md) (9:16) and
[`reference/longform-styles.md`](longform-styles.md) (16:9).

9:16 layout by footage (detail in shorts.md):

| Footage | Verb |
|---|---|
| Camera-only, one person | `project.set-shorts-layout --layout=full\|camera-corner` |
| Screen recording (± camera) | `project.set-vertical-screen-layout --fill=follow\|fit --corner=…` |
| A PandaStudio podcast recording (each person on their own camera) | `project.follow-speaker` after the cuts: the frame follows whoever talks, both people during a quick back-and-forth; long turns alternate solo / both every 15-25 s and every layout change lands on a cut (`--vary=false` for one shot per turn) |
| A podcast segment with a graphic between the two people (news recap, "The Rewind") | `project.add-clip-transform-region --preset=podcast-three-column` + a `cardStack` element in its `centerPanel.zone` |
| Landscape with 2+ people (interview, podcast, talk show) | `project.auto-reframe` (tracked active-speaker camera; set 9:16 first) |
| Podcast / interview WIDE (both people in one shot) to 9:16 | `project.auto-reframe --split=true`: two-person shots become two stacked tiles, left person on top; then `caption.set-style --positionY=50` to put captions on the seam. `clips.make` does both automatically. |
| One stationary talking head, crop nudge | `project.set-focal-point` |

**Same shape, follow the speaker (16:9 in 16:9):** `project.auto-reframe` also works
when the footage already has the video's shape (a 16:9 wide of two hosts in a
16:9 video): it punches in on whoever is talking inside the frame and shows the
whole frame when it's unclear, with an occasional wide on long turns and a wide
for rapid back-and-forth. ASYNC (`{ jobId }` → `job.wait`); read each clip's
`framing`, `turns` and `warnings` in the result, and correct who is framed when
with `--clipId --turns='[{startMs,endMs,seat}]'` (seat 0 = leftmost, "right",
"wide"): see reference/shorts.md. It is the way to get face-tracked or
active-speaker zooms on the MAIN video; `project.center-camera-on-face` is only
for a separate camera card or podcast tiles. No speaker IDs needed.

Camera card ring / circle on a camera-only video: `project.set-style
--borderWidth --borderColor [--shape=circle]` (not `set-webcam-style`).
Camera looks flipped: `project.set-webcam-style --mirror=true`.

## Audio-only podcasts

An MP3 / WAV / M4A / AAC / FLAC / OGG file is an **audio-only project** (a
podcast episode with no video): `project.new --name --withMedia=episode.mp3`.
Speakers recorded apart (one file each, host first) are one multi-speaker clip,
synced by audio: `project.new --name --speakers=host.wav,guest.wav` (or
`project.add-podcast-clip` with audio files). Embedded cover art and title /
artist tags are picked up on import. `project.read` marks these clips
`audioOnly: true`. Audio and video don't mix in one project.

Everything sound-related works as on video: transcript editing, fillers,
silences, `audio.enhance`, `audio.clean`, music / SFX (`project.add-audio`),
mute regions and bleeps, clip volume. Picture-only verbs (zooms, crops,
layouts, background effects, auto-reframe) don't apply. The canvas is the
**audio stage**: cover art, a live waveform, the episode title and who is
speaking; `project.set-cover-art --image`, `project.set-episode-info
--show --title --episode`, `project.set-audio-stage --style=waveform|cover
--accent`. Captions (`caption.toggle`) draw under the waveform.

Default pipeline for an audio project ("edit my podcast"), in order:
1. `transcript.transcribe` (each speaker separately on a multi-speaker clip).
2. `transcript.remove-fillers`, then `transcript.find-issues` /
   `transcript.delete-words` for false starts and retakes (keep the last take).
3. `transcript.remove-silences`.
   **TTS / ElevenLabs narration** (generated speech that runs sentences
   together): skip remove-silences and run `transcript.space-out
   --preset=natural` right after transcribing instead. It tops up the gap after
   commas (0.15 s), sentences (0.42 s) and paragraph / speaker changes (0.7 s)
   with pauses filled with the take's own room tone, never shortening a gap
   (`--dryRun=true` first to tell the user "adds 34 pauses, +18.2 s";
   `relaxed` / `tight` for a slower or faster pace). One pause by hand:
   `transcript.insert-pause --afterWordId --ms=500`; undo with
   `project.remove-pause --afterWordId | --regionId | --all=true`.
   **Precise pause editing** (exact gaps, "only where it sounds clean"):
   `audio.probe --startMs --endMs --offset --limit` pages EVERY silence
   (`silenceCount` all, `silencesOmitted` left out, `nextOffset` until null);
   `audio.audition` LISTENS to spans before you touch them: `--spans='[{"startMs":155900,"endMs":156400}]'`
   (clip-source ms) or no spans = every detected silence in `--startMs..--endMs`,
   paged. Per span: `verdict` (digital-silence | room-tone | breath | click |
   speech | mixed), timed `events` (breaths, clicks, speech, with levels),
   `noiseFloorDb`, `quietCoreMs` (how much can go without touching anything
   audible), `startsInSpeech` / `endsInSpeech` (cutting there clips a word)
   and a `summary` line. Gate edits on it (e.g. shorten only `room-tone`
   spans, never below their breath; leave `startsInSpeech` edges alone), and
   audition the exported file afterwards with `--file=<export.wav>`.
   A pause replaces 1 ms of source at its anchor: the gap grows by `ms - 1`.
   MP3 / WAV / M4A exports are cut sample-accurately (a 243 ms pause is
   243 ms, never rounded to video frames) and keep the source's sample rate
   and channels by default; only an MP4 rounds audio cuts to its frames.
4. `audio.enhance --preset=podcast` (every speaker of the clip).
5. Cover art + episode info if the user has them (ask once).
6. `export.start --format=mp3` (CBR 192 kbps, podcast loudness -16 LUFS /
   -1 dBTP by default, ID3 tags, cover embedded). `--bitrate=128|320`,
   `--format=wav` (24-bit master) or `m4a`, `--channels=mono` with
   `--normalizeLoudness=spoken` (-19 LUFS) for spoken-word mono feeds.
   Sample rate and channels default to the recording's own (a 44.1 kHz mono
   narration stays 44.1 kHz mono; music or guests make it stereo);
   `--sampleRate=44100|48000|...` / `--channels=stereo|mono` override,
   `source` restores the default.

Video from an audio project: `export.start --audiogram=true
--aspectRatio=1:1|9:16|16:9` (cover art + waveform + captions; captions are
switched on when there is a transcript), `--rangeStartMs --rangeEndMs` (edited
ms) for a clip, or `--audiogram=cover --aspectRatio=16:9` for a plain
cover-art video for YouTube. Audiogram Shorts from AI-picked moments:
`export.generate-shots --projectId --render=true` (async job; one 9:16
audiogram per shot). Every audio and audiogram export counts as an export and
lands in My Exports.

## Live streaming a podcast

The podcast studio (`podcast.open-host`) streams live while every person
still records locally at full quality; the stream never touches the
recording. Order:
1. `podcast.live-destinations`; add with `podcast.add-destination
   --platform=youtube|twitch|facebook|linkedin|x|kick|relay|custom
   --streamKey [--serverUrl]`. YouTube and Twitch **sign-in is coming
   soon** (YouTube waits on Google's approval): use a stream key. The user
   copies YouTube's from YouTube Studio > Create > Go live > Stream (the
   server is filled in), Twitch's from Creator Dashboard > Settings > Stream
   (add `--twitchChannel` for its chat). While sign-in is off,
   `podcast.youtube-connect-live`, `-schedule`, `-upcoming`, `twitch-connect`
   and `--youtubeAccountId` fail with "coming soon, use a stream key";
   `podcast.youtube-live-accounts` / `twitch-accounts` return `signIn:false`.
   YouTube chat isn't read without sign-in. Stream keys are secrets: only
   take one the user gives you, never echo it.
2. `podcast.check-upload --destinations=N` before several destinations; on
   `insufficient` suggest fewer destinations or a relay (Restream/Castr).
3. `podcast.go-live --title [--description --privacy --quality=720p|1080p
   --destinations=id,id --record=true]`. Going live is public: confirm the
   title, privacy and destinations with the user first. Check
   `failedDestinations`, then `podcast.live-status` for each output's state.
4. During the show: `podcast.set-scene --scene=auto|solo|pair|grid|screen|pip|starting|brb|ending
   [--participants=host,guest]`, `podcast.set-stage --participant --stage=on|back
   [--upNext --muted]` (backstage guests and call-ins wait off air), `podcast.show-overlay
   --kind=lower-third|banner|ticker|comment|logo|countdown` /
   `podcast.hide-overlay`, `podcast.live-comments` then `show-overlay
   --kind=comment --commentId`, `podcast.play-media --which=intro|outro`.
   Callers (call-in link) wait backstage; `podcast.eject-caller` removes one.
   A screen share only goes on air when its owner is on stage.
   Black bars on the host's camera (a capture dongle's letterbox) or a
   too-wide shot: `podcast.set-camera-zoom --trimBars=true` (then `--zoom`
   to tighten); it works live and the edit gets the same crop. A mirrored
   or upside-down host camera: `podcast.set-camera-flip --horizontal=true`
   (mirror) / `--vertical=true` (upside down) / `--reset=true`; live, saved
   per camera, and the take's edit flips the host's track the same way.
   A messy or private room: `podcast.set-camera-background --participant=guest
   --mode=blur` (or `--mode=image --image=podcast-warm`; `all` for everyone; the
   host's own camera also takes `--image=/path/to/picture.jpg`), before or during the show. Their file keeps the room, so it can be changed
   after the take: `project.set-speaker-background --id=$ID
   --participant=guest --mode=none|blur|image`.
   What was on air while recording (lower thirds, banners, the ticker,
   comments shown, the intro / outro) lands on the episode's timeline with
   the take: native lowerThird / chip / ticker elements (origin
   `podcast-live`) and the intro / outro as a full-frame video overlay with
   its sound, at the moments they were shown. Edit or remove them like any
   other element; don't add them again.
   `live-status` separates `state` (the destination accepts our stream) from
   `audience` (YouTube says viewers see it); report both honestly.
   A YouTube destination saved with a stream key (no connected account)
   reports `startInYouTubeStudio: true`: YouTube only shows a preview until
   the user presses Go live in YouTube Studio's Live Control Room (or has
   Auto-start on). Tell them to do that; never say viewers can see it.
   The app ends a show that reaches nobody (the studio stopped sending
   video or sound, every destination failed or got nothing, YouTube stopped
   receiving it): `live-status` then shows `state:"ended"` with
   `endedReason`; tell the user that reason, don't report it as live.
5. `podcast.stop-live` returns `programPath` (the composited stream as MP4):
   `clips.make --file=<programPath>` makes Shorts from it. Then
   `podcast.stop-recording` and `podcast.open-in-editor` for the per-person
   edit as usual.
6. A take saves itself: from `podcast.stop-recording` on, its tracks go into
   the episode project as they land (the desktop's once finalized, each
   guest's when the upload finishes), even if the studio is left or closed
   (it finishes receiving in the background). `stop-recording` returns
   `savedTo`; `open-in-editor` only opens it. Recordings of an older take
   that never reached their episode: `podcast.found-recordings`, then (after
   the user agrees: they're matched by time) `podcast.add-found-recordings
   --path --key`, then check the sync.
7. A guest whose own recording never reached the host (the start never got
   to their browser, the upload died): the take still saves, says who is
   missing, and the edit shows them from the studio's safety copy (what the
   host's computer received of them, lower quality) when there is one.
   `podcast.missing-tracks --path` lists them (kind `missing` / `safety`,
   with `takeId` + `personId`). Their file is usually still in their
   browser: they reopen their invite link while the studio is open (it
   lands by itself), or download it and send it; then
   `podcast.add-track-file --takeId --personId --file` puts it in their
   place (replacing the safety copy in the same tile, edits kept).

### In the call: mute, camera, devices, screen share

Everyone (host and guests) has Mute, Camera, Share screen, Devices
(microphone, camera, speaker) and Leave; Cmd/Ctrl+D toggles the mic and
Cmd/Ctrl+E the camera. Switching a device never cuts the call or anyone's
recording. Mute = silence in the call and that person's recording; camera off
= no video in the call (their tile shows their name) while their recording
keeps black frames, so every track stays continuous for the edit.
`podcast.status` shows the host's `micMuted` / `cameraOff` / `devices` and each
guest's `micMuted`, `cameraOff` and `sharing`; tell the host when a guest is
muted rather than assuming audio trouble. Anyone can share their screen any
time they're connected (one at a time); everyone sees it as the main view
labelled with the sharer's name. `podcast.start-screen-share` shares the
host's.

### Roles and stage: a producer runs the show

Two separate things per person. Role = what they can do (producer, host,
guest, caller). Stage = whether the audience gets them: only ON-STAGE people
are in the stream, the recording and the edit. Backstage people can watch the
show (guests by default, callers only when queued), and a producer can talk
privately into their ear (talkback, never on air or recorded).

- The desktop either hosts (default: its operator is the host, on camera) or
  produces: `podcast.set-mode --mode=producing` (not while recording; also
  `podcast.schedule --mode=producing --host={name,email}`). The producer
  stays backstage and is never recorded unless they step on stage. The show's
  host joins by the host link: `podcast.invite --sessionCode --as=host`.
  A second producer can watch from a browser: `podcast.invite --as=producer`
  (talks privately, approves the AI producer's cards, drops markers; never on
  stage, never recorded; at most 2).
- Ids: `host` is always the show's host (desktop or host link), `producer`
  the desktop when producing, `cohost` someone on the host link while the
  desktop hosts, `guest`/`guest-2`/`guest-3`, `caller-N`, `producer-web-N`.
- `podcast.set-stage --participant --stage=on|back [--upNext --muted]` works
  before the show, while recording and while live. Producing: the host link
  lands on stage, guests and callers backstage; the producer brings them on.
- `podcast.talkback --to=host|guest-2|stage [--active=false]`: the desktop's
  mic reaches only them until stopped. `podcast.cue-host --text="Wrap up in
  2"` puts a card on the host's page. `podcast.host-control --on` gives the
  host Record, stage and next segment on their page (graphics and going live
  stay with the producer).
- Recording follows the stage: `podcast.start-recording` records everyone on
  stage now and everyone else from their first time on stage; backstage
  stretches are recorded as silence. `podcast.status` → `people[]` (role,
  stage, upNext, talkingPrivately, recording) and, while recording,
  `takeStage` (who was on stage when). The edit gets layout sections for
  stretches where not everyone recorded was on stage (solo / pair / grid /
  screen share with the on-stage people), plus `podcast.stage` in the project.
- Moving someone on stage is an approve-tier action for agents and the AI
  producer: the host or producer confirms it in the studio (`waitSec`).

### Shows (agencies: a series per client)

A workspace is the client (brand kit, accounts, social channels); a show is
one of its series. `show.list`; `show.create --name [--mode=producing
--host={name,email} --hostControl --recipeId --rundownTemplate={…}
--destinationIds=[…] --delivery={…}]`; `show.update --id …`; `show.delete
--id` (ask first; episodes stay). `podcast.schedule --showId` makes an episode
that starts from the show's defaults. `show.set-delivery --id
--delivery={folder, rawFiles, edit, audioMaster, shorts, youtube:{accountId,
privacy}}`: raw files (each person's own recording, named by who they are, the
live program and a delivery.json) are copied to <folder>/<show>/<episode>/raw
as soon as an episode is recorded; the edit, MP3, Shorts and upload run as a
"Deliver <show>" routine on podcast.ended, which you propose and the user
turns on (from the user's own Show dialog it's on at once).

### Planning episodes (schedule, guests, invite)

An episode is a podcast project with its own join link from the day it's
planned. Home > Podcasts lists the upcoming ones.
- `podcast.schedule --title="…" --date=2026-11-03 --time=18:30
  --timeZone=Europe/London [--durationMin=60 --guests=[{name,email,role,bio}]
  --topic --notes --draftRundown=true]` makes one (or `--noDate=true`;
  `--scheduledAt=<ISO>` also works). Pass `--sessionCode` (or `--path`/`--id`)
  to change one: reschedule, guests (the list is replaced), topic, notes,
  `--streamTitle` (the YouTube title when it should differ from the episode
  title; empty = follow it). `--draftRundown` has the producer draft the run
  of show from topic, notes and guests; the studio picks it up.
- `--guestBrief="…"` (max 1200 chars) is a note GUESTS read: their join page
  shows it under the episode title, and again while they wait backstage.
  `--notes` stay private to the host. A show's `--guestBrief`
  (`show.create` / `show.update`) is the note each new episode starts with.
  Empty clears. Use it for "join 10 minutes early, headphones on, we start
  with your book"; never put the run of show's private notes in it.
- `podcast.list-upcoming` (soonest first, undated last, with `displayStatus`
  scheduled / prepared / live and `missed`); `podcast.get-episode
  --sessionCode` for one, with `joinLink` / `callInLink`.
- `podcast.invite --sessionCode [--as=guest|host|producer --out=/abs/path/invite.ics]`:
  the link, invite text and a calendar invite (.ics, needs a date). Give these
  to the user; don't email guests unless they ask you to.
- Prepare or start it: `podcast.open-host --sessionCode --projectPath=<path>`.
  The episode title is the project name (`project.rename`); delete with
  `project.delete` after the user confirms.

### Producing the show (the AI producer)

The studio has a producer: your chat there is bound to the podcast project
and every turn carries a "Podcast studio" block (who's on, live/recording,
segment and time left, what was just said, best audience questions, health,
cards waiting for the host). Act through these verbs:
- Before the show: `podcast.draft-rundown --brief="…" [--minutes=45
  --guests=[{name,title,bio,socials}] --questions='["...","..."]']` drafts segments, questions, guest lower
  thirds and a YouTube title/description/thumbnail idea. When the host pastes
  their own interview questions ("prep the studio with these questions"), pass
  them as `--questions`: every one lands in a segment word for word (so it's on
  the prompter card) with a lower third summarising it, ready to show with
  `podcast.show-overlay` during the show. Or write it with
  `podcast.set-rundown --rundown={title, segments:[{id?,title,plannedMin,notes,questions}], guests:[…]}`.
  `podcast.get-rundown` reads it with the running segment and time left.
- Following the show: `podcast.events --since=<cursor> [--types=comment,transcript,health…]
  --waitSec=30` long-polls one event stream (comments, studio chat, speaker,
  transcript lines, segment changes, health: outputs down/up, low bitrate,
  dropped frames, a guest's connection, low disk; joins/leaves, scenes,
  markers, approvals). Keep the returned cursor. `podcast.transcript
  [--lastMinutes=5 --speaker=guest]` is the live transcript (local, every
  participant). `podcast.producer-status` has the summary, follow-ups,
  grouped audience questions and flagged comments; `podcast.producer-refresh`
  re-runs that analysis now.
- Directing: `podcast.segment --next` (or `--id`), `podcast.add-marker
  --kind=chapter|clip --title [--agoSec=30]`, plus the scene/overlay verbs above.
- Autonomy is the host's (`podcast.set-autonomy --mode=off|suggest|auto`;
  never change it unasked). It applies to YOU: in suggest (the default) any
  on-air change returns `status: pending-approval` with an `approvalId` and
  waits `--waitSec` (default 45) for the host's click; in auto, markers,
  chapters, lower thirds and layouts run at once. A comment on screen, a
  caller on stage and the intro/outro always take a click; go live, stop
  live, `podcast.stop-recording` (ending the show) and `eject-caller` always
  need the host's confirmation. Say "I've asked for it in the studio" for a
  pending one, check `podcast.approvals`, and never retry a rejected action.
- After the show the podcast project carries `podcast.show`: the live
  transcript (a draft from call audio; the editor transcribes the
  full-quality recordings), chapters, clip markers, the push-to-talk command
  windows (silent in the recording), and, once drafted, show notes and clip
  suggestions (ms on the recording's clock = the podcast clip's source time).
  Use them for `llm.generate-timestamps`, titles and Shorts.
