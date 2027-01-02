# Verb index

Every verb by area, one line each (commands.md has the full arguments).

## Verb index

Every verb, by family (`<family>.<verb>`; aliases in brackets). Arg schemas:
`pandastudio commands --json` or [`reference/commands.md`](commands.md).

- **system** — status, list, ping, echo, get-transcription-language,
  set-transcription-language, is-whisper-model-downloaded, download-whisper-model,
  get-transcription-provider, set-transcription-provider, set-transcription-preferences, get-narration-engine,
  set-narration-engine, download-kokoro-model, is-kokoro-model-downloaded,
  preview-proxy-status, get-preview-proxy-mode, set-preview-proxy-mode,
  get-projects-location, set-projects-location, move-projects-to-location,
  set-copy-imported-media, set-keep-recent-downloaded
  (projects-and-transcription.md, media-generation.md)
- **graphics** — save, list, rename, remove; add one with project.add-graphic (motion-elements.md)
- **skill** — read
- **drawing** — start, save, draw, look, render, get (drawn-stories.md; look paper: paper-films.md)
- **sketch** — starters, character, list, options, script, render, say (sketches.md)
- **workspace** — list, current, switch, create, rename, delete, contents,
  get-brand, set-brand, capture-brand, get-project-defaults,
  set-project-defaults (projects-and-transcription.md)
- **podcast**, live host — open-host, status, start-recording, stop-recording,
  start-screen-share, stop-screen-share, set-mic, set-camera, set-camera-zoom, set-camera-flip,
  set-camera-background, open-in-editor, found-recordings,
  add-found-recordings, missing-tracks, add-track-file (commands.md)
- **podcast**, live streaming — live-destinations, add-destination,
  remove-destination, check-upload, go-live, stop-live, live-status, set-scene,
  set-stage, show-overlay, hide-overlay, live-comments, play-media, stop-media,
  send-studio-chat, studio-chat, set-live-look, eject-caller, retry-output,
  reply-comment, youtube-live-accounts, youtube-connect-live, youtube-upcoming,
  youtube-schedule, twitch-accounts, twitch-connect, twitch-disconnect
  ("Live streaming a podcast" above; commands.md)
- **project**, lifecycle — list, locate, current, read, show, new, open, save,
  duplicate, rename, set-folder, delete, fork-from-shot, batch, apply-edit-plan,
  media-status, relink, sync-status, download-cloud-files, keep-downloaded,
  resolve-conflict, package, import-package, create-sample,
  clear-edits
- **project**, clips and layout — add-clip, add-teaser, copy-range, move-range,
  delete-range, move-clip, split-clip, remove-clip,
  set-clip-duration, set-clip-kind, set-clip-webcam, set-clip-layout,
  set-clip-style, set-aspect-ratio, set-crop, set-screen-transform,
  set-backdrop, set-style, set-wallpaper, set-focal-point, auto-reframe,
  stabilize-clip, stabilization-status,
  set-shorts-layout, set-vertical-screen-layout, set-webcam-layout,
  set-webcam-style, set-webcam-offset, center-camera-on-face, detect-face,
  add-clip-transform-region, add-podcast-clip, auto-sync-podcast, follow-speaker,
  set-podcast-divider,
  set-participant-offset, set-podcast-source-crop, list-podcast-screen-shares
  (visual-edits.md, shorts.md, motion-templates.md)
- **project**, regions — add-trim, close-gap, tidy-cuts, set-overlay-lane, add-zoom, add-speed, add-speed-ramp,
  add-freeze-frame, add-reverse, add-annotation (text / figure / callout), add-emoji, add-fx,
  add-transition, add-motion-graphic, add-designed-segment, add-lower-third,
  add-spotlight, update-spotlight, remove-spotlight, add-background-effect,
  add-caption-region [hide-captions], remove-caption-region [show-captions],
  add-mute-region, remove-mute-region, add-original-voice, remove-original-voice,
  add-bleep, update-bleep, remove-bleep,
  update-region, remove-region, clear-regions,
  duplicate-region, add-graphic, set-region-sound, set-graphic-sound, update-motion-graphic,
  set-overlay-crop, set-overlay-flip, set-overlay-backdrop-blur, set-overlay-chroma-key, remove-overlay-background,
  set-clip-chroma-key (visual-edits.md, fx-transitions.md, motion-templates.md)
