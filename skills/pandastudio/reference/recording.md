# Recording the screen yourself (agent-driven, v1.86+)

You can START and STOP a high-quality screen recording directly — no UI, no
user in the loop. This is the full-quality alternative to a browser's built-in
capture: drive a web app (or anything on screen) yourself, record it into
PandaStudio, then edit and export. macOS/Windows only.

```bash
# 1. (optional) see what you can target — displays + windows
pandastudio recording.list-sources --json
#   → { displays:[{id:"screen:1:0",name:"…",primary:true}], windows:[{id:"window:123:0",name:"Google Chrome — …"}] }

# 2. start (defaults to the primary display; pass --source to pick a window/display)
pandastudio recording.start --json                          # whole primary display
pandastudio recording.start --source="window:123:0" --json  # just that Chrome window
#   → { recordingId, screenPath, freeDiskMb, lowDisk, diskWarning? }

# 3. …now do the thing you want to capture (click through the app, etc.)…

# 4. stop — finalizes the MP4 AND creates an editable project by default
pandastudio recording.stop --name="ACME tutorial" --json
#   → { screenPath, durationMs, projectId, projectPath, projectCreated:true }
```

Then edit the returned project like any other: `transcript.transcribe` →
`transcript.remove-fillers` → `project.add-zoom` on the key clicks →
`media.generate-narration` for a voiceover (`project.add-audio`) → `export.start`.

Notes:
- **Permission:** screen capture needs the one-time OS Screen Recording grant.
  It is already granted for anyone who has ever recorded in the app, so this
  runs with zero interaction. On a brand-new install that never recorded, the
  first `recording.start` returns a clear "grant Screen Recording and retry"
  error instead of hanging — surface that to the user; you cannot grant it for
  them.
- **One at a time.** `recording.start` fails (`details.code:
  "recording_in_progress"`) if a recording is already active; the error and
  `details.activeRecording` say its source, when it started and whether its
  screen is still being captured. `recording.unfinished` shows the same as
  `inProgress`. `capturing: false` (the recorded window was closed, the
  recorder crashed, the disk filled): nothing is being recorded, so
  `recording.stop --createProject=false` saves what it captured and loses
  nothing, then start again. `capturing: true`: it may be another chat's or
  the user's take, so ask before stopping it.
- **Recorded window closed (Windows):** the screen video ends there; the
  recording stays open until `recording.stop`, and its result `health` carries
  `capture-source-closed`.
- **No mic on this path.** Only screen (and optional `--systemAudio=true`).
  Record clean, then add narration with `media.generate-narration`.
- **Low disk:** if `recording.start` returns `lowDisk: true` (under 30 GB free
  on macOS, 10 GB on Windows), tell the user its `diskWarning` BEFORE a long
  capture. On a tight disk macOS clears space in the background, and that can
  stop the screen capture partway through while camera and mic keep going;
  running out of space part-way through loses the take.
- **Encoder can't start (some Windows laptops with two graphics cards):**
  `recording.start` fails with a message saying the screen video encoder
  couldn't start. There is no fallback on this path; ask the user to record
  from the PandaStudio app itself, which can switch to standard screen capture.
- `recording.pause` / `recording.resume` pause the take: the agent's own
  recording, else the one the user is making in the recorder (ask first). The
  pause is left out of the video, and the cursor, clicks and keys with it.
- `recording.stop --createProject=false` just finalizes the MP4 and returns
  `screenPath` if you want to compose `project.new --withMedia=…` yourself.
- `recording.stop` results can carry a `warnings` array (capture-helper
  problems such as a stalled video feed padded with the last frame). Surface
  them to the user.
- `recording.stop` results can also carry a `health` array: `low-disk` (under
  2 GB free during the take), `disk-critical` (under 0.5 GB: the capture
  stopped and saved itself early, so the recording is shorter than you drove
  it), `capture-stopped-by-system`, `capture-source-closed` (Windows: the
  recorded window was closed, so the screen ends there). Tell the user.
