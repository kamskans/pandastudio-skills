<!-- Part of the pandastudio skill. Detail relocated from SKILL.md for progressive disclosure. -->

# Publishing to YouTube + social (Instagram, TikTok, Facebook, LinkedIn, X)

## Publishing to YouTube (v1.19+)

PandaStudio uploads directly to YouTube via the Google Data API v3 — no PandaStudio backend, no proxy. Each workspace has its own connected Google accounts; publishing is always scoped to the active workspace.

**Publishing runs on your call (2.1.58 and later).** `export.publish-youtube`, `export.publish-social`, `export.publish-instagram`, `export.update-youtube` and `export.update-youtube-thumbnail` run straight away from any agent, with no card or dialog. (2.1.53 to 2.1.57 held them for a Publish / Update click and returned `details.code: "confirmation_required"` from PandaStudio's own chat; on those versions tell the user to press the card and wait.) Publish when the user's request includes it ("edit and publish", a routine of theirs that publishes, a schedule they set up); when they only asked for an edit, say it's ready and ask before putting it out. Use the privacy they asked for, `unlisted` when they didn't say.

**Flow** (only when the user asks to publish — never pre-emptively):

1. **Gate:** `youtube.is-configured` → if `false`, tell the user this build can't publish and stop (the other verbs will all fail).
2. **Connect if needed:** `youtube.list-accounts` → if empty, `youtube.connect` (opens the browser for OAuth, up to ~5 min; explicit consent, never on a schedule). Tokens are stored encrypted via `safeStorage`; they never leave the machine. Check `issues[]` in the result (see "Missing Google permission" below).
3. **Publish an export:** `export.publish-youtube --id=$EID --accountId=… [--channelId=…] --title=… --description=… --tags='[…]' --privacyStatus=unlisted --setThumbnail=true`. Pull `--title`/`--description` from the export row (`generatedTitle`/`generatedDescription`). Returns `{ videoId, videoUrl, channelId }`. Check `export.get` first: if `youtubeVideoId` is already set, it's published. `<` and `>` are stripped from title/description automatically (YouTube rejects them) and the description is clamped to 5000 chars, so you don't need to pre-sanitize.
   - **Stopping an upload (2.1.111 and later).** The upload is a job. If the user says stop, call `job.cancel` on it right away (`job.list` shows it while your call still waits; `--wait=false` returns `{ jobId }` at once, `job.wait` gives the result). Ending your own call or process does NOT stop it. `details.code: "publish_cancelled"` with `videoId: null` = nothing was published (YouTube Studio may still list an empty entry with that title, no video in it: tell the user they can delete it there); with a `videoId` = YouTube already had the whole file, so tell the user it is up and to hide or delete it in YouTube Studio.
4. **List a channel's videos:** `export.list-youtube --accountId=… --max=50`.

**Missing Google permission (`youtube_permission_missing`).** Google's consent screen lets the user untick individual permissions. Each account from `youtube.list-accounts` carries `permissions { canListChannels, canUpload }` and `permissionIssue` (null when fine); `issues[]` lists the affected accounts. `youtube.list-channels`, `export.publish-youtube` and `export.list-youtube` fail with `details.code: "youtube_permission_missing"`, `details.missing` (`channels` / `upload` / `edit`), `details.message` and `details.howToFix`.
- Relay `details.message` to the user, then ask them to open Settings > Connectors > YouTube, click **Reconnect** on that account and leave every box ticked on Google's screen. You cannot run the sign-in for them; `youtube.connect --email=<account email>` only opens their browser and still needs them to click through, so call it only if they ask you to.
- Only `channels` missing (`canListChannels: false`, `canUpload` not false; `youtube.list-channels` says `canStillPublish: true`): publishing still works. Call `export.publish-youtube` **without `channelId`**; the video goes to that Google account's own YouTube channel (the result's `channelId` says which). Tell the user the channel name can't be shown until they reconnect.
- `upload` missing: publishing can't work until they reconnect. Don't retry.