- **project**, native motion and looks (2.0) — add-motion, set-keyframes,
  add-keyframe, remove-keyframe, convert-to-keyframes, set-animation, set-behaviors, pin-to-motion,
  set-overlay-mask, track-focus-face, add-adjustment, update-adjustment,
  set-clip-grade, analyse-color, auto-color, match-color, set-clip-color, set-clip-lut, add-3d-captions (native-motion.md,
  audio-color-music.md, 3d-captions.md)
- **project**, audio — add-audio, add-sound-cues, remove-audio, set-clip-volume,
  set-audio-ducking, set-volume-keyframes, add-volume-keyframe,
  remove-volume-keyframe (audio-color-music.md)
- **project**, check and export settings — render-frame, render-sheet,
  set-export-settings (visual-edits.md)
- **transcript** — import, transcribe, detect-language, get, search, remove-fillers, remove-silences,
  find-issues, edit-for-clarity, apply-clarity, delete-words, restore-words,
  find-replace, insert-words (transcript-editing.md)
- **timeline** — source-to-edited, edited-to-source
- **share** — status, create, resume, cancel, list, update, renew, delete,
  comments, reply, resolve-comment, delete-comment (hosted share links with
  viewer comments; see "Share links")
- **review** — list, resolve, add, update, delete (pins the user put on the
  preview; "Review items" below, commands.md)
- **caption** — toggle, set-template, set-style, set-punctuation, move (captions-metadata.md)
- **audio** — enhance (aliases: clean, reset-clean), even-out-levels, probe, normalize (audio-color-music.md)
- **motion** — list, generate, render-html, screenshot, check, concat, verify-frames,
  themes, list-storyboards, generate-storyboard, catalog [catalog-search],
  catalog-item, craft, render-film (motion-templates.md, custom-html.md,
  launch-video.md)
- **project (timing to speech)** — inspect-footage (flat / green backdrop /
  rotation checks), speech-map (stressed words → cues),
  compose-soundtrack (score the edit from its own timeline), style-edit (the
  whole pass in a house style) (speech-timing.md, motion-elements.md)
- **project**, native motion elements — add-motion-element,
  add-motion-elements, update-motion-element, remove-motion-element,
  list-motion-elements (motion-elements.md)
- **media** — import, generate-image, remove-background, image-to-video, generate-narration,
  compose-soundtrack (soundtrack.md), generate-music, generate-sound-effect,
  generate-presenter, generate-video (media-generation.md)
- **cast** — list, create, from-video, update, remove; **story** — get,
  add-shots, update-shot, remove-shots, estimate, generate, new-take, fix-line,
  select-take (generated video of real people: graphics-and-media.md "Stories
  with your Cast", 2.1.107+)
- **asset** — list-music, list-sounds, list-fx, list-luts, list-transitions,
  list-emoji, list-fonts, import-font, resolve
- **clips** — make, list, get, export, retry, set-caption, delete (long video → clips)
- **ideas** — research, list, get, cancel, delete, channel, similar, video, transcript, keywords, demand, competitors, track, scan (YouTube outliers → what to film next)
- **llm** — generate-title, generate-description, generate-timestamps,
  generate-caption, infer, status (captions-metadata.md)
- **export** — start, verify [check], list, get, update, delete, set-details,
  generate-shots, generate-thumbnail, edit-thumbnail, set-thumbnail,
  revert-thumbnail, clear-thumbnail, publish-youtube, list-youtube,
  update-youtube, update-youtube-thumbnail, publish-social, publish-instagram
  (publishing.md, shorts.md, captions-metadata.md)
- **youtube** — connect, disconnect, is-configured, list-accounts,
  list-channels; **social** — channels, connect, connect-status, disconnect,
  post-status; **instagram** (older aliases of social) — connect, disconnect,
  status, account (publishing.md)
- **recipe** — list, pick, get, render, apply-style, save, export, import, delete,
  prepare-reference (recipes.md)
- **reference** — check-link, gallery, prepare, analyze, render, compare, score,
  attach, get, list, delete (recipes.md)
- **memory** — save, list, forget
- **skill** — read (the playbook, or `--skill` for one of the user's own), list, add, update, remove
- **recording** — list-sources, start, pause, resume, stop, get-countdown, set-countdown, get-auto-name, set-auto-name
  (recording.md)
- **connector** — list, tools, call (connectors.md)
- **preview** — show, seek, hide, list; **window** — editor, home, exports,
  preview, focus, list
- **matte** — status, bake, export-cutout (person cutout as a transparent file)
- **job** — wait, get, list, cancel
- **agent** — session-list, session-stop
