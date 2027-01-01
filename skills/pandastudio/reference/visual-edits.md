<!-- Part of the pandastudio skill. Detail relocated from SKILL.md for progressive disclosure. -->

# Visual edits: zooms, trims, speed, crop, webcam/podcast layouts


## Visual edits — zooms, trims, speed, annotations, style

```bash
# Zoom into a UI element from t=5s for 1.5s
pandastudio project.add-zoom --id=$ID --atMs=5000 --durationMs=1500 \
  --depth=4 --focusX=0.3 --focusY=0.5

# Cursor-follow zoom: the camera pans to track the mouse for the whole
# region (Screen-Studio style). Screen recordings only — needs cursor
# telemetry. focusX/focusY are ignored. Great for walkthroughs where the
# action moves around the screen.
# TIP: give follow-cursor zooms at least ~2500ms. There's a ~0.5s zoom-in
# ramp and a ~1s zoom-out ramp, so anything shorter holds for almost no time
# and reads as "zoom in then immediately out" — the follow never shows. 2.5-4.5s
# is the sweet spot.
pandastudio project.add-zoom --id=$ID --atMs=5000 --durationMs=8000 \
  --depth=3 --followCursor=true
# Toggle follow on an existing zoom:
pandastudio project.update-region --id=$ID --regionType=zoom \
  --regionId=zoom-1 --followCursor=true

# Cut a section directly (without going through transcript)
pandastudio project.add-trim --id=$ID --startMs=12000 --endMs=15000

# Fast-forward a setup step (startMs/endMs are SOURCE ms, like trims)
pandastudio project.add-speed --id=$ID --startMs=8000 --endMs=20000 --speed=2
# Timelapse a long boring stretch (an install, a render, a loading screen)
pandastudio project.add-speed --id=$ID --startMs=60000 --endMs=240000 --speed=40
# --speed takes any value from 0.25 to 100 (0.01 steps). Regions faster than 4
# play SILENT in preview and export (sped-up speech is noise); keep narration
# spans at 4 or below. Retime or change speed later with project.update-region
# --regionType=speed --regionId=speed-1 --speed=8.

# Drop a text annotation. x/y are the box's TOP-LEFT corner in % of the
# frame, NOT its centre (width/height are % too; defaults w=30 h=20; omit
# both x and y to centre the box). To centre a box of width w: x = 50 - w/2,
# or pass --anchor=center and give the centre (add-annotation only;
# update-region x/y stay top-left). Keep x + width <= 100 and y + height <= 100;
# the result returns the resolved top-left `position`, `size` and `warnings`
# when the box runs past an edge: fix those, then check with render-frame.
pandastudio project.add-annotation --id=$ID --startMs=2000 --endMs=4000 \
  --type=text --text="Look here →" --x=35 --y=30 --width=30 --height=12
# Same box, by its centre
pandastudio project.add-annotation --id=$ID --startMs=2000 --endMs=4000 \
  --type=text --text="Look here →" --anchor=center --x=50 --y=36 --width=30 --height=12
# Annotations always draw over the presenter: a title that goes BEHIND the
# person is project.add-title-behind --text --atMs (one call).

# Switch aspect ratio (incl. 9:16 for Shorts)
# A camera-only project whose source aspect differs from the new ratio is auto
# cover-cropped (centered) to FILL the frame, so a 16:9 webcam in a 9:16 project
# no longer letterboxes. (Editor adds face-aware centering on open; the headless
# crop is centered. Screen recordings keep their letterbox + padding.)
pandastudio project.set-aspect-ratio --id=$ID --ratio=9:16

# Apply cinematic style. shadowIntensity is the slider's percentage (0-100);
# a 0-1 fraction works too. App versions before 1.94 stored the number as given
# and rendered 30 as a full-strength black wash over the wallpaper — pass 0.3
# there, or upgrade (1.94+ normalizes, and heals projects written earlier).
pandastudio project.set-style --id=$ID --padding=40 --shadowIntensity=30 \
  --borderRadius=20 --motionBlurAmount=15

# Enlarged custom cursor (screen recordings only — draws a bigger cursor that
# tracks the captured cursor telemetry). 0 = off, ~1.5 = noticeably bigger.
pandastudio project.set-style --id=$ID --cursorScale=1.5
# Smart hide for that cursor: fade out after 2 s still, back in before it moves;
# optionally also while a zoom is in. Both default off.
pandastudio project.set-style --id=$ID --cursorHideIdle=true --cursorIdleSeconds=2
pandastudio project.set-style --id=$ID --cursorHideDuringZoom=true

# Main-video FRAME: border ring + circle (PROJECT-LEVEL, Video panel -> Frame).
# In a CAMERA-ONLY recording the camera IS the main video, so this (not
# set-webcam-style) is how it gets a border or a circle, including inside
# cam-left-portrait / cam-right-portrait card sections, where a ring looks best.
pandastudio project.set-style --id=$ID --borderWidth=6 --borderColor="#ffffff"
pandastudio project.set-style --id=$ID --shape=circle        # true circle, centred in the card
pandastudio project.set-style --id=$ID --resetFrame=true     # clear shape + border
# shape: rounded (borderRadius corners, default) | circle. borderWidth 0-40 px
# at a 1080p reference (scales with export size); the ring sits INSIDE the edge
# and the shadow follows it. Draws only while the video is a card (padding > 0,
# a cam-* card, a corner layout); never when the video fills the canvas, so a
# camera-only video cutting between full-frame and card sections shows the ring
# on the cards only. Podcast guest tiles (3-4 person grids) are not framed.

# Pick a wallpaper
pandastudio project.set-wallpaper --id=$ID --wallpaper=gradient-night

# Reframe the main recording (crop, all values normalized 0-1)
pandastudio project.set-crop --id=$ID --x=0.1 --y=0.05 --width=0.8 --height=0.9

# Move / scale the main video INSIDE the frame (drag-resize equivalent).
# Different from set-crop: crop trims source pixels; this repositions and
# zooms the WHOLE video within the frame. scale>1 zooms in (overflow clipped
# to the canvas), scale<1 shrinks it so the wallpaper shows around it. x/y
# shift the center as a fraction of the canvas (0 = centered). Global; preview
# and export match. Pass --reset (or no x/y/scale) to clear it.
pandastudio project.set-screen-transform --id=$ID --scale=1.4 --y=-0.05
pandastudio project.set-screen-transform --id=$ID --reset

# Face centering (auto-reframe). When a clip is cover-cropped — a 9:16 fill or a
# top/bottom designed-segment band — the crop centers geometrically by default,
# which can slice a high-framed face. A FOCAL POINT (source-normalized 0-1) biases
# the cover-crop toward the face so it stays in frame. The EDITOR auto-detects this
# for vertical talking-head clips on open, so usually you don't touch it. To set it
# explicitly (e.g. building a short fully headless), or to override:
pandastudio project.set-focal-point --id=$ID --x=0.5 --y=0.32   # all clips
pandastudio project.set-focal-point --id=$ID --clipId=clip-2 --x=0.6 --y=0.3
pandastudio project.set-focal-point --id=$ID --clear            # back to centered

# Webcam overlay — preset or manual position (PROJECT-LEVEL)
pandastudio project.set-webcam-layout --id=$ID --preset=picture-in-picture
# presets: none | cutout | picture-in-picture | vertical-stack | side-by-side | podcast
#          | podcast-host-full | podcast-guest-full
#   podcast = two co-equal speaker tiles (host=mediaPath, guest=webcamPath).
#   podcast-host-full  = ONLY speaker 1 (host) full-frame.
#   podcast-guest-full = ONLY speaker 2 (guest) full-frame.
#   Auto-selected ("podcast") when ingesting a podcast recording; set it manually
#   to convert a screen+camera clip into the two-speaker composite.
pandastudio project.set-webcam-layout --id=$ID --cx=0.85 --cy=0.85 --scale=0.35
pandastudio project.set-webcam-layout --id=$ID \
  --cropX=0 --cropY=0.1 --cropWidth=1 --cropHeight=0.8  # remove letterbox bars

# Camera APPEARANCE — shape / border ring / shadow (PROJECT-LEVEL). Complements
# set-webcam-layout (which does position/size/crop). Fields merge; reset clears.
pandastudio project.set-webcam-style --id=$ID --shape=circle          # round camera bubble
pandastudio project.set-webcam-style --id=$ID --shape=rounded --cornerRadius=24
pandastudio project.set-webcam-style --id=$ID --borderWidth=4 --borderColor="#ffffff"
pandastudio project.set-webcam-style --id=$ID --shadow=0.6            # 0=none, omit=preset default
pandastudio project.set-webcam-style --id=$ID --mirror=true           # flip the camera (selfie view)
pandastudio project.set-webcam-style --id=$ID --reset=true            # back to preset defaults (clears mirror too)
# shape: auto (preset radius, default) | rectangle | rounded | circle.
# Px values are at a 1080p reference and scale with the export resolution.
# Applies to the camera tile in pip / side-by-side / vertical-stack; podcast
# participant grids keep their co-equal tile design.
# --mirror: the live camera bubble while recording is mirrored but the recorded
# camera is not, so users sometimes say "my camera looks flipped / wrong way
# round" after recording. --mirror=true flips the camera tile in preview,
# render-frame and export (--mirror=false undoes it). Default off. Never applied
# to podcast layouts (those tiles are remote guests) or to a camera-only
# video's main track. Don't mirror when the user holds up text or a product to
# the camera: it would read backwards.

# Attach a CAMERA VIDEO recorded or generated elsewhere (v1.89.3+) to a clip, so
# it plays as the camera layer of a Screen + camera clip. Same length as the clip
# is ideal (the result warns when they differ). webcam='' removes it.
# The camera layer plays MUTED. --audio=auto (default) muxes the camera's sound
# into a copy of the main video when that video is silent (camera = always,
# keep = never); re-run transcript.transcribe when usedCameraAudio is true.
pandastudio project.set-clip-webcam --id=$ID --clipIndex=0 --webcam="/abs/path/presenter.mp4"
# Then style it with set-webcam-layout / set-webcam-style below. In the editor:
# Video tab -> Camera video -> Add camera video.
# The main video KEEPS its kind: camera / imported footage stays footage (face
# framing, Follow speakers); a kind-less clip becomes "screen" only when it has
# cursor data.

# REACTION VIDEO (someone reacting to an interview / clip): the video being
# reacted to is the MAIN clip, the reactor's camera is attached to it, and
# --audio=mix plays BOTH sounds (the interview plus the reactor's voice; the
# editor asks the same question when both videos have sound).
pandastudio project.set-clip-webcam --id=$ID --clipIndex=0 --webcam="/abs/path/me-reacting.mp4" --audio=mix
pandastudio transcript.transcribe --id=$ID          # the mixed sound needs a new transcript
# 16:9: picture-in-picture (camera card in a corner) or side-by-side.
# 9:16: vertical-stack = the interview fills the TOP half, the reactor the
# bottom half (the editor picks it when you switch to 9:16). Then run
# project.auto-reframe: it frames the interview's speakers INSIDE the top half
# (tracks are computed for the main video's own shape, 9:8 on a 9:16 canvas).
# A clip with a camera is never split into "two people stacked" (split=true is
# ignored for it, result.note says so): the camera keeps its half.
pandastudio project.set-webcam-layout --id=$ID --preset=vertical-stack
pandastudio project.auto-reframe --id=$ID
# Shorts cut from it (project.fork-from-shot) keep the camera: 9:16 forks use
# vertical-stack, square / landscape forks fill with the footage and keep the
# camera card. Make clips (clips.make) only takes a single video file, so it
# can't carry a reaction camera; fork shots from the project instead.

# Camera CARD shapes (v1.89.3+). A picture-in-picture tile is square unless the
# camera is cropped: then the tile takes the crop's shape (clamped 9:16..16:9),
# so a tall crop is a portrait card, never a squashed square.
pandastudio project.set-webcam-layout --id=$ID --preset=picture-in-picture \
  --cropX=0.3 --cropY=0 --cropWidth=0.4 --cropHeight=1 --cx=0.17 --cy=0.5 --scale=1.8
#   -> tall camera card on the left third over a full-bleed screen
# Side-by-side is adjustable too: cx < 0.5 = camera on the LEFT, scale 0.4-1 =
# card height as a fraction of the screen panel, cy = where that card sits.
pandastudio project.set-webcam-layout --id=$ID --preset=side-by-side --cx=0.2 --cy=0.5 --scale=0.7

# Move or resize the camera and/or screen for ONE SECTION only (custom
# clip-transform). Outside the window the project layout applies, with a smooth
# blend at the edges. Works on screen + camera recordings.
pandastudio project.add-clip-transform-region --id=$ID --startMs=12000 --endMs=20000 \
  --preset=custom --webcamCx=0.83 --webcamCy=0.5 --webcamScale=2.2      # camera card jumps right and grows
pandastudio project.add-clip-transform-region --id=$ID --startMs=30000 --endMs=36000 \
  --preset=custom --screenScale=0.8 --screenX=0.08                        # shrink the screen for a beat
# Any section can also crop the camera differently. With a portrait card crop on
# the project, a full-frame talking beat needs the whole camera frame back:
pandastudio project.add-clip-transform-region --id=$ID --startMs=40000 --endMs=48000 \
  --preset=layout-guest-full --webcamCropX=0 --webcamCropY=0 --webcamCropWidth=1 --webcamCropHeight=1

# FULL-FRAME CAMERA beats on a screen + camera clip (v1.89.4+). layout-guest-full
# takes cameraFit: fill (default) = the camera fills the frame with no card
# border, shadow or rounding; centered = a large centred camera over a flat
# colour with the screen hidden. Change an existing section with update-region.
pandastudio project.add-clip-transform-region --id=$ID --startMs=52000 --endMs=58000 \
  --preset=layout-guest-full --cameraFit=centered --backgroundColor="#F4F0E8"
pandastudio project.update-region --id=$ID --regionType=clip-transform --regionId=ctr-2 --cameraFit=fill
# In the editor: select the section, Camera full -> Fill the frame / Centred on a colour.

# KEEP THE FACE CENTRED in the camera card (v1.89.4+). Detects the presenter's
# face through the camera video and stores a smoothed track that preview,
# render-frame and export all follow, so a tight card crop never shows an empty
# wall when they lean. ASYNC: returns { jobId }; job.wait. About 4s per 30s of
# camera. Re-run after replacing the camera video. clear=true turns it off.
JOB=$(pandastudio project.center-camera-on-face --id=$ID --json | jq -r .data.jobId)
pandastudio job.wait --id=$JOB --json
pandastudio project.center-camera-on-face --id=$ID --clear=true
# In the editor: Video tab -> Camera position -> Keep face centred.
# PODCASTS: the same verb tracks EVERY participant's own camera (host + guests)
# and the participant tiles (pair, grid, screen-share strip) centre on each
# face. The editor already scans a podcast in the background when it opens, so
# you only need this to redo it (e.g. after replacing a recording). A track
# set with project.set-podcast-source-crop wins over the face (the user's
# framing). Result: tracked[] / skipped[] carry `participant`.

# PER-SECTION podcast layout: a different layout for each clip (section). Use
# this to cut to whoever is talking. Split first, then set each section.
pandastudio project.set-clip-layout --id=$ID --clipId=clip-2 --preset=podcast-host-full
# preset: podcast | podcast-host-full | podcast-guest-full | picture-in-picture
#         | side-by-side | vertical-stack | none (none clears → inherit project)

# PER-CLIP style: override padding / roundness / shadow (each 0–100) for ONE
# clip, so clips in a multi-clip project can be framed differently — e.g. a
# full-bleed camera clip (padding/borderRadius/shadow 0) next to a padded,
# rounded podcast clip. Project-level equivalents are project.set-style.
# Omit a field to leave it; pass null to clear an override (inherit project).
pandastudio project.set-clip-style --id=$ID --clipId=clip-1 \
  --padding=0 --borderRadius=0 --shadowIntensity=0
pandastudio project.set-clip-style --id=$ID --clipId=clip-2 --padding=18 --borderRadius=24

# Speaker-driven editing (podcast): cut to whoever is talking in one call.
# transcript words carry `speaker` (host / guest / guest-2 ...); follow-speaker
# turns them into podcast-solo sections (the speaker full-frame), podcast-pair
# during a quick back-and-forth (both people, stacked in 9:16), and skips short
# interjections. Hard cuts, anchored, re-runnable (replaces its own sections).
# Run AFTER the cuts, and again after any later trim.
# Every layout change lands ON a cut (trim / clip join) within 450 ms, so the
# cut and the camera change read as one picture change (never "two changes 2
# frames apart"). Long turns are varied: a turn longer than 25 s alternates
# the speaker's solo shot with both people every 15-25 s, each switch on a cut
# when one falls in that window (mid-window otherwise), so the jump cuts in a
# long answer become camera changes. A pair lists its two people in the
# podcast's participant order, so each person keeps their side of the frame.
# Result: { segments, replaced, onCuts (changes on a cut), changes }.
pandastudio project.follow-speaker --id=$ID [--dryRun=true]
#   --minTurnMs=1200      a turn shorter than this doesn't cut away
#   --pair=false          never show both, always cut
#   --exchangeTurnMs=2600 turns this short count toward a back-and-forth
#   --vary=false          one solo shot per turn (no solo / both alternation)
#   --varyMinMs=15000 --varyMaxMs=25000   shot length inside a varied turn
#   --snapToCutMs=450     0 = change exactly where the speaker changes

# Overlapping layouts (who wins). Where two clip-transform regions overlap, the
# renderer (preview and export alike) shows ONE, picked in this order:
#   1. the higher `priority` (default 0; follow-speaker sections are -1, the
#      base layer; integer -10..10),
#   2. the one that starts later,
#   3. the shorter one,
#   4. the one added later.
# So forcing a layout over a stretch of follow-speaker sections is ONE call,
# with no re-splitting: the forced region wins wherever it overlaps them and
# the follow-speaker sections show again after it.
pandastudio project.add-clip-transform-region --id=$ID --startMs=61000 --endMs=95000 \
  --preset=podcast-pair --participants='["host","guest"]' --transitionMs=0
# priority >= 1 also KEEPS it when follow-speaker runs again (a re-run
# replaces its own sections and hand-made who-is-on-screen layouts, not those):
pandastudio project.add-clip-transform-region --id=$ID --startMs=61000 --endMs=95000 \
  --preset=podcast-pair --participants='["host","guest"]' --priority=1
pandastudio project.update-region --id=$ID --regionType=clip-transform \
  --regionId=ctr-7 --priority=2        # null or 0 resets it

# Clear or replace many regions in ONE call (one revision), never a
# remove-region loop: every region of a type, a link group, a preset, a
# placing pass, and / or a window (edited ms; trim / speed in source ms).
# match=overlap (default) removes what touches the window, match=inside only
# what lies entirely in it. Filters combine. Linked peers of other kinds go too.
pandastudio project.clear-regions --id=$ID --regionType=clip-transform --linkGroupId=follow-speaker
pandastudio project.clear-regions --id=$ID --regionType=clip-transform --preset=podcast-pair \
  --fromMs=60000 --toMs=120000 [--match=inside] [--dryRun=true]
# Replace layouts = clear-regions, then add the new ones.
# One wide shot of several people isn't a podcast recording: project.auto-reframe.
# It also works when the wide already has the video's shape (16:9 in 16:9):
# it punches in on whoever talks inside the frame.

# PODCAST SOURCE FRAMING AND SCREEN-SHARE DISCOVERY
# The editor's source framing controls have the same CLI + MCP API.
# Frame each participant camera or screen-share track independently. The crop
# rectangle is normalized to that recording, and preview/export match.
pandastudio project.set-podcast-source-crop --id=$ID --clipId=clip-1 \
  --source=guest-2 --x=0.15 --y=0.05 --width=0.7 --height=0.9
pandastudio project.set-podcast-source-crop --id=$ID --clipId=clip-1 \
  --source=share:0 --x=0 --y=0 --width=1 --height=1  # reset share framing
# The timeline's violet screen-share marks come from these intervals. Edited
# times account for cuts and speed changes; fully trimmed shares are flagged.
pandastudio project.list-podcast-screen-shares --id=$ID --json
# Participant-aware transforms: podcast-solo [one speaker], podcast-pair [two],
# podcast-grid [subset or everyone], podcast-screen-share [share + people],
# podcast-three-column [two people in the outer thirds + a centre panel].

# A segment with a graphic between the two people ("The Rewind": the news of
# the month each story happened). Rows on 9:16. The panel is the section's
# backgroundColor (default the brand kit's primary, else cream) and fades with
# the section's edges; at padding 0 it is exactly the middle third.
pandastudio project.add-clip-transform-region --id=$ID --startMs=328700 \
  --endMs=371400 --preset=podcast-three-column \
  --participants='["host","guest"]' --backgroundColor=#C8F051
# -> { regionId, centerPanel: { x, y, width, height, zone: {x:50,y:50,w:33.33,h:100}, color } }
# Fill the panel: news cards landing on the words that name each story.
pandastudio project.add-motion-element --id=$ID --type=cardStack \
  --wordId=<first word> --durationMs=42700 \
  --content='{"title":"The Rewind","subtitle":"May 2020 · Decision 1 of 3","items":["Tech: Twitter tells staff they can work from home forever","News: Murder hornets reach the US"]}' \
  --cueWordIds='["<word for story 1>","<word for story 2>"]'
# (its default box is the middle third; pass the centerPanel zone with padding)
# Chapter tracker for an episode built on parts:
pandastudio project.add-motion-element --id=$ID --type=chapter --atMs=328700 \
  --content='{"index":1,"total":3,"noun":"Decision","date":"May 2020","title":"Moving to Amsterdam"}'
# Any HTML or video overlay can sit in the panel too: place it at the
# centerPanel rect.
# Screen-share composition: the shared screen is shown WHOLE at its own aspect
# (never cropped), the cameras sit beside it (16:9 canvas, a column on the
# right by default) or under it (9:16, a row), each tile between 3:4 and 16:9 and centred
# on the person's face, with a margin so the background shows even at padding
# 0. More padding (set-style / set-clip-style) shrinks it further. Camera size
# is the user's to choose: set-clip-style --screenShareCameraSize=0..100
# (50 default; larger = wider column on 16:9 / taller row on 9:16, the tiles
# widen from 3:4 toward 16:9). Editor: Video tab > Camera position > Camera size.
# borderRadius 0 gives the screen square corners.
pandastudio project.set-clip-style --id=$ID --clipId=clip-1 --screenShareCameraSize=75
# Camera side: --screenShareCameraSide=left puts the camera column on the LEFT
# of the shared screen (the screen moves right), e.g. a reaction video where
# the creator wants to sit left of the YouTube clip. "right" (or null) is the
# default. Only the side-by-side arrangement (landscape canvases) has a side;
# on 9:16 the cameras stay under the screen. Per clip, one undo step, honored
# in preview + export, and the share-start transition animates toward it.
# Editor: Video tab > Camera position > Camera side (Left / Right).
pandastudio project.set-clip-style --id=$ID --clipId=clip-1 --screenShareCameraSide=left

# Divider between the people (one per project, preview = export). Default
# NONE: with padding 0 the tiles meet edge to edge, with padding the wallpaper
# shows between them (so the "divider" is the wallpaper's colour). Set one to
# get a line of your own colour on every seam: side by side, the stacked
# two-shot in 9:16, the three / four person grids (not on a camera card or a
# screen share). width is px on a 1080p canvas (1-40, scales to 4K); pass only
# what changes; --width=0 or --clear=true removes it.
# Editor: Video tab > Camera position > Divider.
pandastudio project.set-podcast-divider --id=$ID --color=#C8F051 --width=6
pandastudio project.set-podcast-divider --id=$ID --clear=true
# Use project.add-clip-transform-region with
# --participants='["host","guest-2"]' and --transitionMs=320.

# Podcast guest/host sync nudge — when the two speakers are slightly out of
# sync. offsetMs shifts the guest vs the host (positive delays guest, 0 clears).
# Honored in preview AND export (guest video + audio move together).
pandastudio project.set-webcam-offset --id=$ID --clipId=clip-1 --offsetMs=120

# Update any placed region in-place (patch only what changes)
pandastudio project.update-region --id=$ID \
  --regionType=zoom --regionId=zoom-1 --depth=2 --focusX=0.6
pandastudio project.update-region --id=$ID \
  --regionType=annotation --regionId=ann-1 --text="Updated text" --y=20
pandastudio project.update-region --id=$ID \
  --regionType=fx --regionId=fx-1 --opacity=0.5 --endMs=5000
pandastudio project.update-region --id=$ID \
  --regionType=audio-overlay --regionId=audio-1 \
  --startMs=2000 --endMs=15000 --sourceStartMs=4000 --volume=0.55
# regionType: zoom | trim | speed | annotation | fx | overlay | audio-overlay
# Annotation text: --text (MCP patch { text }) sets the words shown (stored as
# content + textContent; patching content or textContent sets both too).
# A field the region type doesn't have is not applied: the result lists it in
# ignoredKeys with a warning, and the call fails when nothing applies.

# Duplicate a placed region (all settings, new id), right after the original
pandastudio project.duplicate-region --id=$ID --regionType=annotation --regionId=ann-1
# ...or at a given start (EDITED ms; SOURCE ms for --regionType=speed)
pandastudio project.duplicate-region --id=$ID --regionType=zoom --regionId=zoom-1 --atMs=42000
# Zooms and speed regions never overlap their own kind: the copy moves to the
# next free gap (result.shiftedMs) or the call fails if none fits. Not for trims.

# Export defaults (pre-fills the Export dialog; CLI export.start uses its own --quality)
# PandaStudio is a video-only exporter; format is always mp4.
pandastudio project.set-export-settings --id=$ID --quality=source --format=mp4  # good/source need a license; on a trial use --quality=medium
# Frame rate of every export: auto (default: 30, or 60 when every clip is a
# 60 fps render and none a recording, or 24 / 25 when all the footage was
# shot at that rate and none is a screen recording) | a standard rate (23.976 24 25 29.97 30
# 50 59.94 60; 25 / 50 for PAL) | source (fastest source's rate)
pandastudio project.set-export-settings --id=$ID --frameRate=60
```


