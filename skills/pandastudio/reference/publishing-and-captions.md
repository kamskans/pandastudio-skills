# Captions, titles and thumbnails, publishing, share links

Read for captions, AI titles / descriptions / chapters, thumbnails, publishing to YouTube or social, and share links.

## Captions, AI metadata, thumbnails

**Captions without full stops** ("remove the periods from the captions"):
`caption.set-punctuation` (default preset `clean` removes . , ! : ; … quotes
dashes brackets and KEEPS `?`; `--keepQuestionMarks=false`, `--preset=all|none`,
or `--remove='["period","comma"]'`). It changes how captions are DRAWN, not the
transcript (timings, cuts, sentence breaks, titles/chapters keep working; `none`
restores). Words are never merged ("Bonjour.Merci" shows "Bonjour Merci");
j'ai / aujourd'hui / peut-être / 3.5 / writepanda.ai are kept intact. Do NOT
find-replace punctuation out of the transcript for this.

`caption.toggle`, `caption.set-template`, `caption.set-style` (`positionY` is %
from the top, `wordsPerLine`, `uppercase`, font, `highlightMode`, emphasis look,
`boxRotation`; a vertical video shows 2-word pages, 4 for stacked styles, until
you set `wordsPerLine` with `caption.set-style`, then that many words per page,
long pages wrapping onto more lines: 2.1.77+; `caption.set-look` and recipes keep
the 2-word default; `emphasisKinds` styles numbers / brands / concepts apart,
`textShadow`, plate `padding` / `borderRadius`), `caption.mark-emphasis` (which
words are the KEY words; `--kind=brand` names the kind), `caption.move` (a span;
`--style` restyles it),
`project.hide-captions` / `show-captions`; `llm.generate-title`, `llm.generate-description`, `llm.generate-timestamps` and
`llm.generate-caption` (an Instagram Reel caption) on the user's connected AI, with
the local model as the fallback when none is connected or it doesn't answer
(2.1.90+; `llm.status` and `llm.infer` are the local model only); thumbnails (`export.generate-thumbnail`,
`edit-thumbnail`, `set-thumbnail`, `revert-thumbnail`, `clear-thumbnail`).
Detail: [`reference/captions-metadata.md`](captions-metadata.md).

### Captions in other languages, and subtitle files (2.1.53+)

A project can hold its captions in several languages. The original (the
transcript) keeps word timing; each translation is a track of lines (a sentence,
or part of a long one) shown over the time its source words are spoken, so it
follows later cuts.

**When to use it.** "Translate the captions to German", "make a Spanish
version", "give me an SRT", "subtitles for YouTube", "one video per language".
Not for dubbing (the voice is unchanged) and not for transcribing a non-English
recording (that is `transcript.transcribe --language`).

```bash
pandastudio caption.list-languages --id=$ID                      # source, showing, tracks[], engines
pandastudio caption.translate --id=$ID --languages=de,es         # async -> job.wait; engine=local by default
pandastudio caption.translate --id=$ID --languages=de --engine=provider   # the user's connected AI model
pandastudio caption.set-language --id=$ID --language=de          # preview + burned-in exports show German
pandastudio caption.set-language --id=$ID --language=original
pandastudio caption.list-languages --id=$ID --language=de --lines=true   # line ids, source, text, state
pandastudio caption.edit-translation --id=$ID --language=de --lineId=<id> --text="…"
pandastudio caption.translate --id=$ID --languages=de --lineIds=<id>      # have the model redo one line
pandastudio caption.remove-language --id=$ID --language=de
pandastudio transcript.import --id=$ID --as=translation --language=fr --file=/abs/talk.fr.srt --timeBase=edited
pandastudio export.subtitles --id=$ID --languages=all --format=both --grouping=lines --outputPath=/abs/folder
pandastudio export.start --id=$ID --captionLanguages=de,es       # one video per language: name.de.mp4, name.es.mp4
pandastudio export.start --id=$ID --subtitles=srt                # one video + a .srt per language beside it
pandastudio export.start --id=$ID --captions=false               # this export without the burned-in captions (project unchanged)
```

Rules:

- **Engines.** `local` (default) is the on-device model: offline, free, and a
  DRAFT. Say so ("translated on this computer, worth a read-through") and
  relay `qualityNote`. `provider` is the AI model the user connected for the
  assistant: clearly better wording, but it uses THEIR account. Use it only
  when they ask for it or agree; when `caption.translate` says
  `providerAvailable`, offer it, never switch on your own. If it fails with
  `provider_not_connected` / `agent_not_in_plan`, say so and offer local.
- **Order.** Translate AFTER the cut is done (fillers, silences, word fixes):
  a line whose source words change goes `stale`. Re-running
  `caption.translate` is cheap, it only redoes stale, missing and new lines.
- **Hand edits are kept.** A line changed with `caption.edit-translation` (or
  by the user in Captions > Languages > Edit lines) is never replaced; the
  result's `keptEdited` counts those whose source changed. Pass
  `overwriteEdited=true` only after asking.
- **Names.** The workspace brand name and the transcript's corrected names are
  kept as written; add more with `--glossary="Opus Clip,Riverside"`.
- **Look.** Translated captions use the project's caption style. The
  word-by-word highlight runs on timing spread across each line (not each
  spoken word), and emphasis (key-word) styling is not carried over. Chinese,
  Japanese and Thai page by phrase. Bleeps mask the original's words only:
  check the translated line where a word is bleeped.
- **Imported subtitle tracks** (`transcript.import --as=translation`) keep
  the file's own timing: each line shows whole on screen (wrapped to fit, also
  in 9:16) for its whole time range, less any cuts; words-per-line does not
  split it. Don't rebuild imported lines as text annotations. This holds over
  stretches with no recognised speech (music, titles) and for a line that runs
  on into the next clip: every imported line is in the burned-in captions and
  the subtitle files at its own time, and `caption.list-languages` `lines`
  counts exactly those (`hidden` = lines wholly inside a cut). Don't hand-fix
  the exported .vtt / .srt.
- **Subtitle files** are timed to the EDITED video. `grouping=lines`
  (subtitle-sized, up to two rows of 42 characters) is what YouTube and players
  want; `grouping=captions` (default) mirrors the on-screen pages line for line.
  They are sidecar files: burned-in captions are the video itself.
- **YouTube.** `export.publish-youtube --subtitles=true` uploads the tracks
  only when the account's granted permissions already allow it (most do not:
  PandaStudio's sign-in asks for upload only). When `subtitles.allowed` is
  false the video still publishes: give the user the `.srt` files
  (`export.subtitles`) to add in YouTube Studio > Subtitles. Never ask them to
  reconnect for this.