- **Crash-safe.** Recordings are written so a crash, force-quit or power loss
  keeps what was captured (everything up to the last ~2 s on macOS, ~30 s on
  Windows). Find them and rebuild them into a normal recording + project:

  ```bash
  pandastudio recording.unfinished --json
  #   → { recordings:[{ recordingId, bytes, hasScreen, hasWebcam, hasMic, screenBackend, via, health }],
  #       inProgress: { recordingId, source, startedAt, elapsedMs, capturing, captureEnded? } | null }
  pandastudio recording.recover --recordingId=1791125062160 --json
  #   → { screenPath, webcamPath?, durationMs, projectId, projectPath, warnings? }
  ```

  Recovery lines the mic and camera up with the screen from the start times
  recorded during the take. A Windows screen part the recorder never finished
  (frames written, no index, e.g. it was stopped while still saving) is
  rebuilt from its frames instead of dropped; the result then carries a
  warning that the timing inside that stretch is approximate: tell the user
  to check the screen lines up with the voice there. On Windows,
  `recording.stop` waits as long as the recorder keeps saving (a busy 4K take
  can take a while) and only gives up when it stops making progress; when it
  gives up it rebuilds the take the same way and says so in `warnings`.
  An unfinished recording's `health` can include
  `stream-stalled`: the camera or mic stopped reaching the disk part-way (the
  recorder bar froze or its recorder failed), so that track is shorter than
  the screen; `disk-slow`: the disk kept the camera or mic data waiting to be
  written (nothing lost, but the disk is struggling). Tell the user which track and from when. `screenBackend: "legacy"` entries come from older
  builds; the user recovers those from the home screen.
- **Countdown:** `recording.start --countdownSeconds=3` shows a 3-2-1 overlay
  (0-10 s, default 0) before capture starts. Use it when the USER is about to
  present or act on screen, not when you drive the capture yourself. The
  overlay is excluded from the recording. If the user presses Esc, the call
  fails with `code: countdown_cancelled` and nothing is recorded: ask before
  retrying.
- **HUD countdown preference:** recordings the user starts from the recording
  bar count down first (timer button: Off / 3s / 5s / 10s, default 3s; Esc or
  the record button cancels). Read or change it with `recording.get-countdown`
  / `recording.set-countdown --seconds=5` when the user asks.
