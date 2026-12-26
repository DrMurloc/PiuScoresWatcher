# PIU Scores Watcher — the capture app for PUMP IT UP RISE

Status: **the MVP shipped as v0.1.0 from one pull request, #8** (merged 2026-09-24, D33). The reader reads every
one of the owner's result screens and reconciles them; the client posts; the tray app captures the game window once
a second while RISE runs and reads every F12 screenshot Steam writes, posting each reconciled play once; bulk
capture reads Warm Up's song list. The testers' first evenings (2026-09-24/25) and what they led to are D66–D73, on
their own pull request. Who ends a session, and so when its card posts, is D74–D83 (2026-09-26), on another;
Perfect Games read off every row of the list, with a sound of their own, are D84–D88.
Phase 2 of PIU
Scores' RISE plan
([rise.md](https://github.com/DrMurloc/PumpItUpScoreTracker/blob/main/docs/design/rise.md) §8): phase 1 added
RISE as two mixes with the v2 plays write this app posts to; phase 3 (boards and PUMBILITY) is the site's.

Owner decisions are marked **(owner, date)**; the rest are decided unless he objects. Open questions are §9.

---

## 1. What it is

A Windows tray app. Install, paste the PIU Scores token, pick how it watches; then it sits in the tray, wakes
when RISE starts, reads each result screen, posts the play, and a toast confirms it. The bar is the Warcraft
Logs uploader: install → sign in → forget it.

RISE writes a play down in exactly one place, the result screen (saves encrypted, no API, no Steam
leaderboards — rise.md §1), so the screen is what gets read. Two ways to see it:

- **Game-window mode** — capture the RISE window once a second while the game runs; a few-pixel check says
  whether it is a result screen; only then is it read.
- **Steam-screenshot mode (F12)** — watch RISE's Steam screenshots folder and read each new file. Costs
  nothing during play; the player presses F12 on the result screen.

## 2. Decisions

- **D1 (owner, 2026-09-22). Its own public repo**, `DrMurloc/PiuScoresWatcher`, MIT. It shares PIU Scores'
  conventions and none of its code: a partner tool that talks to the public API.
- **D2 (owner, 2026-09-22). Auto-post with a toast.** No review queue in v1; a "hold for review" setting is
  cheap to add later if players want it. The checksum (D10) is what makes auto-post safe.
- **D3 (owner, 2026-09-22). No overlay.** Not an injected one (hooks the game's renderer, costs GPU every
  frame, anti-cheat-adjacent, fragile across patches) and not a transparent always-on-top window (borderless
  only). Feedback is a toast, a sound, and the site. A tiny always-on-top status *pill* — a plain window in a
  corner — is a later option for people who want in-game confirmation; it is not an overlay.
- **D4 (owner, 2026-09-22). Signed with Azure Artifact Signing** (Trusted Signing until Microsoft renamed
  it). The release workflow signs when the account's variables exist and releases unsigned until then
  (HOW-TO-RUN §Signing); it runs in the `release` environment, the one exact subject the Azure sign-in
  trusts. The account is the owner's: an individual validation, US and Canada only, with his legal name on
  the certificate; he lifted the Azure read-only rule for the setup on 2026-09-24.
- **D5. Two modes, both on by default.** Game-window and F12; a screen seen by both is one play (D11).
  Low-power machines use F12 alone.
- **D6. A tray app that starts with Windows** — default on, shown on the first-run screen, a toggle in
  settings. Default-off's failure mode is an hour of unrecorded plays. Asleep, it checks every few seconds
  whether a RISE window exists; it wakes when one does and sleeps when it goes. No Steam launch-option trick.
- **D7. .NET 10 + WPF, Windows only.** .NET 10 is the current LTS, the site is on it, .NET 8 leaves support
  in November 2026. WPF's Fluent theme makes a settings window presentable with no UI library. Avalonia is the
  cross-platform route if Steam Deck demand appears (§9).
- **D8. Velopack + GitHub Releases.** One-click per-user install, delta updates, the .NET Desktop Runtime
  bootstrapped by the installer (framework-dependent build). The app checks for a newer release at start-up,
  downloads it in the background and applies it on the next launch — RISE patches monthly and a moved layout
  must be fixable without a support thread.
- **D9. The token is pasted from `/Account` in v1.** A "link this device" flow (the app opens the browser,
  the player clicks Approve) is a site change for later.
- **D10. Two checksums, one authority.** The reader's output must recompute to the score on screen before it
  leaves the machine, within the point the game's own arithmetic can land off the formula (D57); the server
  recomputes again, with the same point, and answers `400 judgments-do-not-reconcile` otherwise. The
  three scoring rules are **copied** from PIU Scores with the site file cited, pinned by the owner's verified
  screens — never a shared package, never a reference to the site's code.
- **D11. Dedupe by content and time.** A result screen stays up as long as the player leaves it; the same
  reading within a window is one play. Both modes feed one deduplicator. The server is idempotent on play
  time as a second net.
- **D12. Everything on disk lives under `%APPDATA%\PiuScoresWatcher\`**: settings (never the token), the token
  DPAPI-encrypted on its own, seven days of logs, and the screens the reader could not read, kept for review. Not
  `%LOCALAPPDATA%\PiuScoresWatcher\`: that is Velopack's install folder, replaced whole on every install and
  removed on uninstall, so a reinstall would sign the player out and lose their settings (found 2026-09-23,
  ratcheted). No telemetry (PRIVACY.md).
- **D13. The reader fails loud.** An unreadable screen is saved and surfaced; nothing is guessed, nothing
  partial is posted. A failed screen becomes a fixture (with the player's ok) before the fix is written.
- **D14. ~~English only in v1.~~ Superseded by D58** (owner, 2026-09-24): the watcher speaks the site's
  languages. Every English string is the owner's copy (CONTRIBUTING §6).
- **D15. The layout decides the mix.** Warm Up / Division screens post to `rise`, Arcade Station screens to
  `riseArcade`; a Challenge result — a division badge where the song title goes — is an aggregate and is
  skipped.
- **D16. `source` names the mode**: `watcher-grab` or `watcher-f12`, so the site can weigh the two if their
  readings ever differ (F12 files are JPEG; captures are lossless).
- **D17. Core is headless** (no OS target, no UI/Windows/Velopack reference — ratcheted); every Windows API
  sits in App behind a Core port. A fixture screenshot is a unit test on any machine.
- **D18. A result screen is recognised by its five judgment labels.** PERFECT blue, GREAT green, GOOD yellow,
  BAD magenta, MISS red, each at a fixed place on each layout; a frame is a result screen of that layout when
  every label shows (the fixtures score 0.36 and up per label, everything else scores zero). The two layouts —
  "DANCE GRADE" for Warm Up and Division, the arcade's own screen for the Arcade Station — are told apart the
  same way and decide the mix (D15).
- **D19. Numbers are read by template matching, never OCR.** Each field sits at a fraction of the frame
  (measured at 1080p, proven at 720p); its ink is cut into glyphs by column projection; a glyph reduced to a
  12×20 bitmap is the character of its most similar template of a compatible shape, or unread. The templates
  are the owner's screens plus the game's own number sprites (the DANCE GRADE score, the Arcade Station's score
  and stepball digits), generated by `tools/reader-lab` into `templates.json`. Held-out evaluation: every
  DANCE GRADE screen reads with any screen removed from training; the Arcade Station's judgment font has seen
  five results, and its one `5` came from the owner's first test loop (§9).
- **D20. Chart type comes from colour, level from digits.** The DANCE GRADE badge is red for 5K SINGLE and blue
  for 6K DOUBLE (the game's caption for the half-double); the stepball is red SINGLE or green DOUBLE. A screen
  with no badge is a Challenge aggregate and not a play. The grade is not read: a grey sticker (no saturated
  bright pixels, and no blue left in its corner, D91) is the broken marker, and the grade for the toast follows from
  the score.
- **D21. The checksum is exact on the score and a hundredth loose on accuracy.** The score recomputes in
  integers from the five counts and max combo; the accuracy the screen shows must land within 0.01 of the one
  the judgments make, because the game truncates a floating-point value and prints 96.83 for an exact 96.84.
  Accuracy is compared by its digits (the '.' is too small to segment, the '%' sometimes splits).
- **D22. A frame that reads but does not reconcile is "not yet", not "wrong".** The numbers land in two beats —
  judgments, then a score that counts up for about two seconds — so the watcher keeps reading until a frame
  reconciles (the window source, D28), and a fixture of that kind (`unsettled`) pins the refusal.
- **D23. Fixtures carry the player card blacked out**, always, by the lab (owner, 2026-09-22). The card is the
  only personal thing on a result screen and no field the reader uses is near it.
- **D25. One play per request, posted as read.** `ObservedPlay` is a complete, reconciled reading plus the
  title the OCR read plus the clock; the award is never claimed (the server derives it), `recordBrokenAsBest`
  is never sent (the mix's default). `source` is `watcher-grab`, `watcher-f12` or `watcher-replay`. The chart
  type goes as the enum name (`Single`, `HalfDouble`, `Double`) and the title as read: the server matches the
  song name exactly, case-insensitively, on the mix — a title the OCR garbles is a 404, never a wrong chart.
- **D26. Every answer the server can give is an outcome, not an exception.** Recorded, Refused (a 400 with its
  problem slug — `judgments-do-not-reconcile`, `played-at-invalid`, …), SongUnknown (404), Unauthorized (401),
  RateLimited (429 with `Retry-After`), Failed (anything else, including no network). Each carries what a toast
  needs; the toast copy itself is the owner's and arrives with the settings window.
- **D27. The token is DPAPI at rest, and an environment variable is the only other way in.** `token.bin` is
  encrypted for the Windows account; `PIUSCORESWATCHER_TOKEN` stands in for it during development (never
  persisted), which is how `--replay` posts to a local site before the settings window exists. The token is
  sent as the Basic password with a throwaway username, exactly as the site documents.
- **D28. Game-window mode copies the window with `PrintWindow`, not the Graphics Capture API.** Once a
  second while a `PUMP IT UP RISE` process has a window, its client area is rendered through DWM
  (`PW_RENDERFULLCONTENT`) into a bitmap — a CPU copy of one frame, a few milliseconds, no border drawn
  on Windows 10, no Direct3D interop, and nothing but that one window ever captured. A frame identical
  to the last (a sparse pixel fingerprint) is skipped before the detector sees it. If a player's setup
  comes out black (exclusive fullscreen), Graphics Capture is the fallback to add then, not now. Exclusive
  full screen turned up on 2026-09-28, and the owner kept this capture and had the watcher say so (D89).
- **D29. Handled once per ten minutes, keyed by the numbers.** A play is remembered when it is posted or
  kept for review — never when it was merely "not yet" — so the window's once-a-second view of the same
  result screen costs a detect and a read and nothing more, and OCR runs once per play. The key is mix,
  type, level, judgments, max combo, score and the broken flag; the title is left out because OCR may
  spell it differently between frames. The ten minutes are for a second look — the F12 of a screen the
  window already read — not a clock on the screen in view: from the window, a play is handled once per
  visit to its result screen however long the player leaves it up, and a screen that cannot be read at all
  is kept once per visit, not once a second (bug check, 2026-09-24). A visit ends at the first frame that is
  not a result.
- **D30. A window frame that does not reconcile waits; a screenshot that does not is kept.** The window
  brings a new frame every second, so "not yet" is right there; an F12 file is final, so the same
  frame is saved under `failed\` with why. A title the OCR cannot read is kept either way.
- **D31. Failed screens are a PNG and a JSON note** — the frame as captured, and why it failed with what
  was read — under `failed\`, until the player deals with them in the review dialog.
- **D32. F12 folders are found, not asked for.** `HKCU\Software\Valve\Steam\SteamPath` gives the Steam
  root, every numeric folder under `userdata` is an account, and RISE's screenshots sit at
  `760\remote\2756930\screenshots` under each; the settings' folder override replaces the lot. A file is
  read once its size has held still and it opens, because Steam writes the JPEG in steps. Steam makes the
  folder with a player's first F12 in RISE, so one that is not there yet is looked for every five seconds and
  what it holds when it appears is read; a file that will not decode is logged and passed over (bug check,
  2026-09-24).
- **D24. WorldMax is skipped, and no station has a stage-break result screen.** WorldMax ends on a mission
  summary without the five counts, so it cannot be posted and never detects; a broken run in the Arcade Station
  never reaches a result, and in Warm Up the grey grade is the whole story. `isBroken` is the grey sticker,
  corner included (D91).

- **D33 (owner, 2026-09-23). One pull request for the MVP.** Everything through `v0.1.0` lands on #8 and the
  owner tests it once, installed, at the end (§6) — not a PR or a loop per piece. Dependabot follows suit: one
  combined pull request a month for NuGet and the workflow actions together, every update type, CI as the check.

- **D34 (owner, 2026-09-23). The icon is the PIU Scores arrow** — the site's favicon. The only copy is 77×77, so
  the small sizes (16–64, the tray's among them) are cut from it directly and the large ones (128, 256) upscaled;
  a bigger original would sharpen those.
- **D35 (owner, 2026-09-23). Every notification can be turned off** — all at once, or kind by kind: every
  recorded play, a play PIU Scores didn't take, a screen that couldn't be read, the token stopping working, an
  update. All on by default (D2). With them off, the tray menu's status line and the settings window still say
  when something is wrong.
- **D36. Every string a player reads lives in one file, `src/PiuScoresWatcher.App/Copy.cs`**, in English. XAML
  binds to it (`{x:Static}`) and code formats through it, so the owner changes the copy in one place. **The mocks'
  wording is approved copy** (owner, 2026-09-24: approving the mocks approved their words, D37); a line written
  since is called out in its PR. Ratcheted: no literal text in XAML, and every line has its translations (D60).
- **D37 (owner, 2026-09-23). The mocks are iteration 1's contract**, with D34, D35 and one cut: the review
  dialog shows the file rather than sending it (there is nowhere to send one yet), so the couldn't-read toast's
  buttons are Review and Ignore.
- **D38. A play the site didn't record is kept for review, whatever the reason** — refused, unknown song, the
  token, a rate limit, no network — so a failure never loses a play silently; the review dialog shows each with
  its reason. A retry button comes after the MVP.
- **D39. First run opens whenever no token is stored**; after that the watcher starts in the tray. Done
  connects a token that was pasted but never connected, and stays open with the reason when it does not
  connect (bug check, 2026-09-24: paste and Enter used to close into a watcher with no token). A second
  launch asks the running one to open its settings (a named event), and a notification's click reaches the
  running one too. A replay is a command and runs beside a running watcher.
- **D40. Start with Windows is the per-user Run key**, written only for an installed copy (never a dev build),
  following the setting (default on, D6), and removed with the notification registration by Velopack's
  uninstall hook.
- **D41. A notification's grade and award follow from the numbers**: RISE's nine-grade ladder and three marks on
  `rise`, the Phoenix 2 ladder and the eight plates on `riseArcade`, copied from PIU Scores (`PhoenixLetterGrade`,
  the `PhoenixPlate` tolerances, `AwardSets`) with the site file cited. A broken play shows its grade and no award.
- **D42. "Updated" comes from the version the settings last saw**, not from Velopack's update hook, which runs
  before any window can exist. Pause lives in memory: a relaunch watches again.
- **D43. Why a frame was kept is a closed list** (`KeptBecause`: four ways a screen can't be read, six ways a read
  play isn't recorded, "not connected" among them), so the review window's sentence for each is copy (D36) and the
  free-form detail stays in the note and the log. The pipeline reports every unrecorded play with the play; the App
  decides what that shows — a token outcome is the token's notification and its switch, the play still lands in
  Recent. With no token stored nothing is sent: the play is kept as "not connected", not as a rejected token.
  Notifications sit under Recent in the settings window, so the list a player opens it for stays in view.
- **D44 (owner, 2026-09-23). A dev run points at the local site and keeps its own data.** The launch profile makes
  F5 and `dotnet run` talk to the site's local Aspire run (`https://localhost:7144`, the site's own launch
  settings), with a second profile for production; the app itself still defaults to production, and an installed
  copy never reads a launch profile. A run aimed at any site other than production keeps its settings, token, logs
  and kept screens under `%APPDATA%\PiuScoresWatcher\dev\<host>-<port>\`, takes its own one-copy lock, and names the
  site in its title and tray tooltip — so it runs beside the installed copy and never touches its token.

**Bulk capture** — every best a player already has, from RISE's song list, without replaying anything (owner,
2026-09-23; mocks: https://claude.ai/artifact/GNA8brvdiEB3aEbnFoXVzf, approved with "get it in").

- **D45 (owner, 2026-09-23). Warm Up's song list only, in v1.** The Warm Up song list shows the selected chart's
  BEST SCORE, ACCURACY, MAX COMBO and grade. The Arcade Station's list shows the best score, grade and plate, but
  its plate is a game bug — stale or blank as the selection moves (Ugly Dee D18 at 988,166 showed two plates two
  seconds apart; the owner has reported it) — so the Arcade Station waits.
- **D46 (owner, 2026-09-23). A capture is a play, the way a Phoenix first import is**: the same write, the same
  Discord cards, highlights and sessions. It carries no judgments; "judgements should never be mandatory", so the
  site makes them optional on the plays write (a site change on its own PR). One capture per request, like a live
  play — no batching: a first import's card truncates, and the site's sittings group a run. A capture is always a
  pass; the owner has never seen a failed best on the list.
- **D47. What a capture reads.** The song (Windows OCR, matched against the site's chart list, D49), the chart
  type (the lit 5K SINGLE or 6K DOUBLE tab), the level (the lit box) and the best score. The grade badge is the
  check: it must be the grade the score earns, compared against the nine RISE grade sprites, or the frame goes to
  review. Accuracy and max combo are neither sent nor used: the list's figures do not always come from the
  best-score play (Aragami S19 shows 971,789 beside 97.95%, which no one play can score), so they check nothing.
- **D48. A capture is taken once the panel has read the same for half a second**, sampled five times a second
  while a run is on. The wait rides out the panel changing between charts; a panel that lingers on the previous
  chart's numbers longer than that is the one risk the owner's test pass watches for (the Arcade plate bug says
  the game can lag). The panel is known by its numbers and by the lit song's jacket in the list on the right (bug
  check, owner's go 2026-09-24): two songs in a row can show the same level, score and grade — every 1,000,000 is
  an SSS — and the panel's own title sits over the song's video, while the jacket holds still.
- **D49. A run starts by fetching the mix's charts and the player's bests** (`GET api/v2/charts`, `GET
  api/v2/players/{id}/scores`). Only a capture above the stored best is sent; the rest are "already there". The
  title is matched against the chart list — case, spacing and punctuation ignored, and O/0, I/l/1 and S/5 misreads
  forgiven, among the songs that have the lit chart — so what is posted is the catalog's own spelling. Live result
  screens use the same match whenever the chart list is loaded; without one they post what the OCR read, as before.
- **D50. Feedback is sound**: a chime for sent, a tick for already there, a low tone for a panel that could not be
  read or a capture PIU Scores did not take. The tones are synthesized, no audio files; one switch turns them off.
  The first play test (2026-09-24) could not hear the mock's soft beeps over Warm Up's song previews, so they
  were remade sharp-edged and bright (a snap and a ding, a click, a buzz) and as loud as a WAV goes without
  distorting — 11 to 23 dB louder; the watcher's own slider in Windows' volume mixer turns them down.
  No notification during a run; one summary when it ends, with its own switch (the seventh kind, D35); one line in
  Recent per run.
- **D51. A run starts from the tray or settings, through a window** that explains the keys every time and says
  how many bests PIU Scores already has. It ends when the song list has been gone from the game window for thirty
  seconds (a song started; D90), when a result screen appears, when RISE closes, when the list never shows in ten
  minutes, or from the tray or settings. A run looks at the game window, and reads Steam screenshots (D90), whatever
  the watching mode, and overrides a pause while it is on: starting one is the player asking for exactly that.
- **D52. A capture's `source` is `watcher-songlist`**, so the journal and the Undo page name it; it is dated when
  it is read, like a first import. F12 works during a run too: a Steam screenshot of the song list is read the same
  way, without the half-second wait — a file is already still. In full screen it is the only way (D90).

**Reading titles** — found by the bulk capture smoke, 2026-09-23: Morrighan's title on the song list read as nothing.

- **D53. Windows OCR reads the title from a soft white-and-colourless mask at its 1080p size** (`TitleInk`). A
  title is white wherever it sits — the yellow bar, the Arcade Station's blue band, a jacket on the song list — so
  a pixel's ink is how bright it is times how colourless, graded rather than cut, and the region is scaled to what
  it measures on a 1080p screen. The old preparation (anything brighter than 200 is ink, then doubled) let bright
  colours in the art through, and at double size Windows OCR returned nothing for short titles (4NT, 86, 1948,
  KUGUTSU) even on a clean page. Over the fixtures, through `--replay` (`tools/reader-lab/titles.py`): 13 of 38
  titles read exactly and 26 of 38 matched the chart list before; 33 and 36 after. Cynical and one Aragami still
  read as nothing and go to review.

**The second loop evening** (owner, 2026-09-23, "definitely seeing some scores missing"): six of a dozen plays
never reached the site, and two stepballs were read at the wrong level.

- **D54 (owner's go). A window result that never reconciles is kept.** The game window used to call such a
  screen "not yet" for as long as it stood there, so a misread number — the Arcade Station's first 5, read as a
  6 — vanished without a word unless the player also pressed F12. Now it is kept for review, with the same
  notification an unreadable screenshot gets, once its numbers have stood still for three seconds and still
  disagree, or when the screen goes away before they ever agreed. On one visit to a result screen the first frame
  that reconciles speaks for it (owner, 2026-09-24, from the bug check): a frame before or after it that disagrees
  or will not read is the same screen misread — the video behind the Arcade Station's numbers, numbers still
  landing — and is dropped, not kept. A frame that will not read waits the same way. A play a screenshot already
  kept is not kept twice.
- **D55 (owner's go, "the 8 6 review/fix"). The title is tried up to four ways, and the chart list decides.**
  Windows OCR returned nothing for VANISH, D and 8 6 on clean pages. The page now carries a margin of paper
  (`TitleInk.Pages`), and the reader tries, in order, the page at the 1080p size, at twice that, with wide gaps
  between letters closed up (8 6 is two lone characters to Windows until it is one word), and closed up with
  the strokes thinned (Warm Up's song list sets 8 6 in heavy outlined type) — stopping at the first reading
  that names a chart. The chart list also accepts a reading with a piece missing or extra when it fits one song
  alone: "• Alice In Wonderworld" is *K.O.A : Alice In Wonderworld*, "O/ox (Percent X)" is *%X (Percent X)*.
  Over the 50 fixture titles through `--replay`: 43 read exactly at the first attempt (33 before), 49 match the
  chart list at some attempt. **D** — a one-letter title — is the one no attempt reads; it goes to review.
- **D56. On the Arcade Station the note count decides the chart.** The stepball read 12 as 18 (8 6) and 18 as
  13 (%X) — once from a screenshot, once from the window — and the level is outside the checksum, so a misread
  could have filed a score on a chart the player never played. A full play's judgments add up to the chart's
  note count, which PIU Scores knows for 1,969 of the Arcade Station's 2,460 charts: the chart must have that
  many notes; when the level read has not, the song's chart that has is the one posted; when the title matches
  no chart at the level read, the charts with that many notes are searched instead; and a play no chart of its
  song adds up to is kept for review (`ChartDisagrees`), never posted. A broken play is not checked — it may not
  add up. Warm Up's charts carry no note count on PIU Scores yet (0 of 2,992), so a Warm Up level is taken as
  read; its level digits have not been misread. A play is also recognised as the same play from both sources
  whatever level each read, so one play is never posted twice.
- **D57. The checksum allows a point.** VECTOR's 528/44/13/2/29 with a combo of 122 makes 901,012.99 by the
  formula, and the game prints 901,013. PIU Scores already allows the point (its formula matched 2,268 of 2,277
  real judgment-carrying records exactly); the watcher refused the play. A misread count moves the score by
  far more than a point, so the checksum still catches every one.

**Languages** (owner, 2026-09-24: "we want to support all the languages we support there", a picker "with
'Machine Default' as default", "don't worry about murloc", then "get them all localized").

- **D58 (owner, 2026-09-24). The watcher speaks PIU Scores' languages, less Murloc**: English, Español (México),
  Español (España), Português, 한국어, 日本語, Français and Italiano — the site's `SupportedCultures`, in its
  order, each named in its own language. Replaces D14.
- **D59 (owner, 2026-09-24). Language is the last section of settings, and Machine Default comes first.** Machine
  Default is where every player starts, and it is stored as no choice at all. It follows Windows' preferred
  languages in order, each placed the way the site places a browser's: an exact match, else the language's
  default region — Spanish from anywhere but Mexico is Spain's (the site's own ruling, 2026-08-03), French is
  France's, Portuguese is Brazil's — and English when none places. Picking a language redraws the settings
  window on the spot and relabels the tray menu, and every notification after it speaks it; nothing restarts
  and watching never stops. Other windows follow the next time they open; first run follows Windows and has no
  picker.
- **D60. English is the key, as on the site.** A translation is an entry in `Resources/Strings.<code>.resx` keyed
  by the English line verbatim, so a rewritten line is a new key and the tests fail until every language has
  it. Copy.cs is the only English — there is no English resx; the ratchets read the keys out of Copy.cs. The
  site's rules come with it: keys in alphabetical order (`OrdinalIgnoreCase`, so two branches' new keys never
  meet at the end of a file), and no two keys that differ only by case (MSBuild's resource compiler keeps one
  and drops the other without a word). One rule is the watcher's own: a translation keeps exactly the `{0}` holes
  and `{KEY}` key caps its English has. A section label is its word upper-cased in code (`ACCOUNT` is
  `Account`), which also keeps it from twinning with the same word elsewhere. The game's own labels (`5K S18`,
  `Arcade 10K D23`) are marked `Verbatim` and never translated; grade letters come from Core and are not copy.
  Arch-test enforced, `TranslationTests`.
- **D61. Numbers, dates and plurals follow the language; the log stays English.** A score, a time and a date are
  written in the chosen language's formats, as on the site, and a count picks its form by the language's rule
  (French and Portuguese count 0 as one). A log line is written in English whatever the player reads, so a log a
  player sends is readable. Reading titles never changes: Windows' English OCR, whatever the language (D55).
- **D62. The site's glossaries are the vocabulary — linked, not copied** ([LOCALIZATION.md](../LOCALIZATION.md)).
  The site's repository is public, each glossary runs 250 to 880 lines of mostly site words, and a term a player
  meets on both must not drift apart: 채보 for a chart, 퍼펙트 게임 on a Korean plate, and each language's
  register — Korean's formal 합쇼체, Japanese です/ます, `tú` in Spain, `usted` in Mexico (the site glossary's
  documented register; its open tú/usted fork is the site's to settle), `você`, `vous`, `tu`. The watcher's own
  words — capture, screenshot, the game window, the tray, the token, review, the three sounds, Machine Default —
  are LOCALIZATION.md's table. The translations are Claude's, as the site's are.

**Sounds while playing** (owner, 2026-09-24: "By default, we should play the sound used in the bulk-capture flow
for 'your score was submitted' when a score is captured during normal play. Make that toggleable off. Also include
the invalid vs failed noises").

- **D63 (owner, 2026-09-24). A play makes a sound too, on by default**, with one switch in settings (Watching,
  "Sounds while playing") apart from bulk capture's own (D50). The sound plays whatever the notification switches
  say: Windows' do-not-disturb rules often hold notifications back while a game runs full screen, so the sound is
  the feedback that reaches a player mid-session.
- **D64. Bulk capture's three sounds, one meaning each.** The chime: the play is on PIU Scores (Level up for a Perfect
  Game, D87). The low tone: the
  screen couldn't be read — in time to press F12 again while it is still up. The tick: it was read, and PIU Scores
  didn't take it (refused, unreachable, the token). A play's notification goes silent when its sound plays, so a
  play makes one sound, not two, and a screen seen twice makes none the second time. A bulk capture keeps its own
  meanings (D50).

**How it works** (owner, 2026-09-24: "before I see [the token] I'd want a breakdown on 'here's how this tool
works' … how it's designed for simplicity"; mock https://claude.ai/artifact/NbD2wswGfMR5LqGRoY3tW7, approved with
"build it out").

- **D65 (owner, 2026-09-24). First run opens on "How it works"**: what the watcher does — it sees the result
  screen, checks the numbers, records the play — and how it stays out of the way, before any token is asked for.
  "Set it up" turns the page to the three steps (D39). The mock's words are the copy. The page shows whenever first
  run does, and nowhere else.

**The first tester** (2026-09-24/25; owner's go on the plan, 2026-09-25): two evenings of bulk capture at
3840×2160 sent 1,531 bests and kept 169 song lists. Every level, score and grade read at 4K; 168 of the kept screens
were the title, and one a connection that dropped (its chart went up on the next pass). None of the sent bests looks
filed on the wrong chart.

- **D66 (owner's go, 2026-09-25). The title is read from the lit row in the list first, then from the panel.**
  The panel's title is a ticker: a title too long for the panel — about 24 characters, 28 of Rise's 421 songs —
  scrolls out to the left and comes back in from the right, and the reader saw windows of it ("wanna go to the
  moon pali", "he Lazy Dog"): 102 of the kept screens. The lit row's title box holds about 37 characters in smaller
  type, and only two titles are longer (The Quick Brown Fox Jumps Over The Lazy Dog; Vanish 2 - Roar of the
  invisible dragon), so every other title sits still there. The row keeps the lit song in its fourth place like the
  jacket (D48), on all 169 of the tester's screens. The panel stays the second place to look, its box now short of
  the card's white edge, which Windows OCR took for a letter: 8 6 reads on the panel since.
- **D67 (owner's go, 2026-09-25). A short title is also tried as its own ink three times over.** Windows OCR returns
  nothing for B2, D, N and Dr. M on every page D55 tries, and reads them off a page of the title repeated ("B2 B2
  B2"), at two spacings because one of them reads B2 as 82; such a reading counts only as one word three times. A
  title under four letters matches the chart list exactly or not at all: one letter off is every other short title,
  D for N. This closes §9's one-letter titles.
- **D68 (owner's go, 2026-09-25). A title that runs into the right edge of its box is the start of a longer one.**
  A scrolling title at rest, or coming back in from the right, is cut at the box's edge, so it names a chart only
  as the beginning of a longer title — never as a whole title it happens to spell: "Love is a Danger Zone(Cr" is the
  Cranky Mix and never Love is a Danger Zone, and both have an S17. The tail of a title scrolling out to the left
  does end where the title ends, so a reading that could be the tail of a title long enough to scroll in that box
  names nothing: "Pumping up" is the end of The People didn't know "Pumping up" as much as it is Pumping Up.
- **D69 (owner's go, 2026-09-25). While the panel holds, a title that names nothing is read again**, frame by frame,
  for up to two seconds before the chart is kept — the ticker shows another window each time. A chart kept once in a
  run is not kept again: the tester's `failed\` folder reached 790 MB of 4K frames in an evening, one chart kept
  eight times. A chart the list is left on while its title still names nothing is kept as the run last saw it.
- **D70 (owner's go, 2026-09-25). A title that names a song on PIU Scores' list, just not at the lit chart, has its
  own reason**: "PIU Scores doesn't list this chart, so nothing was sent." The site's list is what is wrong there.
  35 of the kept screens were seven songs the community sheet behind the Rise catalog has at other levels than the
  game (Elysium, Pavane, Annihilator Method, L (PIU Edit), The De[i]fied, Can I friend you on Bassbook? lol) or not
  at all (Festival of Death Moon); the correction is a hand-run SQL script for the site, like the catalog itself
  (rise.md §11.3).

What D66–D70 make of the tester's 168 kept song lists, through Windows OCR and PIU Scores' Rise list as it stood, on
the one frame each was kept from: 131 of the 133 whose chart the list has now name it, and none names another; the
two left are The Quick Brown Fox caught mid-scroll in both places, which is what D69's second look is for. 26 of the
35 the list lacks now say so; the nine that don't are Festival of Death Moon, a song the Rise list has no chart of at
all. `titles.py` over the fixtures: 49 of 62 titles read exactly at the first attempt, all 62 match the chart list.

**The second tester** (2026-09-25, 1920×1080): 807 bests sent and 45 song lists kept, every one the title again. D66–D70
make 26 of the 30 whose chart the list has name it, none another; the other four are The Quick Brown Fox mid-scroll
(D69). The other 15 are the same Rise list errors as the first tester's, which the SQL covers. Between them the two
testers sent 2,338 bests and not one half-double: D71.

**6K DOUBLE** (owner's F12s of the song list with 6K DOUBLE lit, 2026-09-26; the owner's yes to D72 and D73 the same
day).

- **D71. 6K DOUBLE's tab is lit blue.** On Warm Up's song list the lit tab's border and caption are orange on 5K
  SINGLE (a hue of about 23°) and blue on 6K DOUBLE (about 201°); an unlit tab is grey, with no colour at all. The
  detector looked for orange on both, found no tab lit on 6K DOUBLE, and so saw no song list: the second tester's two
  and a half minutes on 6K DOUBLE did nothing, and nothing was kept to say so. Each tab is now checked for its own
  colour. The lit level box is yellow on both, and the best, the badge and the title sit where 5K SINGLE has them; the
  owner's three F12s (a best, no best, a box further right) are the fixtures. Closes §9's 6K DOUBLE.
- **D72 (owner, 2026-09-26). A song list the watcher sees and can't place is kept once a run, with the low tone.**
  Seen: the WARM UP banner, and a tab or a level box lit. Placed: exactly one of each. From the window the list has to
  stay unplaced for two seconds, longer than a highlight takes to move between two boxes; a screenshot is kept at
  once. It is kept the first time in a run and the run says nothing more about it: "The watcher couldn't tell which
  chart was selected, so nothing was sent." D71 failed silent, against D13; the next one like it says so the first
  evening. While such a list is on screen, the run doesn't end for the list being gone.
- **D73 (owner, 2026-09-26). A played chart PIU Scores doesn't list says so.** A result whose title names a song the
  chart list has only at other charts (D70) is still posted, in the list's spelling (D49) — the list may have been
  corrected since the watcher loaded it — and PIU Scores' 404 then reads "PIU Scores doesn't list this chart. Not
  recorded." and, in review, "PIU Scores doesn't list this chart, so it wasn't recorded.", where it used to blame a
  misread title.

**Sessions** (owner, 2026-09-26: "I want to change the default to just be 'when the game closes', with an X minutes of
inactivity as opt-in option", then the two "can both be selected (and technically neither)"; mock
https://claude.ai/artifact/Sej2vgVep3tVkPYdHJ4JZ3; the site's contract, handed over the same day; "Get it all in").

- **D74 (owner, 2026-09-26). The watcher decides when a session ends.** PIU Scores ended a session 15 minutes after
  its last play (rise.md D21), so a dinner break split an evening in two and the last card came a quarter of an hour
  after the player stopped, RISE open or not. On RISE the site now keeps a play in the open session on its mix for up
  to four hours and ends a session when the watcher says so, one call per mix (§4). The setting stays on the PC: the
  site never learns which one the player picked.
- **D75 (owner, 2026-09-26). Two switches: When RISE closes, and After N minutes without a play.** The first is on
  and the second off by default. Either, both or neither can be on: with both, whichever comes first ends the session;
  with neither, the watcher never ends one. They are their own section, Sessions, under Watching; first run doesn't
  ask.
- **D76 (owner, 2026-09-26). Four hours without a play ends a session whatever the switches say.** It is PIU Scores'
  own fallback, a net for a watcher that crashed or never came back, not a setting, and the note under the switches
  says so. A watcher-side limit longer than that would never fire, so there is none.
- **D77. A session is every mix the watcher posted to since it last ended one**, and ending it is one close per mix: a
  night on Warm Up and the Arcade Station is two sessions and two cards, ended together. "Without a play" means without
  a play PIU Scores recorded, on either station.
- **D78. The minutes are 10, 15, 20, 30, 45 or 60, starting at 15**, the site's number until now, and picking one
  turns the switch on. With only the minutes on, closing RISE doesn't end the session: the watcher, still in the tray,
  ends it when they run out. The minutes don't run during a bulk capture, whose end ends the session (D80): a run over
  bests PIU Scores mostly has already can go ten minutes between new ones.
- **D79. When RISE closes, the watcher waits ten seconds and ends the session behind the last post**, long enough for
  Steam to finish writing an F12 of the last result and the watcher to post it. A close always waits its turn behind
  the frame being handled, so it never overtakes the post before it; a play the site records after a close starts a
  new session. RISE not running is a standing reason too: a session still open ten seconds after RISE closed — one a
  crash left open, or a late F12's play — ends at the next check.
- **D80. With either switch on, a bulk capture is a session of its own.** Starting a run ends the session the player
  is in, and the run's end posts the run's card, so a hundred bests don't crowd the evening's.
- **D81. With either switch on, quitting the watcher ends the open session, and so does Windows ending when the
  watcher catches it in time**: the watcher can't follow the session any further. If the last play is still being
  posted, the close waits a second and a half for it, and otherwise goes out at the next start, after that play has
  joined the session. A session a crash left open ends at the next start, when RISE isn't running or the minutes have
  run out.
- **D82. A close is written down before it is sent, and one that didn't get through goes out again.** No network, the
  site down, a rate limit or a refused token leave it owed, sent again at the next check (every 30 seconds, doubling to
  five minutes while it keeps failing) or the next start; a `400`, or a `404` from a site without the close, is final.
  Each close gives up after three seconds, so a site that hangs can't hold the capture loop, and with it a result
  screen, for long. A close still owed four hours after its session's
  last play is dropped unsent: the site has ended that session itself, and a late close could only end a newer one. It
  is kept in `session.json`, beside the settings. Disconnecting forgets it all: those sessions belonged to the token
  that left.
- **D83. Nothing new to look at.** No notification, tray line or Recent entry: the session card on PIU Scores is the
  feedback.

**Perfect Games from the bars** (owner, 2026-09-26: "bulk upload PGs based off the little gold bars beneath the song
entry in warm up mode … You don't need to highlight it", and "a special sound effect for PGs being captured"; the
candidates https://claude.ai/artifact/ETgkSbTPRtRat9Rzium6T9, picked with "I like Level up"; "get it in").

- **D84 (owner, 2026-09-26). A Perfect Game is read off every row of Warm Up's song list, lit or not.** Under each level
  in a row the game draws three bars, lit gold from the left for the chart's best mark: No Miss lights one, Full Combo
  two, a Perfect Game all three. A Perfect Game scores 1,000,000 by the formula, so three lit bars are a whole capture,
  the chart and its score, and PIU Scores records a million sent without judgments as a Perfect Game (its API.md,
  2026-09-23): the capture is D46's, at 1,000,000. The other two marks don't pin a score, and the panel's figures don't
  always come from the play that earned a mark (D47), so they are read and never sent. On the 22 song-list fixtures every
  lit chart at 1,000,000 shows three bars and none of the ten lower bests does.
- **D85. How the rows are read.** The rows other than the lit one, six on screen with the lit song kept in the fourth
  (D66), once they have held still for half a second (D48's wait); a screenshot at once. They are taken up with the frame
  they held still in and acted on at the first frame the lit chart isn't making its sound or reading its title again,
  whatever the list shows by then, so moving on at the sound loses nothing (owner, 2026-09-26: "if i'm bulk uploading
  i'm gonna want to hit that button as soon as i hear that noise start"). The lit row is skipped: its
  yellow hides which of its places are empty, its chart is the panel's as before, and every song passes through the other
  rows as the list scrolls. A row's six places for a level sit right-aligned at fixed positions; a place holds a chart
  when each of its three bars is lit gold or unlit grey, the lit ones from the left, and is empty when none is either. A
  row with anything else in a place (moving, covered) is not read on that frame. Where all three are lit, the level is
  read with the panel's level templates and the row's title by Windows OCR, matched against the chart list at each of
  the row's Perfect Games' levels (D49, D68): a reading that spells a song exactly at one of them names it before a loose
  match at another, and the chart found names the song for the rest. 1,000,000 is sent when PIU Scores has less on that
  chart. A row is read once a run on each tab: it is known again by its jacket, within a few bits, and its Perfect Games'
  levels, so a song scrolling through six places costs one OCR. A Perfect Game sent is a play PIU Scores recorded, for
  the session too (D77). On the fixtures: 473 charts in the
  rows, none ambiguous, 118 of them Perfect Games, every level read.
- **D86 (owner, 2026-09-26). Only a Perfect Game the rows send is heard.** One PIU Scores already has, one whose title or
  level names no chart and one PIU Scores didn't take make no sound, keep no screen and count as nothing ("that would just
  be unnecessary noise"); the log has each. A post that failed for the network or a rate limit is tried again the next
  time the row settles in view. The lit chart keeps its three sounds (D50) and D69's keeping.
- **D87 (owner, 2026-09-26). A Perfect Game makes its own sound, Level up**, wherever it lands: from a row, as the lit
  chart's best at 1,000,000, and as a result screen's all-perfect play in either station, each under its own switch (D50,
  D63). It is a quick climb up the chime's chord landing on its top note with the octave ringing over it: 0.66 s, a
  little longer than the chime, and cut short by the next sound like any other. It replaces the chime for a Perfect Game
  (D64). A bulk capture's frame makes one sound, Level up when a Perfect Game went up and the lit chart's own otherwise;
  from the window the rows wait while the lit chart makes its sound, so both are heard (D85).
- **D88. The start window and the summary say so.** Under the steps: "Perfect Games don't need to be highlighted: every
  one on screen is sent once the list stops moving." Level up joins the sounds after the chime ("A Perfect Game, sent to
  PIU Scores."), the summary adds how many of the new bests were Perfect Games when any were, and Sounds while playing
  names it. New copy since the mocks (D36), called out in the pull request.

The bug check of the branch (2026-09-26) found four things, all fixed. After TAB the same rows, their marks alike, were
taken for done (the tab and the Perfect Games' levels now count in how the rows stand). A loose title match at a row's
leftmost level beat an exact one at another (Beethoven Virus -FULL SONG- over Beethoven Virus where the list lacks one of
the latter's charts). And, with the owner's go, rows that had held still were dropped when the list moved on at the lit
chart's sound, the moment the start window says to move (the check's sweep of three tester lists sent none of 26), and
their reads and posts could use up the lit chart's two seconds (D69): they now wait with their frame (D85).

**Full screen** (owner, 2026-09-28: "It doesn't seem to be working in full screen mode for screen capture"; then
"let's put a disclaimer on the 'capture mode' … that the game watching only works in windowed modes. We need to make
sure that bulk upload supports F12 image saves then"; the lines approved as written, "go for it").

- **D89 (owner, 2026-09-28). The game window is for RISE windowed; full screen is F12's.** RISE's full screen is
  exclusive: Unity's `ExclusiveFullScreen`, a topmost window over Direct3D's full-screen swap chain. There `PrintWindow`
  hands back black, or the last frame the compositor drew before the game took the screen over. The owner's own evening
  showed both halves: a result only F12 caught, and a bulk capture that went on "seeing" a still song list for three
  and a half minutes while a song was played. A probe on the owner's laptop (Windows 11, RISE on the discrete GPU, the
  panel on the integrated one) copied RISE in full screen while the song list scrolled, twelve looks per way:
  `PrintWindow` was black every time; Graphics Capture was live, borderless, its first frame about 5 ms after a session
  started; a GDI copy of the screen and DXGI duplication were live too, but they copy the screen, not the window, which
  PRIVACY.md rules out. The owner kept D28's capture and had the watcher say so rather than add D28's fallback: under
  the three ways to watch, in the first run and in settings, "The game window only works while RISE runs windowed, not
  in full screen. In full screen, use Steam screenshots." Nothing watches for full screen while RISE runs; the note is
  the notice. New copy since the mocks (D36).
- **D90 (owner's go, 2026-09-28). A bulk capture works from F12 alone.** A run reads Steam screenshots whatever the
  watching mode, as it looks at the game window whatever the mode (D51). Only the window starts D51's thirty seconds: a
  screenshot shows the list at one moment, and in full screen, where the window shows nothing, half a minute between two
  F12s ended the run and dropped every screenshot after it. A run the window never shows the list in ends when a
  result screen appears (an F12 of one), when RISE closes, or from the tray or settings; ten minutes without the list
  in the window or a screenshot still end a run that never began. Under the steps: "In full screen, press F12 on each
  chart, then wait for the sound", F12 drawn as a key cap. "It stops by itself when a song starts or RISE closes" stays:
  in full screen the song's result, F12'd, is where it stops. New copy since the mocks (D36).
- **D91 (owner's go, 2026-12-25). A grey F with its blue corner is a pass.** RISE's F is grey art, so D20's grey sticker
  called every passing F broken: PIU Scores held no passing play under 550,000 from the watcher, and Limbo Day, where
  the lowest pass wins, dropped them. A break takes every colour out of the sticker, the pale blue of its peeled corner
  included; the passing fixtures, AA to SSS, keep the corner, and so does a passing F. So a sticker is broken when it carries neither: under a tenth of its
  bright pixels saturated, and under 0.02 of them in the corner's blue. A player's passing F (549,064) measures 0.08,
  and the broken fixtures at most 0.0001. That screen, a shrunk one, was read once and not kept; the suite paints its
  blue onto the owner's broken F until a full-size one is a fixture (§9).

## 3. The pipeline

`IScreenSource` (one adapter per mode) → `ResultScreenDetector` (pixel anchors; which station) →
`ResultScreenReader` (digit templates from the game's own font at layout positions that scale with the window;
the title by Windows OCR) → `PlayChecksum` (D10) → `Deduplicator` (D11) → `IPlaysClient` → `INotifier`.
ARCHITECTURE.md draws it. A bulk capture run (D45–D52) branches off the same sources: `SongListDetector` →
`SongListReader` (the lit tab, the lit level box, the best score, the grade badge, and every other row's marks and
Perfect Games, D84) → `BulkCaptureRun` (the half-second wait, the chart-list match, the title read again while the
panel holds, a list it can't place, the stored bests, each row's Perfect Games once a run, D85) → `IPlaysClient`, with
sounds instead of notifications.

The reader was built on the owner's 81 screenshots of 2026-09-21/22 (39 kept as fixtures: 30 results across
both layouts, coloured and grey, 1080p and 720p; one mid-count frame; two blank-number frames; a Challenge
aggregate; the WorldMax summary, the title screen, the song wheel and a loading frame). D18–D24 record what
they taught. Other resolutions come from the alpha testers, and every screen the reader cannot read becomes a
fixture before the fix.

The title alone is OCR'd: Core's `TitleInk` turns the title's region into dark letters on white with paper
around them (D53), in up to four pages the App's `WindowsOcrTitleReader` hands to Windows one at a time until a
reading names a chart (D55), and two more for a short title (D67). A result screen has one title; Warm Up's song
list has two, the lit row's and then the panel's (D66), and one cut off at its box's edge is only ever the start of
a longer title (D68). The name is matched against the chart list when it is loaded (D49) — on the Arcade
Station at the level the chart's note count says was played (D56); PIU Scores resolves what is posted and answers
404 for a chart it does not list, which the chart list tells apart from a song it does not know (D73).

## 4. The API

`POST api/v2/players/me/plays` (rise.md §6.3 D14; API.md), personal token, `Authorization: Basic
base64("anything:<token>")`. One request per play:

| Field | The watcher sends |
|---|---|
| `mix` | `rise` or `riseArcade` (D15) |
| `source` | `watcher-grab` or `watcher-f12` (D16) |
| `plays[]` | one play: `songName`, `chartType`, `level` (the server resolves the chart; `404` for an unknown title), `perfects`, `greats`, `goods`, `bads`, `misses`, `maxCombo`, `score`, `isBroken`, `playedAt` (the clock, ISO-8601 with offset) |
| `award` | omitted — the server derives it from the judgments and would refuse a wrong claim anyway |
| a bulk capture | `source` `watcher-songlist`; the play carries `songName`, `chartType`, `level`, `score`, `isBroken` false and `playedAt` (when it was read), and no judgments or max combo (D46). A Perfect Game read off a row is the same capture at `1000000`, with no `award`: PIU Scores records a million without judgments as a Perfect Game (D84) |
| `recordBrokenAsBest` | omitted — the mix's default |

`200` returns `recorded`, `mix`, `scoringModel`. `400` problem types the toast must turn into sentences:
`judgments-do-not-reconcile` (a misread — should not reach the server past D10), `judgments-invalid`,
`score-invalid`, `played-at-invalid`, `legacy-mix`, `source-required`, `plays-required`. `401` — the token.
`404` — no chart matches: a song the site doesn't know, or one it lists at other charts (D73). `429` carries `Retry-After` (600 requests a minute per token; a session is nowhere near).

`GET api/v2/players/me` verifies the token on the settings window and greets the player by name. A bulk capture
run also reads `GET api/v2/charts?mix=rise` (the chart list the titles are matched against) and `GET
api/v2/players/{id}/scores?mix=rise` (the player's bests), following each page's `next` link (D49).

`POST api/v2/players/me/sittings/close` ends a session (the site's contract of 2026-09-26; D74–D82). The body is the
mix and nothing else, `{"mix":"Rise"}` or `{"mix":"RiseArcade"}`, and the site closes every open sitting the player has
on that mix and posts each one's card. `204` whether or not anything was open; its `400` problem types
(`body-required`, `mix-required`, `legacy-mix`, `tool-has-no-self`) are final; `401` is the token; a `429`, a `5xx` or
no network is tried again (D82). Until the site ships, the route answers `404`, which is final too: the site's 15
minutes still end the session.

## 5. Player experience

1. **Install.** One download, one click, no wizard; a tray icon and a Start menu entry. Signed (D4), so no
   SmartScreen warning once the account exists.
2. **First run.** Paste the token (checked on the spot: "Connected as …"); choose the mode; Start with
   Windows (on). Done.
3. **Then nothing.** RISE starts, it wakes. A result screen → a notification: "Recorded · Gargoyle · 5K S18 ·
   975,429 · SS · Full Combo". RISE closes, it ends the session (the card posts on PIU Scores, D74) and sleeps. A
   screen it cannot read → a notification that says so, and the frame kept for review. Every kind of notification
   can be switched off (D35).

## 6. The MVP — one pull request (D33)

Everything from the reader to the installer lands on **one pull request, #8**, and is tested in **one loop at
the end**. Commits inside it stay small — docs first, each green on its own — but nothing ships as a separate
PR. (Commit 1, the repository structure, went straight to `main`: an empty repository has nothing to open a PR
against.)

The MVP is the Warcraft Logs bar of §1: download, paste a token, play — and every result screen becomes a play
on the site with nothing else to do.

| Piece | State on #8 |
|---|---|
| Reading a result screen; the checksum | done — every fixture reads and reconciles (D18–D24) |
| Posting a play; the token at rest | done (D25–D27) |
| Watching the game window once a second; the F12 folders | done, not yet tried against the running game (D28–D32) |
| Updates | done — checked at start-up, applied on the next launch (D8) |
| The installer | wired in `release.yml`; built on the owner's PC for the loop |
| First run, settings, the tray menu, notifications, the review dialog | built — iteration 1 of the mocks, with the arrow icon and switchable notifications (D34–D38, D43); first run opens on how it works (D65); smoke-tested on dropped F12 screenshots, not yet with the game |
| Start with Windows; a second launch opens the running one's settings | built (D39, D40); the second launch smoke-tested, the Run key waits for an installed copy |
| Every player-facing string | the mocks' wording, approved, all in `App/Copy.cs` (D36) |
| A play's sound | built: on by default with its own switch; the chime, the low tone and the tick (D63, D64); smoke-tested — a play's notification goes silent when its sound plays, and keeps Windows' sound when the switch is off |
| Languages | built: the site's eight less Murloc, the Language section with Machine Default (D58–D62); the English unchanged over 370 compared lines; smoke-tested in every language — the windows, the notifications, a live switch |
| Bulk capture from Warm Up's song list | built to the iteration-2 mocks (D45–D52) and smoke-tested end to end on the fixtures against a stand-in site (start window, sounds, counts, Stop, the summary, Recent); PIU Scores takes captures since it made judgments optional (its PR 358, merged 2026-09-24); one card per run waits on its sittings (PR 357), which ship before the watcher's first release |
| Reading titles | a soft white-and-colourless mask at the 1080p size (D53): 33 of 38 fixture titles exact, 36 matched |
| A bug check of the branch (2026-09-24) | 13 findings. Ten fixed on #8: the F12 folder that appears later (D32), paste-and-Enter on first run (D39), the chart list after a failed start-up check, an unreadable screen kept once a second, a screen left up past ten minutes (D29), a `%` in a count, a broken JPEG ending F12 mode, a pause cutting off a post, a misread frame beside a good one (D54), and two identical song-list panels in a row (D48). One is not a bug: Ugly Dee D17 really has 71 notes, all holds (owner). Two wait on the test loop (§9) |

**The one loop.** The UI is in. Install the build made on the owner's PC, paste a token, and play one
session — a Warm Up result, an Arcade Station result, F12 on one, one left up for a minute, a Division result if
convenient, and a dozen Arcade Station plays for the missing `5` (§9) — then check the site's journal. HOW-TO-TEST's
checklist is the script. Anything it turns up is fixed on #8.

**Then** merge, tag `v0.1.0`, and the release workflow publishes the installer — signed once the Artifact Signing
variables exist (D4).

**After the MVP**, each on its own schedule: the site's download card (§7, the owner's copy), the alpha with two
RISE players, the Graphics Capture fallback if a setup comes out black (D28), and sending a failed screen to the
developer — in the MVP the review dialog shows the file, because there is nowhere to send one yet (decided unless
the owner objects).

## 7. Site side

Small: a "Capture app" card on the RISE upload page — what it does, the download button
(`releases/latest/download/PiuScoresWatcher-win-Setup.exe`), three setup steps — and a pointer from `/Account`
beside the tokens. Owner's copy. The v2 plays write exists already (rise.md D14).

## 8. Evidence

- rise.md §1, §5 and §10 — the two stations, scoring verified to the point on 20 screens, the nine-grade
  ladder, the marks, the grey grade, Challenge aggregates, the 40 screenshots.
- The owner's Steam screenshots folder (`Steam\userdata\<id>\760\remote\2756930\screenshots`) — the F12
  source and the base fixture set (81 shots on 2026-09-22, every result reconciling to the point once two of
  my own transcriptions were corrected).
- The RISE install's `resources.assets` — the number sprites (`DanceGrade_Text_MainScore_*`,
  `Arcade_Score_Number_*`, `Arcade_BigNumber_*`) the template set is completed from.

## 9. Open questions

- **The Arcade Station's fonts are thin on samples.** The first 5 came from VANISH (2026-09-23) and the second
  evening added four more Arcade results, but held out of training the stepball still misreads (18 as 12, 17 as
  18, 19 as 12) and so, once, does the score. The checksum catches the numbers; D56 catches the level wherever
  PIU Scores knows the chart's note count. More Arcade results with F12 keep making both sturdier.
- ~~**6K DOUBLE on the song list isn't recognized.**~~ Read since D71: its tab is lit blue, where the detector
  looked for orange. A list the watcher sees and can't place is kept since D72.
- ~~**One-letter titles.**~~ Read since D67, off a page of the title three times over.
- **Titles longer than the list's row.** The Quick Brown Fox Jumps Over The Lazy Dog and Vanish 2 - Roar of the
  invisible dragon scroll in both places a title is read, so they depend on the ticker showing their start while
  the panel holds (D68, D69). A Warm Up note count on PIU Scores would settle them by their notes, the way the Arcade
  Station's charts are (D56).
- **Steam Deck.** RISE runs on Deck; the watcher is Windows-only and F12 screenshots on a Deck stay on the
  Deck. Park until a Deck player asks; Avalonia is the route (D7).
- **The name.** "PIU Scores Watcher" is a placeholder; the owner names it before v0.1.0 (the icon is settled,
  D34).
- **A passing F at full size.** D91 was measured on a shrunk screenshot from a player and on the game's art; the
  fixture set has no passing grade under AA. A full-size F12 of a passing F, with the player's ok, belongs in it.
- **Where RISE's D starts.** That player's 549,064 printed an F, and the ladder copied from PIU Scores starts D at
  500,000, so the notification calls it a D. The floor is PIU Scores' to correct first; the watcher then copies it.
- **Steam's "uncompressed copy" folder.** Steam can save a lossless PNG beside the JPEG; worth watching both?
- **From the bug check (2026-09-24), waiting on the test loop:**
  - *A score over more notes than were judged.* `20260922192124` looks like a finished Aragami S19, not a score
    counting up: 974/21/3/2/8 is 1,008 notes and the accuracy (97.95%) fits them, but 971,789 is the formula over
    1,013 — and the game's own song list later stored exactly that score with the same 392 combo. No combo makes it
    fit 1,008, so such a play is kept every time and PIU Scores would refuse it too. 1 of about 43 fixture results.
    D22's "a score that counts up" and D47's "no one play can score" were both read off this screen. The owner wants
    to understand it better and see whether more turn up in testing before anything changes (2026-09-24).
  - *Bulk capture at 720p.* Downscaled to 1280×720, Vacuum Cleaner's 956,984 reads 956,934, still an S, and would
    be sent. Every song-list fixture is 1080p or the first tester's 4K; the owner's test loop takes the 720p song
    lists (2026-09-24).