**Fonts.** `asset.list-fonts` lists what text can use: `bundled` families,
`custom` (fonts the user imported in the font picker) and, with
`--includeSystem=true`, installed families. Any of them works as
`caption.set-style --fontFamily`, and so does a weight written into the
name ("Montserrat ExtraBold") or a PostScript name ("Montserrat-ExtraBold")
when that font is installed. A font that draws differently from its name (a
variable font, only a nearer weight installed, a file the renderer can't read)
or an unknown name still saves, and the result carries a `warnings` entry
saying why, so read it. Captions in a script the font
lacks still render: Tamil, Hindi, Bengali, Telugu, Kannada, Malayalam,
Gujarati, Punjabi, Odia, Sinhala, Arabic, Hebrew and Thai fall back per
character to a bundled Noto font, and Chinese / Japanese / Korean to an
installed system font. For a non-English video, check `custom` first: when the
user imported a font for that language, set it as the caption `fontFamily`
(it's what they want, not the Noto fallback). A font that isn't there
(not bundled, imported or installed): import it yourself with
`asset.import-font --path=<font file>` or `--google="<Google Fonts family>"`,
then use the returned `family`; don't send the user to the font picker.

## Publishing (YouTube + social)

YouTube `privacyStatus` defaults to `unlisted`: never public without the
user's explicit say. Chapters: every export long enough for them gets
chapters after export (`generatedTimestamps`; names from the local Titles
model, or each chapter's opening words without it), and
`export.publish-youtube` adds them to the end of the description (`--chapters=false`
to skip; skipped anyway when the description already has a 0:00 line or they
aren't valid YouTube chapters: 3 or more, first 0:00, each 10 s or longer).
`llm.generate-timestamps` without the model returns `labelsFrom:
"openingWords"` and `chapters[]` (each chapter's text): write a 2-5 word label
per chapter yourself, then save them with `export.update` (`generatedTimestamps`). Publishing has daily limits (all installs share one
YouTube API quota): an error with `details.code` `daily_limit` or
`youtube_quota_exceeded` carries `details.resetsAt`; tell the user when it
resets and never retry before then. Instagram, TikTok, Facebook, LinkedIn and X go through
`social.channels` → `export.publish-social` (the active workspace's own
accounts only; Instagram needs a Business/Creator account). Confirm the caption
and accounts before posting, and never publish from the wrong workspace.
Social publishing comes with the Creator and Team plans and the Pro
subscription, not Starter: `system.status` → `license.socialPublishing`
({ allowed, planLabel, message }). When it isn't allowed, don't try to connect
or publish; tell the user in one line that it's part of those plans (the
Settings card links to them) and hand them the exported file instead. A
`plan_required` / `subscription_ended` error means the same. YouTube publishing
isn't plan-gated. Google lets the user untick permissions when they connect: an
account with `permissionIssue` (or any youtube error with `details.code`
`youtube_permission_missing`) is missing one. Relay `details.message`, then ask
the user to click Reconnect in Settings > YouTube and leave every box ticked
(you can't do the sign-in). If only the channel permission is missing, publishing
still works: omit `channelId` and the video goes to that account's own channel.
A social post's result lists every account: relay each failed account's
`error` word for word (it's the network's own reason, e.g. an X account that
needs reconnecting), and a channel with `delivery: "inbox"` (TikTok) is
waiting in the user's TikTok inbox: tell them to finish it in the TikTok app.
A post still `publishing` keeps going on PandaQueue's side; check it later
with `social.post-status` rather than posting it again.
X posts through an X developer app the user owns (X bills it directly, no
posting limit). `social.connect --network=x` without the app's details fails
with code `x_own_app_required`; an X account in `social.channels` with
`canPost: false` and `fix: "reconnect_x_own_app"` was connected the old way and
can't post. Either way: send the user to Settings > Social accounts > X (a
guided window), or walk them through `social.x-setup` (the Callback URI must
match exactly) and call `social.connect --network=x --clientId=… --clientSecret=…`
with the OAuth 2.0 values they give you (never the API Key). Reconnecting the
same X account updates it in place. Don't pick a `canPost: false` account to
publish to.
Flows: [`reference/publishing.md`](publishing.md).

## Share links (a hosted link with comments)

*PandaStudio 2.1.53 and later.* "Send this to my client", "get me a link for
feedback", "share it for review": `share.create` uploads a lighter copy of a
finished export and returns a link anyone can watch and comment on, no account.
The app makes the copy on this computer (1080p, about 3 Mbps: a 4 minute video
is roughly 95 MB) and uploads that; the full-quality export stays local.

Rules that hold every time:

- **Only share when the user asks.** It puts their video online. Same for
  `share.delete` (it deletes the hosted video and its comments) and
  `share.reply` (viewers read it as the user).
- **Share an export, not a project.** Export first (`export.start`, after the
  user has seen the preview), then `share.create --exportId`.
- **Check `share.status` first.** It says whether this licence can share and
  how much storage is left. Trial copies cannot (`trial_not_included`).
  Lifetime plans have capped storage and links that expire after a set number
  of days unless renewed (`account.expiryDays`); Pro and Agency get more
  storage and links that do not expire (`expiryDays` 0). One link: at most
  `account.maxDurationS` and `account.maxBytes`.
- **When storage is full** (`details.code` `quota_exceeded`, with
  `quota_bytes`, `used_bytes`, `needed_bytes`): tell the user the numbers, list
  their links (`share.list`) and ask which to delete, or mention upgrading.
  Never delete a link to make room without their yes. Nothing else in the app
  is affected by the cap.

```bash
pandastudio share.status --json
pandastudio share.create --exportId=EXPORT_ID --title="Launch cut v2" --json   # { jobId, taskId }
pandastudio job.wait --id=JOB_ID --json                                        # { shareId, url, expiresAt }
pandastudio share.list --json                                                  # links + storage + uploads
pandastudio share.renew --shareId=SHARE_ID --json
pandastudio share.update --shareId=SHARE_ID --password="..." --json            # or --removePassword=true, --title, --commentsEnabled=false
pandastudio share.delete --shareId=SHARE_ID --json
```

`share.create` is async: progress is on the job (checking, making the share
copy, uploading, finishing). If the upload is cut off the job fails and the
share shows under `uploads` in `share.list` with stage `interrupted`:
`share.resume --taskId` sends only the missing parts; `share.cancel --taskId`
drops it. `expiresAt` is epoch seconds, `null` when the link does not expire.
An expired link shows viewers a clear "expired" page and can still be renewed
until `restorableUntil`; after that the video is gone and the export must be
shared again.

**Comments come back as review pins.** `share.comments` (open project by
default, or `--id` / `--path`) reads the comments of every link made from that
project and brings each thread into the project as a review pin at its moment
(`review.list` shows them with `source.kind: "share"`, the author and the
replies). That is the feedback loop:

1. `share.comments` to pull the latest comments in.
2. Treat each open pin like any review item: apply the change it asks for.
3. `review.resolve` the pin (or `share.resolve-comment`); the next
   `share.comments` marks it Done on the viewer page too.
4. If the user wants to answer, `share.reply --shareId --commentId --body`.
   Re-export and share again when they want viewers to see the new cut: a link
   always plays the copy that was uploaded.

**Point the reviewer at the parts that matter** (*PandaStudio 2.1.93 and
later*). Review points turn the share page into a guided review: a "What to
check" card lists each point, plays its range, highlights it (and a box on the
picture when the point has a `rect`), then asks the viewer "Looks good" or
"Change this". When the user wants feedback on specific parts ("check the
lower third and the Rewind"), or asks for a review link of an edited video:

1. `share.suggest-review-points --exportId` drafts points from the edits
   (lower thirds, graphics, quote cards, text, elements, layout changes),
   merged when close together, padded 0.5 s before and 1 s after, at most 12,
   in the shared video's clock (an export of a range starts at 0). Nothing is
   uploaded. `warning` means the project changed after the export: re-check
   the times.
2. Fix the titles before sharing: a vague "Motion graphic 2" becomes what it
   shows ("Rewind 1"), using the project or a frame (`project.render-frame`).
   Add a `note` where the user said what to look for. Drop points nobody
   needs to check.
3. `share.create --exportId --reviewPoints='[...]'` sets them as soon as the
   link is ready (`suggestReviewPoints: true` uses the draft as it is). A
   failure there never loses the link: the job result carries `warning`, and
   `share.set-review-points` sets them later.
4. Read the answers: `share.list` gives each point's `approvals` and
   `changes`; `share.comments` threads carry `pointId`, `pointTitle` and
   `verdict` (`approved` = Looks good, body may be empty; `changes` = the
   body says what to change). "Change this" comments become review pins led
   by the point's title; approvals do not become pins.

A point is `{ id?, startS, endS, title, note?, rect? }`: seconds into the
shared video (or "m:ss" text), title 1 to 80 characters, note up to 500,
`rect` `{ x, y, w, h }` in frame fractions or null, at least 0.5 s long, at
most 30 per link. `share.set-review-points --shareId --points='[...]'`
replaces the whole list (`[]` clears); keep each point's `id` from
`share.list` when editing so the viewers' answers stay linked.

```bash
pandastudio share.suggest-review-points --exportId=EXPORT_ID --json            # { points, projectId, durationS, warning }
pandastudio share.create --exportId=EXPORT_ID --reviewPoints='[{"startS":69.7,"endS":77.3,"title":"Lower third: Dana Levi"}]' --json
pandastudio share.set-review-points --shareId=SHARE_ID --points='[]' --json    # clears
```

`share.comments --shareId=...` reads one link without touching a project.
`share.delete-comment` is for spam or abuse only. MCP: `share_status`,
`share_create`, `share_resume`, `share_cancel`, `share_list`, `share_update`,
`share_renew`, `share_delete`, `share_comments`, `share_reply`,
`share_resolve_comment`, `share_delete_comment`, `share_set_review_points`,
`share_suggest_review_points`. Shapes: reference/commands.md "share.*".