## Clips: add, move, split, insert, remove, delete

- `project.new --withMedia='["/a.mp4","/b.mp4"]'` creates a project pre-loaded;
  clip durations are FFmpeg-probed.
- `project.duplicate --id` (or `--path`) makes an EXACT copy (every edit,
  transcript, aspect ratio) with a fresh id, a `<name> (copy)` name and a new
  `.pandastudio` file; media is shared, the source untouched. Returns
  `{ id, path, name }`. Use to try a variant edit.
- `add-clip` (`--atIndex=0` prepends), `move-clip`, `split-clip`, `remove-clip`
  all carry every region (trims, speeds, zooms, overlays, captions, anchors)
  with the clip it sits on; nothing is dropped by a move.
- **Insert at a moment = `project.add-clip --media=<file> --atMs=<edited ms>`**
  (same as the editor's "Insert at playhead"). Inside a clip it splits that
  clip there and puts the new clip between the halves; within about a frame
  of a clip boundary it inserts there without splitting. Returns `clipId`,
  `clipIndex` and, after a split, `split { leftClipId, rightClipId }`. Don't
  combine with `--atIndex`.
- **Replace a stretch with a new take = `--atMs=<start> --replaceToMs=<end>`**
  (edited ms, e.g. a flubbed sentence's `editedStartMs` / `editedEndMs` from
  `transcript.get`): the range is cut with an ordinary trim (restorable) and
  the clip goes where it was, in one write. Nothing before the range moves,
  everything after it moves by the change in length (nothing for a same-length
  swap), and graphics, zooms, audio and caption lines on the replaced stretch
  keep their place on the new clip. Returns `cut { trimId, startMs,
  endMs }` (source ms). The new clip has no transcript: `transcript.transcribe`
  it before editing by words or captioning. The editor's equivalent is
  right-click the words in the transcript → Replace with clip.
- The manual route still works: `timeline.edited-to-source --editedMs=<t>` →
  `project.split-clip --clipId --atSourceMs` (returns `rightClipIndex`) →
  `project.add-clip --atIndex=<rightClipIndex>`. `split-clip`
  never changes the output: the left half ends at the split point, the right
  half covers the clip's full media with a head trim over the part the left
  half plays (clips play media from 0; in-points are head trims). Don't delete
  that head trim unless you want the right half to replay the start.
- **`project.delete` is permanent — no trash** and needs the user's
  confirmation in PandaStudio (ask in chat first). By default it removes only
  the project file and KEEPS the source recording; `--deleteRecording=true`
  also deletes the original recording file(s) (irreversible, only when the user
  explicitly asks to delete the footage). Returns `deletedRecordings`.
- `project.read` shapes: clips at `mainTrack.clips[]` (each has
  `sourceDurationMs`, no per-clip `durationMs`; use `clipStates[]` for a
  normalized view), motion-graphic / transition overlays at
  `editor.mediaOverlayRegions[]`, audio overlays at TOP-LEVEL
  `project.audioOverlays[]` (not under `editor`), plus `aspectRatio`,
  `editedDurationMs` (post-trim), `sourceDurationMs`, `totalTrimmedMs`,
  `trimCount`.

## Smart cursor hide (drawn cursor, screen recordings)

`project.set-style --cursorHideIdle=true [--cursorIdleSeconds=2]` fades the
enlarged cursor (`cursorScale > 0`) out after it has been still for N seconds
(0.5-10, default 2) and back in just before it moves; clicks count as activity.
`--cursorHideDuringZoom=true` also fades it out while a zoom is in (it follows
the zoom's ease). Both default OFF, including on new projects. Idle time is
measured on the EDITED timeline: a trimmed pause doesn't count, a speed-up
shortens it, and a cut where the cursor jumps shows it again. Preview,
render-frame and export fade on the same frames. Use idle-hide for
talking-over-a-screen videos where the cursor sits parked; leave
hide-during-zoom off when a zoom follows the cursor and the viewer needs to see
what it points at. UI: Video tab > Cursor size box.

## Focus regions: spotlight, blur, pixelate (v1.50.0+)

`project.add-spotlight --atMs=<ms> --durationMs=<ms> [--kind=spotlight|blur]` —
a focus rect over the video. `kind=spotlight` (default) DIMS everything outside
the rect; `kind=blur` BLURS everything inside it (hide an email, username or
other sensitive detail). Rect: `--x --y --width --height` as 0..1 fractions of
the video (default a centred half-size box, `x=y=0.25 width=height=0.5`). `--roundness` (px corner radius,
default 16), `--feathering` (px soft edge, default 12; alias `--feather`).
Spotlight: `--maskOpacity` 0..1 (surround darkness, default 0.6). Blur:
`--blurAmount` px (default 12). The rect tracks content through zooms. `atMs`
is EDITED time (no anchor arg).

- **Edit / delete (v1.85.0):** `project.update-spotlight --regionId=<id>
  [--startMs --endMs --kind --x --y --width --height --roundness --feathering
  --maskOpacity --blurAmount --style --pixelSize --shape --source --keyframes]`
  patches only what you pass; `project.remove-spotlight --regionId=<id>`
  deletes it. Ids: `editor.spotlightRegions[].id`.
- **Pixelate + oval:** `--style=blur|pixelate` (blur kind only; default gaussian),
  `--pixelSize=<px>` (mosaic block at a 1080p reference, 4..120, default 16),
  `--shape=rectangle|ellipse` (ellipse = the oval inscribed in the rect,
  roundness ignored; works for spotlights too). `--style=pixelate` with no
  `--kind` implies `kind=blur`. Reach for PIXELATE for privacy (emails, account
  IDs, API keys, phone numbers, license plates): a gaussian blur on large text
  can stay half-legible; a 16+ px mosaic can't be read back. Use
  `--pixelSize=24`+ on big text, `--shape=ellipse` for faces. Example:
  `project.add-spotlight --atMs=4000 --durationMs=6000 --style=pixelate
  --pixelSize=20 --x=0.1 --y=0.08 --width=0.3 --height=0.05`. The mosaic grid
  is anchored to the region's corner and grows with zooms, so it covers the
  same content in preview, render-frame and export. `project.apply-edit-plan`
  add-blur / add-spotlight ops accept `style`, `pixelSize` and `shape` too.
- **Moving subject (2.0):** `project.track-focus-face --regionId=<spotlightId>`
  makes a blur follow a face; `update-spotlight --source=person` masks a
  spotlight / blur to the presenter. See native-motion.md "Masks".
- **Privacy-blur flow:** `render-frame` → read the PNG → locate the text →
  `add-spotlight --kind=blur` with converted coords (see "Seeing frames"
  below) → `render-frame` again to verify → export.

## Speaker background: blur, remove, studio image, outline (v3.69.0+)

`project.add-background-effect --mode=blur|remove|image [--atMs --durationMs |
--startMs --endMs] [--strength=<px>] [--backgroundImage=<studioId|path>
--backgroundFit=cover|contain --plateBlur=<px>] [--outline --outlineWidth
--outlineColor --outlineShadow] [--matteContract --matteFeather]
[--anchorSourceMs]` — AI
PERSON SEGMENTATION on the camera video for the region's span, a timeline
region like a zoom (draggable, trimmable, source-anchored, rebases on
trims/speeds). CAMERA / TALKING-HEAD footage only. Bundled on-device model (no
network); preview and export match. Duration defaults to 5000ms.

- `mode=blur` keeps the speaker sharp and blurs everything behind (video-call
  style; `--strength` px sigma at 1080p, default 18).
- `mode=remove` cuts the background away so the project wallpaper shows
  through — pair with `set-wallpaper`, OR a **background-layer media overlay**
  to put an IMAGE/VIDEO behind the speaker (the Shorts look):
  `add-motion-graphic --file=<img/video> --layer=background` (or flip an
  existing overlay with `update-region --regionType=overlay
  --layer=background`; UI: right-click → "Send behind video").
- `mode=image` is the **virtual studio**: it composites the speaker over a
  STUDIO PLATE. Bundled ids: `warm-creator` (default, soft warm key),
  `tech-rgb` (cool RGB rim), `neutral-grey`, `podcast-warm` (warm tungsten),
  `daylight-airy`, `gradient-gel` (magenta/teal), `cinematic-dark` (dramatic
  side), `crimson-seamless` (a deep crimson paper sweep, one soft round light
  behind the head; PandaStudio 2.1.101 and later), or an absolute/`file://`/`data:` image. `--backgroundFit=cover`
  (default) or `contain`. `--plateBlur=<px>` softens the plate (blur sigma
  at 1080p, 0..60, default 0 = sharp): a soft backdrop reads as depth of field
  and hides a low-resolution picture (PandaStudio 2.1.94 and later). Pick a
  plate lit like the footage. No outline by default.
- **Matte tuning:** `--matteContract=<px>` > 0 pulls the person edge INWARD
  (kills a background fringe), < 0 pushes it out (−60..60); `--matteFeather`
  softens it (0..60). Apply to blur AND remove.
- **`--outline`** is a colored keyline + drop shadow hugging the person (the
  VOX magazine-cutout look). **ON by default for `mode=remove`** (v3.80.0); pass
  `--outline=false` for a bare cutout. Off for `mode=blur` unless passed.
  `--outlineWidth` px@1080p (default 36), `--outlineColor` (default `#ffffff`),
  `--outlineShadow` (default true). Pair remove + outline with a cream
  wallpaper for the reference look.
- Regions: `editor.backgroundEffectRegions[]` (`.outline =
  {enabled,width,color,shadow}`); retime/restyle with
  `update-region --regionType=background-effect [--startMs --endMs --mode
  --strength --backgroundImage --backgroundFit --outline --outlineWidth
  --outlineColor --outlineShadow --matteContract --matteFeather --plateBlur]`, delete with
  `remove-region --regionType=background-effect`. Batchable in
  `apply-edit-plan` as `{op:'add-background-effect',atMs,durationMs,mode,...}`.
  2.0: `amount` keyframes fade it in/out (`set-keyframes
  --target=background-effect`).

## Green screen (chroma key)

**On an overlay (v3.153.0, app 1.94+):** `project.set-overlay-chroma-key
--regionId=<overlay-id> [--color=auto|#RRGGBB] [--similarity=0-1]
[--smoothness=0-1] [--spill=0-1] [--enabled=false]` removes a flat-colour
backdrop from an IMAGE or VIDEO media overlay (a presenter on green, stock
footage on green, a UI element on a flat colour). Add the footage first with
`add-motion-graphic --file=<video>`, then key it.

**On the MAIN video or the CAMERA (v3.183.0, app 2.0+):**
`project.set-clip-chroma-key --clipId=<clip-id> [--target=screen|camera]
[--color=auto|#RRGGBB] [--similarity] [--smoothness] [--spill]
[--keepCard=true] [--enabled=false]` keys a main-track clip with the same
keyer. `--target=screen` (default) keys the main video (a camera-only video
filmed on green, a screen recording, a still): the keyed area shows the
project wallpaper / gradient / backdrop and background-layer overlays
(`set-wallpaper` / `add-motion-graphic --layer=background`). `--target=camera`
keys the clip's camera layer (PiP card, side-by-side tile, camera-full
section): the presenter stands directly on the screen recording. A keyed
camera drops its card box (black underlay, shadow, border ring, rounded
corners); `--keepCard=true` keeps the frame with the keyed person inside.

Shared rules:
- `--color` defaults to `auto` on first enable: read from the edges of the
  first shown frame, which keys a real (duller than #00FF00) screen without
  tuning; `detectedColor` says what it found, a `warning` means detection
  failed and the standard chroma green `#00B140` was used.
- Defaults: similarity 0.45 (1 = as far from the key as grey is), smoothness
  0.25 (soft edge), spill 0.5 (removes the green tint on edges). Omitted
  settings keep their current value, so nudge one at a time.
- ALWAYS check with `render-frame`: backdrop patches or a green halo left →
  raise `--similarity` by 0.05; edges, hair or green-ish clothing eaten →
  lower it. `--enabled=false` removes the key.
- Main/camera: key first, then the clip's grade (`set-clip-lut` /
  `set-clip-color`, same `--target`) grades the person only. Works with zooms,
  reframe, layouts, masks, behind-the-person graphics (the person mask is keyed
  too) and speaker background. With the `blur-self` backdrop a keyed main video
  stands on the wallpaper instead. Fade the key with `keyStrength` keyframes:
  `add-motion --target=frame` (main video) or `--target=webcam` (camera), and
  `set-keyframes --target=overlay` for overlays. Not for multi-party podcast
  grids (3+ tiles).
- Stored as `mediaOverlayRegions[].chromaKey`, `mainTrack.clips[].chromaKey`
  and `clips[].webcamChromaKey` (`{color,similarity,smoothness,spill,keepCard?}`).
  Preview, render-frame and export share one keyer.
- NOT `add-background-effect`: that finds a PERSON with AI and can't cut out a
  flat-colour backdrop or a non-person subject.
- UI: select the overlay → Green screen → On; for clips, Video tab → Green
  Screen (Screen / Camera toggle; On detects the colour, Detect re-reads it).

## Stabilization: shaky camera footage (PandaStudio 2.1.53+)

`project.stabilize-clip` steadies handheld or walking footage on a main-track
clip (Video > Framing > Stabilize in the editor). It is an async job.

```bash
pandastudio project stabilize-clip --id <id> --clipId <clipId> --json   # standard
pandastudio job wait --id <jobId> --json
pandastudio project stabilize-clip --id <id> --clipId <clipId> --strength strong --json
pandastudio project stabilize-clip --id <id> --clipId <clipId> --enabled false --json  # show the original
pandastudio project stabilize-clip --id <id> --clipId <clipId> --strength off --json   # remove
pandastudio project stabilize-clip --id <id> --analyzeOnly true --json  # report only, every camera clip
pandastudio project stabilization-status --id <id> --json
```

How it works: the camera motion of the SOURCE FILE is analysed once (every
frame; a few seconds per minute of footage, around 15 s per minute for 4K at 60 fps) and cached on
disk per file, so reopening the project, another project using the same file,
a different strength and the before / after switch cost nothing. The clip
stores only `stabilization: { strength, enabled? }`. Preview,
`project.render-frame` and export all draw the same per-frame correction
(shift, rotation, a little scale), then zoom the picture just enough to hide
the borders the correction would uncover.

| Strength | Smoothing | Zoom budget | Use for |
|---|---|---|---|
| `light` | gentle | up to 5% | a standing handheld shot with small jitter, when framing is tight |
| `standard` (default) | medium | up to 10% | most handheld footage |
| `strong` | locked-off feel | up to 18% | walking shots, very shaky footage, when losing the edges is fine |

The zoom actually used is the smallest the footage needs (often well under the
budget). Where a correction would need more than the budget, it is held back
smoothly: some shake stays instead of a border showing.

The job result, per clip:

- `shake`: `level` (`steady` | `mild` | `shaky` | `very-shaky`), `shakePct`
  (the shake as % of the picture width), `rotationDeg`, `trackedPct`.
- for the strength applied: `zoomPct`, `cropPct` (picture area cut away),
  `shakeBeforePct`, `shakeAfterPct`, `reductionPct`, `limitedPct` (frames held
  back by the zoom budget).
- `strengths`: the same numbers for all three, to choose from without another
  call.
- `applied` (false with `reason: "already_steady"` when the footage needs
  none; `--force=true` overrides).

Rules:

- Camera footage only. Screen recordings (`code: "not_stabilizable"`,
  `reason: "screen"`: scrolling and window movement would be mistaken for
  shake), images, audio-only and podcast clips are refused.
- Report the crop to the user ("stabilized, standard: 6% zoom"), and move to
  `strong` when `limitedPct` is above about 20 and the shake left still shows.
- Crop, auto-reframe, face centring, zoom regions, speed changes, freeze
  frames, trims and splits compose with it: they all read the stabilized
  picture. A split keeps the setting on both halves (same source file, same
  analysis).
- Check the look with `project.render-frame` at two or three moments, like any
  framing change. A text or logo near the edge of the source may be cut by
  the zoom.
- Not corrected: rolling-shutter wobble ("jello"), motion blur inside a frame,
  and the small speaker pictures of `@speaker` motion elements (they show the
  recorded frame).
- An export of a stabilized clip whose analysis is missing (a project opened
  on another computer) analyses it first; nothing is skipped silently. If the
  analysis fails the export carries a warning naming the clip.

## Seeing frames: render-frame, render-sheet, detect-face, export.verify

- **`project.render-frame --atMs=<ms> [--width=<px>] [--outPath=<png>]
  [--detectFaces=true]`** composites the preview frame at that edited time and
  returns `{ path, width, height, timeMs, maskRect }`. The PNG size does NOT
  depend on the editor window: by default the export resolution capped to a
  1920 long edge (1080x1920 for 9:16, 1920x1080 for 16:9); `--width`
  overrides (64-3840 per edge; pass ~540 to just eyeball). Layout, overlays,
  captions, grade, background effect, the camera at the captured moment
  (custom sections, any transition length) and blur/spotlight regions are
  drawn identically to the preview. `clampedFrom` appears when `atMs` was
  outside the video. A vision model should `read` the returned `path`.
- **Placing a focus region from an image:** `maskRect` is the video content
  rect as 0..1 fractions of the image, the SAME space as spotlight x/y/w/h.
  Convert an image box (ix,iy,iw,ih): `x=(ix-maskRect.x)/maskRect.width`,
  `y=(iy-maskRect.y)/maskRect.height`, `width=iw/maskRect.width`,
  `height=ih/maskRect.height`. Prefer an un-zoomed moment for placement.
- **`project.render-sheet --fromMs --toMs --count --cols`** returns one contact
  sheet (cell k = frame k, row-major): the cheap way to check a whole span's
  pacing and layout. It puts a frame in every shot, so it is blind to motion:
  a 12-frame entrance (0.4 s) has no cell in a sheet sampled once a second.
- **Motion check: `project.render-sheet --sampling=overlays [--fromMs --toMs]
  [--everyMs=100]`** samples every `everyMs` around each layer that starts or
  ends in the range (graphics, images, videos, elements, annotations, zooms):
  one frame just before the start, then through the first 400 ms; through the
  last 400 ms, then one just after the end. Up to 48 small cells;
  `frames[].label` names each cell ("Hook title (graphic) in +200ms"). Look
  for: an entrance that pops with no ease, a slide from the wrong edge or one
  that overshoots, a frame of the graphic before its animation starts, a fade
  out in place, text colliding with the captions for a few frames, a blank
  frame after the exit. `unsampledEdges` = edges that didn't fit: sheet again
  from `edgeWarning`'s fromMs. **`--everyMs=<ms>` alone** samples a short range
  densely (48 frames max: 100 ms covers 4.8 s), for a transition, a zoom ramp
  or a camera move.
- **`project.detect-face --fromMs --toMs`** samples the FINAL composited frames
  (layout, crop, zoom applied) and returns `face` {x,y,width,height} as 0..1
  fractions of the frame (the union across samples, so head movement is
  covered) plus `median`. A small picture-in-picture card is searched on the
  camera's own frame and mapped into the output (`via: "camera"`). A range past
  the end is cut to the last frame (`clampedToMs`); samples outside are
  `outOfRange: true`. `found:false` = no visible face. Use it before placing
  anything that must not cover the speaker (keyword pills, side labels).
- **Missing media is reported, not hidden.** If an overlay, motion graphic,
  wallpaper image or screen-share file can't be read, `render-frame` and
  `export.start` still render but return `warnings` naming the files. Tell the
  user; re-generate or re-import before exporting.
- **`export.verify --exportId=<id>`** (async, job.wait; alias `export.check`)
  compares the finished MP4 with the editor preview: picture length vs the
  edit, sound present and in step, and editor-vs-export frame pairs at even
  moments plus inside every layout section. Read `summary` and look at
  `sheetPath` (editor left, export right, red outline = difference) before
  telling the user the export is good. Frames are judged perceptually against
  what H.264 alone does to the same frame; a flagged frame's `reasons` name
  what differs and `worstBlock` where. Same as "Check against editor" on the
  export page. A captions-off export is compared with captions off (2.1.112+).

## Reset and duplicate

- **`project.clear-edits`** — one atomic call wipes every region + audio
  overlays + turns captions off (keeps clips, transcript, aspect ratio;
  `--full=true` also resets LUT/crop/webcam/wallpaper). Use it for "start
  over"; do NOT loop `project.remove-region` (that removes ONE region by
  `--regionType` + `--regionId`).
- **`project.duplicate-region --regionType=<type> --regionId=<id> [--atMs=<ms>]`**
  copies a placed region with every setting under a new id. Types: `zoom |
  speed | annotation | fx | overlay | clip-transform | background-effect |
  spotlight | audio-overlay | motion | adjustment` (not `trim`). Without
  `--atMs` the copy lands right after the original; `--atMs` is EDITED ms,
  except for `speed` (SOURCE ms like trims). A region in a link group (a
  designed segment's panel + camera transform) is duplicated with its peers
  into a NEW group. Zooms and speed regions can't overlap their own kind, so
  the copy moves to the first gap that fits (`shiftedMs`) or fails. Returns
  `{ regionId, startMs, endMs, shiftedMs, created[] }`. Same as Cmd/Ctrl+D
  (Cmd/Ctrl+C then V pastes at the playhead).

Removing one `follow-speaker` clip-transform region removes that speaker turn
only. The other generated turns remain; re-running `follow-speaker` replaces
the generated sequence.

`project.remove-region --regionType=… --regionId=…` removes only that region.
Add `--group=true` to remove all peers with the same `linkGroupId`, including
both halves of a designed segment or a 3D camera segment with its caption mask.
