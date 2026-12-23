# Recording: the user's own take, the screen, keystrokes, browser demos

Read before recording the screen, opening the recorder for the user, showing shortcuts, or recording a product demo.

## The user records themselves, with your script (`recording.open-recorder`, 2.1.47+)

You wrote a script and the user should now record it on camera (from any
client: Claude, ChatGPT, Hermes, OpenClaw, the CLI): call
`recording.open-recorder --script="<plain text they will read>" --mode=camera|screen|both --orientation=landscape|portrait`.
Decide the format yourself from the plan: camera (solo talking head), screen
(screen only) or both (screen with their camera bubble), and portrait for
Shorts / Reels / TikTok, landscape for YouTube or a course. Orientation sets the
camera shape for a camera take; a screen take is recorded as the screen is and
made vertical while editing (project.set-aspect-ratio 9:16).
It opens PandaStudio's recorder bar with the script in the teleprompter (it
scrolls as they record, can follow their voice, and never shows in the video).
Then tell them to press Record in the bar at the bottom of the screen. You
never start their camera or microphone yourself. When they stop, the take opens
in the editor as a new project: `project.current` gives its id, then edit as
usual. Keep the script to what they'll say out loud (no headings, markdown or
stage directions); about 150 words is a minute on camera (the result's
`readSeconds`). In chat apps that show MCP views it comes with a recorder card
(edit the script, reopen the recorder, "I've recorded it").

### The teleprompter: voice, phones, bad takes (`recording.teleprompter`)

`recording.teleprompter` with no args returns its state. It takes
`--script`, `--speed` (1 = about 140 words a minute), `--fontSize`, and
`--action=show|hide|play|pause|top|back|next|listen|stop-listening|connect|disconnect`.

- **Phone or tablet as a second screen.** `--action=connect` returns
  `phoneLink`: the user opens it on the phone (same Wi-Fi), or presses the phone
  button in the teleprompter and scans the code. Both screens show the same
  script at the same place; either one controls both. Text size is per screen.
  The link opens the script to anyone on that network, so give it only to the user.
- **Following the voice.** `--action=listen` turns on the user's microphone, so
  only when they ask. Runs on their computer; each language is a one-time
  download (about 40 MB) they accept in the teleprompter. Commands, in English
  whatever the script's language: "Prompter, back", "back one paragraph",
  "next", "top", "pause", "resume", "faster", "bigger". A language with no model
  (Tamil, for example) scrolls while they talk and waits when they stop.
- **Bad takes.** Going back while recording marks the attempt they gave up on.
  `transcript.find-issues` returns it as `prompter-retake` and a command said
  out loud as `prompter-command`: cut the `severity: "high"` ones with
  `transcript.delete-words` before anything else.

## Recording the screen yourself (agent-driven, v1.86+)

Area recording: `recording.start --area='{"displayId":1,"x":100,"y":80,"width":640,"height":360}' --aspectRatio=16:9`. Coordinates are display-local points (minimum 32 x 32). `recording.list-sources` returns displayId, bounds and scaleFactor. Aspect presets: Free, 16:9, 9:16, 1:1, 4:3. Without area, aspectRatio fits a region on the selected display. Native cropped files preserve framing through pause/recovery. See [recording.md](recording.md). Requires the app build containing these source changes; no package release is implied.