**Hard caveats:**
- **`privacyStatus` defaults to `unlisted`** — never publish public without the user's explicit word; ask "Public, unlisted, or private?" before a first publish.
- **The user's usual privacy (2.1.61 and later):** the app's Publish to YouTube window preselects the privacy the user last picked for that channel. `youtube.list-accounts` reports it as `channels[].userLastPrivacy` (and `userLastPrivacy` overall). Use it only when the user asks for "my usual setting"; your own default stays `unlisted`.
- **YouTube Shorts:** there is no Shorts switch. A vertical or square export of 3 minutes or less becomes a Short on its own (the result's `short: true`). Pass `--addShortsTag=true` to add `#Shorts` to the description (skipped when the title or description already has it). Clips from `clips.export` (9:16) are Shorts; publish them with their `exportId`.
- **Metadata edits are currently unavailable to agents** — `export.update-youtube` needs the `youtube.force-ssl` scope (pending Google review); it fails with "insufficient scope". Direct the user to YouTube Studio (`https://studio.youtube.com/video/<VID>/edit`). **Thumbnail replacement works now** via `export.update-youtube-thumbnail` (same `youtube.upload` scope).
- **Daily limits:** every PandaStudio install shares one YouTube API quota, so publishing has fair-use caps: 20 YouTube uploads and 40 thumbnail/metadata updates per license per day (Pacific time), and 25 social posts per workspace per rolling 24 hours (a post to 3 accounts counts 3). At a cap, the verb fails with `details.code: "daily_limit"` and `details.resetsAt`. When PandaStudio's shared YouTube quota itself is used up, it fails with `details.code: "youtube_quota_exceeded"` and `details.resetsAt` (midnight Pacific). Either way: tell the user when it resets (in their local time) and **do not retry, loop, or switch accounts before `resetsAt`**; it fails the same way. It isn't a bug, so don't report it with `system.report-issue`.
- **Don't cross workspaces:** if the active workspace lacks the connected account, ASK before switching — publishing to the wrong client's channel is the worst mistake.

(Full arg schemas for every `youtube.*` / `export.*-youtube` verb: `reference/commands.md`.)

## Publishing to social: Instagram, TikTok, Facebook, LinkedIn, X

Social publishing runs through PandaQueue. Each PandaStudio workspace has its OWN set of connected accounts (an isolated PandaQueue tenant, set up behind the scenes), so accounts connected in one workspace are invisible to every other workspace and every other user. You never handle a key. The video uploads straight to PandaQueue, never through a PandaStudio server. Requires an activated license.

**Flow** (only when the user asks to publish):

0. **Check the plan:** `system.status` → `license.socialPublishing.allowed`. Social publishing is part of Creator, Team and Pro (not Starter). Not allowed: stop, tell the user it comes with those plans, and give them the exported file.
1. **See what's connected:** `social.channels` → `{ channels[{ id, platform, name, status, limits, settings }], networks[{ id, label, connected }] }` for the ACTIVE workspace.
2. **Connect if needed:** `social.connect --network=instagram` (or tiktok, facebook, linkedin, x) opens the network's own sign-in in the user's browser and returns `{ sessionId }` at once. Tell the user to finish in the browser, then poll `social.connect-status --sessionId=…` every few seconds until `state` is `connected` or `failed`. Facebook and LinkedIn page pickers are part of that browser step.
   **X** connects through an X developer app the user owns (X bills it, with no posting limit). Without the app's details `social.connect --network=x` fails with code `x_own_app_required`. `social.x-setup` returns `{ callbackUrl, consoleUrl, steps }`: the user creates an app in the X developer console, turns on OAuth 2.0 (Read and write, Web App), adds the exact Callback URI, and copies the OAuth 2.0 Client ID and Client Secret from Keys and tokens. Then `social.connect --network=x --clientId=… --clientSecret=…` opens X's sign-in for that app. Settings > Social accounts > X walks the user through the same thing in a window, which is easier than pasting secrets into chat. An X account listed with `canPost: false`, `fix: "reconnect_x_own_app"` was connected the old way: reconnect it the same way (same X account, updated in place) before posting to it.
3. **Caption:** `llm.generate-caption --id=$EID` writes a short caption (hook + a few hashtags) on the local model; or use the user's own text. Respect the smallest `limits.maxChars` of the accounts you post to (X is 280, or 25,000 when the account is marked X Premium: `xPremium: true`).
4. **Confirm with the user:** which accounts, the caption, and now or when. Posting is public and irreversible.
5. **Publish:** `export.publish-social --id=$EID --networks=instagram,tiktok --caption='…'` (or `--channelIds=…` for specific accounts; `--when=schedule --scheduledAt=2026-10-01T18:30:00+01:00` to schedule). It returns `{ jobId }`; `job.wait --id=…` gives `{ postId, state, channels[{ platform, name, status, permalink, error }], summary }`. Tell the user `summary` and the permalinks.
6. **Later:** `social.post-status --postId=… --exportId=$EID` for a scheduled post or one still `publishing`.

**Hard caveats:**
- **Instagram** only publishes from **Business or Creator accounts** (a Meta rule). A video posts as a Reel. It suits 9:16, up to about 90 s.
- **TikTok** wants 9:16 vertical video. **LinkedIn** and **Facebook** take 16:9 or square too. **X** captions are 280 characters unless the account is X Premium: when the user says their X account has Premium, `social.set-x-premium --channelId=… --premium=true` raises it to 25,000 (X rejects long posts from other accounts, so never set it on a guess).
- **YouTube isn't a social account here.** YouTube and YouTube Shorts publish natively (`youtube.list-accounts` + `export.publish-youtube`), even when the user says "post it everywhere".
- **Supported networks today:** Instagram, TikTok, Facebook (Pages), LinkedIn, X, plus YouTube natively.
- **Never cross workspaces:** if the account isn't in the active workspace, ASK before `workspace.switch`. An export from another workspace is refused.
- A `failed` channel carries the network's reason in `error`; report it rather than retrying blindly.
- **Daily limit:** 25 posts per workspace per rolling 24 hours, counting each account posted to. A publish job that fails with `errorDetails.code: "daily_limit"` has `errorDetails.resetsAt`: tell the user when it resets and don't retry before then.

The older `instagram.*` verbs and `export.publish-instagram` still work (they're the same thing with `--networks=instagram`); prefer the social verbs.

(Full arg schemas for every `social.*` / `export.publish-social` verb: `reference/commands.md`.)

