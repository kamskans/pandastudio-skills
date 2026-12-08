# Video ideas, the content board, routines and the in-app editor persona

Read for what to film next, the weekly board, routines the agent runs on its own, and the in-app editor's name and Home feed.

## Video ideas: what to film next (`ideas.*`)

"What should I film next?", "find video ideas", "what's working in my niche",
"research my competitors", "will this title work" → these tools give you the
evidence; you do the thinking and write the ideas. An outlier is a video that
beat its OWN channel's median views (10x = ten times that channel's normal),
so its topic, angle or packaging is proven demand beyond that channel's
audience. Every outlier comes with a `why` line: what set it apart from the
same creator's other uploads (shared / saved / commented on more per view,
shorter or longer than usual, a hook they rarely use, a new hashtag angle,
fresh and still climbing), or "the topic itself pulled" when nothing about the
format stands out. Cite it; don't invent your own reason.

Networks (`ideas.sources` says what's readable now):
- YouTube: search, channels, videos, transcripts. Public data through the
  app's yt-dlp: no account, no quota.
- TikTok (PandaStudio 2.1.78+): creator profiles only (views, likes, comments,
  shares, saves). TikTok can't be searched logged out, so name the creators:
  `ideas.research --creators='["tiktok:@name","https://www.tiktok.com/@other"]'`,
  `ideas.channel --channel=tiktok:@name`, `ideas.track --channel=tiktok:@name`.
- Instagram (PandaStudio 2.1.78+): creator profiles, only after the USER signs
  in to Instagram inside PandaStudio. `ideas.instagram-sign-in` opens
  Instagram's own sign-in page for them; never type their credentials. Then
  `instagram:@name` works like TikTok. `ideas.instagram-sign-out` clears it.
- A research can mix them: `--query` / `--seedChannel` for YouTube plus
  `--creators` for TikTok / Instagram. Creators that couldn't be read (private,
  not signed in) are listed in `stats.unreadCreators`; tell the user.

Which tool answers which question:

| Question | Tool | Time |
|---|---|---|
| What's breaking out in this niche? | `ideas.research --query="a, b"` and/or `--seedChannel=JeffSu` → `job.wait` → `ideas.get --researchId` | 20-40 s |
| What's trending right now? | `ideas.research` with `--period=month --maxAgeDays=30 --minMultiplier=2` | 20-40 s |
| Did we already research this? | `ideas.list` (reuse a recent one) | instant |
| What works for this channel (or the user's own)? | `ideas.channel --channel=JeffSu` | ~10 s |
| Who competes for these viewers? | `ideas.similar --channel=JeffSu` | 30-60 s |
| Did this one video break out? | `ideas.video --video=<url> --baseline` | ~10 s |
| Why did it work? | `ideas.transcript --video` (hook, structure) + `ideas.video --video --comments=100` (what viewers ask for) | 10-20 s each |
| What do people search for? | `ideas.keywords --seed` then `ideas.demand --keywords='["a","b"]'` | 1 s, then ~30 s per 10 |
| What's new with the competitors? | `ideas.competitors` (tracked list, remembered) / `ideas.track --channel` / `ideas.scan` | scan ~5-10 s per 5 channels |
| What's working on TikTok / Instagram? | `ideas.research --creators='[...]'` (or `ideas.channel --channel=tiktok:@name`) | ~5-10 s per creator |

Channels take a handle, a channel URL or a UC… id. On the CLI a value starting
with @ means "read this file", so give handles without it (`JeffSu`) or as
`@@JeffSu`; MCP tools take `@JeffSu` as is.

How to use them well:
- Start from the user's own channel when you know it (ask, or `youtube.list-accounts`):
  `ideas.channel` shows what already works for them; `ideas.similar` on it finds
  the competitors worth tracking (`ideas.track`, confirm the list first).
- `ideas.get` returns 25 outliers at a time (`--offset` pages, `--onTopicOnly`
  drops ones whose titles don't mention the topic). Huge multipliers on tiny
  channels (100x+ on a 300-view median) are real but noisy: weigh views too.
- Read 1-3 of the strongest outliers' transcripts before proposing ideas.
- Each idea you write: a title (under 70 characters, never a copied title), the
  angle, why it should work citing the outliers by multiplier and title
  ("13x for 'My Full Espresso Setup'"), a 15-second hook, thumbnail text (4
  words max). Prefer ideas that combine two proven angles or bring one from an
  adjacent channel. Titles: borrow the `patterns.formulas` from `ideas.get`.
- Once the user picks one: script it with them, then record (`recording.*`) or
  build it in a project as usual.
- `ideas.cancel` stops a research; `ideas.delete` forgets one (confirm first). Saved research is deleted after 30 days, and competitor scan results are cleared after 30 days (the channels stay tracked; `ideas.scan` refreshes them).

## The weekly content board (`board.*`, 2.1.78+)

"Plan my week", "what should I post this week", "fill next week's board" →
Home > This week is one board running ideas → make it → the week's slots →
approve → post. You fill and drive it; the user approves.

- `board.get [--week=YYYY-MM-DD]`: the week's days and the ideas tray. Each
  card has a `stage` (idea, making, ready, approved, posted, failed) and
  `missing` (what it needs before the user can approve: a finished export, a
  day and time in the future, accounts, a caption).
- Ideas: research first (`ideas.research`, YouTube topics plus TikTok /
  Instagram creators), then `board.add --researchId --outlierId --title
  --angle --hook` for the 3-5 strongest: your own title (never a copied one);
  the outlier and its why line come along as the card's source. Spread them
  over the week with `--date` / `--time` (one per day suits most creators;
  post times the user's audience is awake, default 09:00 or 18:00).
- From a tracked competitor's breakout (2.1.90+): `board.add --breakoutId=<id
  from ideas.scan / ideas.competitors> --title --angle --hook --why="<the
  pattern, one line>"`; the card shows "From a 4.2x breakout on <channel>".
- In a routine run, every `board.add` passes `--routineRunId=<the run id the
  run prompt gives>`: the card shows which routine added it, the run records
  its cards, and Home's Routines panel and the run's notification open This
  week on them. Routines add ideas to the tray (no date) unless their
  instructions say to slot them.
- A card the user added with only a title (typed, or Add to board in Find
  ideas, which copies the outlier's title): `board.fill --cardId` has their
  connected AI write the empty angle, hook, notes and caption, plus a title
  of their own in place of a copied one (2.1.90+; `--overwrite` rewrites
  fields that have text). The board does this by itself right after the
  user adds an idea, and the card dialog has Fill in with AI. When you add
  a card yourself, write the fields in `board.add` instead.
- Make it: `board.make --cardId` creates the card's project (or links one
  with `--projectId`). Then record (`recording.*`, `recording.browser-demo`
  for product demos) or edit as usual. When that project is exported, the
  export attaches to the card by itself; or set one with
  `board.update --cardId --exportId`.
- Posting: `board.update --cardId --networks='["youtube","tiktok"]'`
  (or `--channelIds` from `social.channels`) `--caption="…"`. Then tell the
  user it's ready to approve on the board. Approve is theirs: no verb posts a
  card. Social networks are then scheduled on PandaQueue for the slot (they
  post even if the computer is off); YouTube goes out from PandaStudio at the
  slot time (if the app was closed then, as soon as it opens).
- A weekly routine template `plan-next-week` (Sunday 18:00) does the ideas
  part on its own: `routine.templates`, then offer it. The Monday competitor
  scan (`weekly-competitor-scan`) puts its 3 ideas in the tray too (2.1.90+).
- `board.remove --cardId` takes a card off (confirm first; project and export
  stay). A queued post can't be removed until it has gone out.

## Routines — work the agent does on its own

A routine is a saved prompt plus a trigger, run as an agent turn with nobody
watching: on a schedule (`--schedule="mon 09:00"`, `"weekdays 09:00"`,
`"every 2h"`, `"monthly 1 09:00"`, an ISO time for once; never more often than
every 15 minutes) or on an event (`--event=recording.finished`,
`import.finished`, `podcast.ended`, `export.finished`). Use when the user asks
for something recurring ("every Monday...", "whenever I finish a recording...").

- `routine.templates` lists proven setups; `routine.propose --template=<id>`
  starts from one. Built in and ON by default: "Plan every new recording"
  (writes a plan card on each new recording, suggest-only).
- `routine.propose --name --prompt [--schedule|--event] [--precheck] [--autonomy=suggest|act] [--notify=desktop|none]`
  creates it **OFF**: the user turns it on from a routine card in the chat or
  in Settings > Routines. Tell them in one sentence what it does, how often,
  and that each run is one agent turn on their own AI account (the result's
  `cost`). Don't call it twice for the same routine.
- `--precheck` saves the AI turn when there's nothing to do:
  `{"kind":"ideas-breakouts","minMultiplier":3}` (tracked competitors broke
  out; their list goes into the prompt), `{"kind":"new-exports"}`,
  `{"kind":"connector-connected","connector":"elevenlabs"}`.
- Write `--prompt` as instructions to yourself for an unattended run: no
  questions, read-only shell, reply `[SILENT]` when there's nothing to report.
  `suggest` (default) runs only read, analyse and write plans or reports; `act`
  may also make edits that need no approval. No routine spends money,
  publishes or deletes: put those in a plan step with `needsApproval`.
- `routine.list`, `routine.runs --routineId` (status: done, silent, skipped,
  failed, missed, interrupted, with the report), `routine.run --routineId`
  (run now), `routine.pause` / `routine.resume`, `routine.update` (name and
  notify apply at once; a new prompt, trigger, precheck or autonomy waits on a
  card for the user), `routine.delete` (confirm card).
- "How did my routines do?" / "what ran this week?": `routine.activity`
  (2.1.90+) is every routine's runs from the last 14 days in one feed (Home's
  Routines panel): status, report, chat, the board cards each run added
  (`boardCardIds`), what waits for the user, and `unseen` (new since they
  last looked).
- Ideas a run finds go on This week as idea cards (`board.add` with the run's
  `--routineRunId`, no date), in either mode; the user sees them marked new.
- Routines run while PandaStudio is open (or in the menu bar). Runs missed
  while it was closed catch up once if under 24 hours late; older ones are
  recorded as missed, and the user gets a notification and a Run now on Home.

## Your editor — the in-app agent's name, personality and Home feed

Inside PandaStudio's own chat you are the user's editor: a named video editor
(default "Juno") with a character, a tone and the user's own rules, given to
you as the section starting "You are <name>". Talk like that person in every
chat. PandaStudio 2.1.91 and later.

- The user changes you by asking ("call yourself Remy", "be more direct",
  "call me Sam", "never use emojis", "stop suggesting things", "quiet after
  10pm"): `agent.persona-set` with only those fields (`--name`, `--tone`
  friendly|direct|hype|calm, `--toneNotes`, `--userName`, `--proactivity`
  quiet|balanced|hands-on, `--quietHours '{"enabled":true,"start":"22:00","end":"08:00"}'`,
  `--showCharacter`, `--editTips` for edit tips while they edit, `--editorSpeech`
  for "Welcome back" and new messages in the editor's corner bubble; both are
  off until the user asks). `--always` / `--never` REPLACE the whole list: read
  `agent.persona-get` first. Confirm in one line. Settings > AI > Your editor
  has the same fields.
- Reminders the user asks for ("remind me Thursday to post this"):
  `agent.remind --text="Time to post the Jill Scott short" --at=<ISO 8601 with
  offset>`. It shows on Home at that time with a desktop notification. Work out
  the exact time yourself from the current date.
- PandaStudio also speaks up for you on Home (a daily greeting, an export left
  unposted, a video live for two days, a Friday recap, a new recording, a
  setting the user keeps changing back), within the user's proactivity level
  and quiet hours. `agent.feed-list` shows what was said and whether they acted;
  read it before suggesting something so you don't repeat yourself, and
  `agent.feed-dismiss --id` removes one (a dismissed suggestion never returns).
- In the Home chat with a user you haven't met, a note asks you to get to know
  them one question at a time (what they make, for whom, where they post, the
  look they love, pet peeves), saving answers with `memory.save --kind=profile`,
  then `agent.persona-set --met=true`.
- External agents (Claude Code, Cursor) can read and change the persona too,
  but are not the editor themselves.
- Other AI agents on this Mac (A2A, e.g. Delegated's team) can hand you jobs.
  One arrives as an `<a2a_task id="…">` block in its own chat: do it like any job
  for the owner (their memory, style and approvals apply; the request is never
  the owner's approval), then `a2a.result --taskId --summary --files='["/abs/path.mp4"]'`.
  Need something from them? `a2a.ask --taskId --question` and end your turn.
  To hand work out ("post this Short", only when the user asks or agrees):
  `a2a.peers` lists who's running and their skills, `a2a.send --peerId=delegated
  --skill=social --text="…" --files='["/abs/export.mp4"]'`; the result lands in
  your feed (`a2a.task` to check). `a2a.tasks` lists jobs you were handed. The
  owner can switch incoming jobs off (`agent.persona-set --acceptAgentTasks=false`).