`recording.list-sources` → `recording.start [--source=window:…]
[--countdownSeconds=3]` → do the thing → `recording.stop --name=…` (finalizes
the MP4 and creates a project). One recording at a time, no mic on this path
(add narration after), surface `lowDisk: true` (say its `diskWarning`) and any `warnings`. A missing OS
Screen Recording grant returns a clear error you can't fix for them.
`recording.get-countdown` / `set-countdown` read or change the HUD countdown.
Recording one window: `--windowSize=16:9|9:16|…|1080p` resizes it first and
`--centerWindow=true` centres it for the take (put back after); also
`recording.resize-window` and `recording.set-center-window`. macOS needs
Accessibility access for both: relay the error's instructions.
Camera filter: `recording.set-camera-filter --look=warm [--intensity --smooth]`
sets the look shown live in the recorder's camera preview; the new clip starts
with it (files stay unfiltered). `recording.get-camera-filter` reads it. The
same setting is the podcast host's camera filter: guests and the live stream
see it, the host's recording stays as filmed and the take carries the filter.
Guests pick their own look on the guest page (`podcast.status` shows each
person's `cameraFilter`); per person after the take: `project.set-camera-filter
--participant=<speaker id|index|label>`.
A take interrupted by a crash, force-quit or power loss is kept:
`recording.unfinished` lists them, `recording.recover --recordingId=…` rebuilds
one into a project (tell the user any `warnings`; a Windows screen part the
recorder never finished is rebuilt from its frames, with approximate timing in
that stretch). Its `inProgress` is the agent recording still open (also in a
refused `recording.start`'s `details.activeRecording`): `capturing: false`
means its screen already ended (window closed, recorder crashed), so
`recording.stop --createProject=false` saves it and loses nothing; `capturing:
true` may be another chat's or the user's take, so ask before stopping it.
Full detail: [`reference/recording.md`](recording.md).

## Keystroke overlay: shortcuts on screen (`project.keystrokes`, 2.1.94+)

For coding tutorials, app walkthroughs and "here's the shortcut" moments:
the shortcuts pressed during a screen recording show on the video as
keycaps (⌘ K, Ctrl Shift P, ⏎), the same in preview and export.

- Capture is per take and OFF by default: the recorder's keyboard button
  ("Show keystrokes", Settings > Recording), or `recording.start
  --keystrokes=true`. Only chords (a modifier other than Shift) and special
  keys (Enter, Esc, Tab, arrows, Delete, F-keys) are stored. Plain typing is
  stored only with "Include typing" (`--keystrokeTyping=true`): never turn it
  on unless the user asked, it records what they type. macOS sends no keys
  while a password field (secure input) has focus; Windows has no such
  guard, so warn before typing capture there. Keys are physical US-layout
  positions (a German Z shows as Y).
- The editor turns a clip's recorded keys into `keystroke` motion elements
  the first time it opens the project (chords within 600 ms merge, a typing
  burst is one running line). They are anchored to source time, so cuts
  move them. `project.keystrokes` lists settings, elements (`keys` as shown)
  and per clip how many presses were recorded.
- `project.set-keystrokes` changes every keystroke element at once:
  `enabled` (on / off), `look` (dark default \| light \| glass \| accent),
  `position` (bottom default \| top \| bottom-left \| bottom-right \|
  top-left \| top-right), `size` (s \| m \| l); per element `hide` / `show`
  / `remove` (ids or `"all"`). `import=true` imports clips not yet imported
  (`force=true` re-imports, replacing the earlier imported ones; edited ones
  stay). Captions and keystrokes both default to the bottom: move one
  (`position=top`) when a project has both.
- One shortcut by hand (any video): `project.add-motion-element
  --type=keystroke --content='{"text":"Cmd+Shift+P, Enter"}' --atMs=…`
  (comma-separated chords, `"quoted"` typing; `platform: "windows"` for
  Ctrl / Win labels).

## Product demos with nobody at the mouse (`recording.browser-demo`, 2.1.78+)

"Make a tutorial of my app's signup flow", "record a demo of our dashboard",
"walk through creating an invoice": you drive PandaStudio's own offscreen
browser with typed steps and it records the result. Real clicks, hover states
and typing; the cursor glides between targets; frames are recorded at a
steady rate (1280×720 page at 1.5x = a 1920×1080 video by default), and every
cursor move and click is saved as cursor telemetry, so the project gets the
same auto-zooms on clicks and drawn, smoothed cursor as a person's
recording. No Screen Recording permission, and the user's screen isn't
touched (they can keep working).

1. `recording.browser-inspect --url=<start page>` → headings, buttons, links,
   fields (with labels) and a screenshot. Inspect later screens by passing the
   steps that reach them. Write steps against what's really there.
2. Signed-in areas: the user signs in themselves first:
   `recording.browser-sign-in --url=<their sign-in page>` opens a window on
   the demo browser's session; they sign in and close it; it's kept.
   Every inspect, rehearsal and recording starts from that session as the
   user left it, and nothing a run does carries over (2.1.79+): a step that
   dismisses a cookie banner in the rehearsal works again in the recording,
   and a re-record starts from the same page. Anything the user wants
   remembered (accepted cookies, a picked workspace) goes in the sign-in
   window.
   NEVER type a password, one-time code or card number: those fields are
   refused (step fails with "that's a password field"). A signup demo stops
   before the password, or the user fills it in a sign-in window beforehand.
3. `recording.browser-demo --url=… --steps='[…]' --rehearse=true` → job.wait.
   Every step ok? Then the same call without rehearse records it (job.wait;
   ~the flow's length plus a few seconds). A failed step returns `ok: false`,
   `failedStep.error` + `suggestions` (texts the page offers) and
   `failureScreenshot`: fix that step, rehearse again.
   Started from a project (Home's form, an empty project)? Pass its
   `--projectId` (2.1.110+): the recording lands there instead of in a new
   project, and recording again replaces the earlier take and its voice.
4. The job returns `projectId`, `screenPath` and `script` (each step's `say`
   line with its `atMs`). Then edit as usual: narrate the lines
   (`media.generate-narration`, placed at their atMs), apply a recipe that
   fits a product walkthrough, export.

**Paced to a voice (2.1.83+, CLI / MCP 1.317.0+).** For a narrated demo (a
VSL, a voiced walkthrough) record the voice FIRST and let the page follow it:
write the steps with their `say` lines (in order, those lines ARE the script),
voice the whole script as one take (`media.generate-narration --text=<all say
lines joined>`), then `recording.browser-demo … --voice='{"path":"<abs path>"}'`
(`kind`: `narration` = a generated take, the default; `recording` = the user's
own take, transcribed; `camera: true` when that take is a video of them).
Each voiced step then starts when its first word is spoken (a scroll ~0.6 s
earlier so the section has arrived), unvoiced steps run right after the step
before, the recording holds until the voice ends, and the voice lands on the
project at 1 s with its words in the transcript. The result's `voice` lists
`unvoiced` steps (the take never reached their line) and `lateSteps` (started
>400 ms late: shorten the step before, or put slow unvoiced steps like a
cookie banner first). Never cut such a project (fillers, silences, retakes):
the page would drift off its words. Fix misheard names with
`transcript.find-replace` (it changes words, not timing; it reaches narration
words since 2.1.83).

Steps (JSON array, 1-80): `goto {url}`, `click {text|selector, nth?}`,
`hover {text|selector}`, `type {value, into|text|selector, submit?}` (types
into the focused field when no target), `press {key}` (Enter, Tab, Escape,
Backspace, Space, arrows), `select {into, option}` (native dropdowns),
`scroll {by: px (+ down) | to: text | selector}`, `wait {ms | for: text |
selector}`, `pause {ms}`. Any step takes `say` (narration for that moment)
and `holdMs` (pause after; defaults ~0.5-0.9 s so viewers can follow). `text`
is what the viewer sees: a button label, link text, a field's label or
placeholder; exact matches win, `nth` picks among several. Pacing: one idea
per step, `say` lines short enough to fit the time until the next step (add a
`pause` when a line needs longer). Use `width`/`height` for a different page
size (e.g. 1440×900) and `scale` 1-2 for the video's pixel density.

Example:
```
pandastudio recording.browser-demo --url=https://app.example.com --steps='[
 {"action":"click","text":"Start free trial","say":"Start from the homepage."},
 {"action":"type","into":"Work email","value":"jane@example.com","say":"Enter your work email"},
 {"action":"select","into":"Team size","option":"2-10"},
 {"action":"click","text":"Continue","say":"and continue."},
 {"action":"wait","for":"Welcome"}]'
```