- **Clean desktop:** full-screen recordings hide the desktop icons by default
  (macOS: Finder's desktop is switched off and Finder relaunches before the
  countdown; Windows: the shell's Show desktop icons toggle). They always come
  back: on stop, a cancelled or failed start, a crash (a watchdog process) or
  quit, and at the next launch if all else failed. Window recordings are left
  alone. `recording.start --cleanDesktop=false` skips it for one take;
  `recording.get-clean-desktop` / `recording.set-clean-desktop --enabled=false`
  read or change the setting (the desktop button on the recording bar). The app
  can't switch on Do Not Disturb (no public API); `recording.start` returns a
  `tip` asking the user to, so pass it on before they present.
- **Names:** once a recording is transcribed, the AI the user connected gives it
  a short name from what was said, in place of "Recording <date>" (with the
  editor closed too; never a name someone typed, once per project, the files
  keep theirs). It can land a few seconds after the transcription, so find the
  project by id, not by name. `recording.get-auto-name` /
  `recording.set-auto-name --enabled=false` read or change it; name one project
  yourself with `project.rename`.
- **Window size and Center on screen (window sources):**
  `recording.resize-window --source=window:N:0 --size=16:9` resizes the window
  before a take: a ratio (16:9, 16:10, 4:3, 1:1, 9:16, 21:9) keeps its area in
  the new shape; a resolution (720p, 1080p, 1440p, 4K) makes the recording
  exactly that many pixels (on a 2x display 1080p is a 960 x 540 point window)
  and fails when the display is too small. `recording.start --windowSize=…`
  does the same as part of the start. `--centerWindow=true` moves the window to
  the middle of its display before the countdown and puts it back on stop, a
  failed or cancelled start, a crash or quit; without it the user's setting
  applies (`recording.get-window-options` / `recording.set-center-window`, off
  by default; the switch in the source picker's Windows tab). macOS needs
  Accessibility access to move other apps' windows: the error says how to grant
  it; pass it on rather than retrying. The result has `windowCentered` and
  `windowPixels`.
- **Camera filter:** `recording.set-camera-filter --look=warm|cool|natural|vivid|soft|studio|film|bw
  [--intensity=0..1] [--smooth=0..1] [--reset=true]` sets the filter the
  camera preview shows live (the wand button on the preview does the same);
  `recording.get-camera-filter` reads it with the list of looks. The recorded
  files stay unfiltered: the recording's clip starts with the filter on its
  camera layer, editable after with `project.set-camera-filter`. The recorder's
  camera pill (Filter menu + Touch up) and the preview's wand both edit it, and
  it is also the podcast host's camera filter (see `podcast.status`).
- **Mic check (recorder HUD only):** a take started with the mic off, unplugged
  or missing asks first (Record without microphone / Use default microphone /
  Cancel, with Don't ask again; Settings > Recording turns it back on).
  `recording.start` never records a mic, so it never asks.

## Record an area (source changes, available with the matching app build)

The app source picker offers **Area**: choose a display, drag a box, move it or
resize its corners, and press Enter or Record. Esc cancels. Aspect choices are
Free, 16:9, 9:16, 1:1 and 4:3. Pixel-size presets lock the box size while allowing
movement. The last box is remembered per display. Edges snap to other windows,
the display and the menu bar / Dock / taskbar (hold Cmd or Ctrl to stop
snapping); a click without a drag fits the window under the cursor; arrow keys
nudge (Shift: 10 points); Fill takes the largest box of the aspect inside the
menu bar and Dock; Reset goes back to the middle half. A thin, capture-excluded
border marks the area during recording, including pauses.

`recording.list-sources` returns each display's `displayId`, `bounds` (global
points), and `scaleFactor`. `area` uses **display-local points**, so x/y start at
0 on that display, even when its global origin is negative. Minimum 32 x 32
points. Rectangles are clamped to the display, scaled for Retina/DPI, and rounded
inward to even pixel dimensions for H.264. The start result reports the effective
`area` and `pixelSize`. Areas cannot target window sources.

```bash
pandastudio recording.list-sources --json
pandastudio recording.start --area='{"displayId":1,"x":100,"y":80,"width":640,"height":360}' --aspectRatio=16:9 --json
# Or fit a portrait area on the chosen display:
pandastudio recording.start --source=screen:1:0 --aspectRatio=9:16 --json
pandastudio recording.stop --name="Area demo" --json
```

macOS crops through ScreenCaptureKit sourceRect; Windows crops the native frame
before encoding. The file itself is the selected area, so crash recovery and
pause/resume keep the same framing. New area projects use the source's native
aspect with zero padding; cursor positions are relative to the area and clicks
outside it are ignored. Native capture must be available for area recording;
an encoder/permission failure returns an error instead of recording the full
screen. Existing whole-screen browser fallback is unchanged.


## Browser demos (`recording.browser-*`, PandaStudio 2.1.78+)

The agent's own offscreen browser, recorded: see the SKILL.md section
"Product demos with nobody at the mouse" for the workflow. Details:

- The demo browser is Chromium in its own session (`persist:browser-demo`),
  apart from the user's browsers. `recording.browser-sign-in` opens a visible
  window on that session for the user; `recording.browser-sign-out` clears it.
- Input is real (DevTools protocol mouse, wheel and key events), so hover
  styles, focus rings, client validation and keyboard handlers run. Native
  `<select>` popups can't be drawn offscreen: `select` sets the choice and the
  page sees input/change events. Custom dropdowns: `click` them, then `click`
  the option.
- The video has no system cursor; the editor draws it from the sidecar
  (`<video>.cursor.json`, the same format as screen recordings) and places
  auto-zooms on the clicks when the project first opens.
- A page that keeps loading forever is waited on for 15 s per navigation,
  then the demo goes on. `wait --for=<text>` is the reliable way to wait for
  a screen.
- Refused: http(s) only; URLs with credentials; typing into password,
  one-time-code and payment card fields.

## Keystrokes (2.1.94+)

`recording.start --keystrokes=true` records the shortcuts pressed (chords and
special keys) into the take's cursor telemetry (`<video>.cursor.json`,
version 3: `keys: [{ t, key, modifiers }]`, `keysPlatform`). Default: the
user's "Show keystrokes" setting (off). `--keystrokeTyping=true` also keeps
plain typing; only when the user asked. The editor shows them as keystroke
elements (`project.keystrokes`, `project.set-keystrokes`). Needs the same
Accessibility / Input Monitoring access as click capture; without it the take
records normally with no keys.

## Zoom and cursor motion (2.1.100+)

Screen recordings play their zooms on one spring camera by default
(`project.set-motion --cameraFeel=focused`): each zoom starts early so it has
arrived when its range begins, zooms less than 1.5 s apart hold and pan across
instead of dipping out, and cursor-follow zooms move only when the cursor nears
the edge. Pick `smooth` for creative or showcase videos, `rapid` for fast
demos, `classic` only when the user wants the old fixed curves. A zoom with its
own `rampMs` / easing / `release: "cut"` still plays exactly as set.

The drawn cursor gets the same treatment (`--cursorFeel`, default `medium`),
plus polish that is on by default: it stops 1 s before the end (the move to
Stop recording never shows), holds still through small hand shakes, and leans
slightly into sideways moves. For a looping video or GIF add
`--cursorLoopMs=1500` so the cursor glides back to its start. Cursor
positions are recorded about 60 times a second (older recordings: 10), so
curved moves keep their shape.

## Control decks

A user with a key deck (Cooler Master MasterHUB with HubDeck, or any deck app
that can call an address) gets PandaStudio's keys by itself: record, pause,
the podcast studio (mic, camera, scenes, Go live, markers) and the editor's
shortcuts. Settings > Control deck turns it on or off and has the address to
add by hand. There is no verb for it; don't ask for or repeat the address, it
works like a password.
