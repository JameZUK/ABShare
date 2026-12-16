# Changelog

What changed and when, newest first. Each entry says how it is tested. The design and the reasons behind it are in [`SPEC.md`](SPEC.md); what differs from the design is in SPEC §16.

## 0.15.2 (2026-12-16)

### Security
- **Dependencies updated for new advisories.** `serde_json` 1.0.157 (RUSTSEC-2026-0649, -0650, -0659) and `url` 2.5.9 (RUSTSEC-2026-0592); `serde` and `pin-project-lite` had been withdrawn at the versions used. One could matter here: JSON nested inside strings got past `serde_json`'s depth limit, and an overflowing stack stops the server. Measured on a release build, the largest body a listener may send (16 KB) needed up to half of a worker's stack, and the largest an admin may send (64 KB) nearly all of it. The paths behind the other three aren't used.

### Fixed
- **"Scan now" no longer says it failed when it worked.** Admin → Library showed "The server sent something unexpected" for every accepted scan: the server answers `202` with no body, and the app took only `204` as a success with nothing in it. The scan itself always ran. An earlier error is also cleared when the button is pressed again. An empty `200`, and a `202` carrying a page that isn't ABShare's, are still refused.

### Tests
- Unit tests for those answers, and a browser test that presses the button, confirms it's you and sees "Scan requested" with no error. Both failed before the fix.
- The nested JSON, sent by a listener and by an admin: refused, and the server still answers. With the old `serde_json` the test overflows its stack.
- 435 Rust tests, 147 web unit tests and 38 browser tests pass.

## 0.15.1 (2026-11-13)

The two points 0.15.0 left open, and tests for the controls that had none.

### Security
- **Cover images are decoded inside the jail.** The scanner used to decode covers in its own process. It now runs the server binary's own `render-cover` command through `abshare-jail`, with memory, CPU and time limits and access to one job directory only. A hostile cover can no longer stop a scan. A cover that fails is remembered, so an unchanged file isn't tried again on every scan. `doctor` checks that a jailed render works.
- **Recovery codes are only for accounts with a password.** A code is used after the password, so a passkey-only account was shown ten codes it could never use. Such accounts now get none, the app says so, and the ones already issued are removed (schema 11). Losing every passkey means a reset link from an admin.

### Tests
- A test for each control the review found without one: bookmark caps, the response headers on audio, the changed-file refusal, who may finish adding a factor, the passkey user handle, disabled accounts, the password length cap, revocations made by the CLI, the refresh grace bound, the session table's cap, the audit head at start-up, the config file's permissions, latest-seek-wins, the read-ahead bound, start-up job clean-up, the open-time link check, and passkey step-up over HTTP.
- Each control was removed in turn (25 removals) and its test seen to fail.
- 434 Rust tests, 145 web unit tests and 37 browser tests pass.

### Notes
- An install outside the image, where `abshare` is dynamically linked, must list its libraries in `[ffmpeg] libs` for the jailed cover render; `doctor` reports it. The image's binary is static.
- `doctor` now creates and removes one job directory in the data directory.

## 0.15.0 (2026-11-12)

Fixes from a full code review for security, stability and reliability (SPEC D39). The review found no way in without signing in, no way to another person's data, no jail escape and no script injection. It found 2 high, 17 medium and 32 low weaknesses.

### Security
- **Abandoned data-saver encodes no longer leave files behind.** An encode whose listener disconnected or seeked away left its job directory until the next restart, so a signed-in listener could fill the data disk. Every job directory is now removed however its job ends.
- **Signing out always reaches the server.** A sign-out made while the server was unreachable left the sign-in cookie, and the app signed back in later. The app now keeps the sign-out pending, sends it again before anything renews the session, and signs out other tabs at once.
- **ffmpeg work is always counted.** Building a playable copy, and data-saver audio down to the first byte, now fall under the daily limit of different books.
- **Downloads are audited by where they start.** A range spelt `bytes=00-` returned the whole file without a `media.download` or `media.save` entry.
- **Strangers can't hold an owner out of step-up.** Step-up has its own failure limiter and passkey step-up its own table, which only signed-in people can touch. A full table of pending sign-ins drops its oldest entry and no longer refuses new ones. The lockout table is ten times larger, makes room for a device already signed in, and an address's lock length starts again after a quiet day.
- **The audit log** is appended in one write transaction, so the server and the admin CLI can't fork it, and an emptied log no longer verifies. A spent sign-in token replaced again is recorded (`refresh.reissued`).
- **Forwarded addresses:** an unreadable `X-Forwarded-For` entry sent by the client no longer makes the proxy the client.
- **The jail** also refuses System V IPC and POSIX message queues. A jailed program that floods its error output can no longer stall until the time limit.
- **The scanner** opens directories through a descriptor of the library root, so a directory swapped for a symlink is never followed, and it bounds what it keeps in memory. Covers are limited to 6,000 pixels a side and 16 megapixels, checked before decoding.
- **Text cleaning** removes six more invisible characters, and the address scrub catches more forms.
- **`serve` refuses a library it could write to**, as the docs said it did. The systemd unit now has the `IPAddressDeny=any` the design names.
- **Dependencies:** rusqlite 0.42 (the bundled SQLite, RUSTSEC-2026-0459) and rustix 1.1.6 (RUSTSEC-2026-0486), both advisories published since 0.14.1.
- **The private-data check** runs generic checks without its patterns file, scans the whole tree in CI, and its hooks are tracked (`git config core.hooksPath .githooks`).

### Fixed
- **Stopping the server.** `serve` and `scan` stop on SIGTERM; the server waits up to 8 seconds for requests in progress. A stop used to wait out Docker's 10 seconds and be killed.
- **Idle connections** are closed after 5 minutes without a new request, HTTP/2 included.
- **A part-downloaded book** streams when there is a connection, and is no longer marked finished where the download stops. Removing a download while a piece was arriving no longer brings it back.
- **Playback errors** stop after three tries; they used to retry without end.
- **The app opens from its stored copy** when the proxy answers with a server error.
- **A wrong device clock** no longer loses progress: the time is corrected from the server's, or the listener is told.
- **The playback log** is cleared on every sign-out.
- **Enrolment** survives a busy server or a second tap, and a name taken meanwhile is reported as taken.
- **A file replaced in place** with the same length no longer keeps the audio cached from the old one.
- **Progress saves** no longer read a whole table each time (schema 10 adds an index).
- Downloads no longer cancel the same device's listening; a read-ahead no longer holds up the listener's own request.

### Changed
- **`listen` must be an address and port** (`127.0.0.1:8743`); a name such as `localhost:8743` is refused. `check-config` now checks `listen` and `trusted_proxies`, and warns when a loopback `listen` has no trusted proxy.
- **`abshare health`** asks the running server for `/healthz`; the example compose file uses it as the health check, and its scanner has no network.
- CI: `npm audit`, advisories for the fuzz lockfile, a pinned nightly, `--locked` builds, and an image test that scans the demo library and plays from it.

### Still open
- Recovery codes are issued to passkey-only accounts but can't be used by them.
- The cover decode is fuzzed and limited but not jailed.
- Some controls still have no test that fails when the control is removed; they are listed in the review notes.

### Tests
398 Rust tests, 145 web unit tests and 37 browser tests pass. Each fix has a regression test. Most were run against the old code and seen to fail; the rest test code that is new (the lockout table's room-making, the ceremony table, the progress page cursor, the idle-connection close, the configuration checks). Three new fuzz targets (15 in all).

## 0.14.1 (2026-11-04)

The start-up diagnostics page is gone, playback reports need sign-in, and CI caches the ffmpeg source.

### Removed
- **The start-up diagnostics page.** The plain-text page that appeared when the app seemed not to have drawn (`static/diag.js`), and the start-up reports it sent, are gone. It still appeared at random on phones where the app was working, and nothing it caught needed it any more. The Connecting banner for slow connections stays.

### Security
- **Playback reports need a signed-in listener** (`POST /v1/diag`). The route only took anonymous reports because a blank page had nobody signed in; with that page gone, it takes a bearer token, limits each person to 5 reports a minute, and admins see who sent each report.

### Changed
- **CI keeps the ffmpeg and LAME source archives in its cache**, keyed by their checksums, so the image build no longer depends on their download sites being up. They are downloaded once per version, with retries, in a new `sources` stage of the Dockerfile that CI replaces with the cached files. The checksums are now checked in the stage that uses the archives, so a wrong file fails the build whoever supplied it. Local builds work as before.

**Tests:** CI builds with an archive that doesn't match its checksum and checks the build stops there; with the check removed, that step fails. Locally, a build from supplied archives skipped the download and gave ffmpeg and ffprobe byte-identical to the deployed ones. Server tests check a report without a token, or with a made-up one, is refused and nothing kept (with the sign-in requirement removed, the test fails), that admins see who sent each report, and that the limit is per person whatever the address; the browser test sends a report and finds it under the sender's name.

## 0.14.0 (2026-11-04)

Carrying on after a call, playback reports, and ffmpeg built from FFmpeg's GitHub mirror.

### Added
- **Carrying on after a call** (SPEC D38). When the phone pauses the book for a call, it carries on when the call ends. Settings → Playback → *Calls* chooses: carry on (the default), carry on after a wait of 3 to 60 seconds, or stay paused. Auto-rewind applies after a long call. A pause the listener made is never undone: if the browser starts the book again afterwards, it is paused again. ABShare can't see calls itself; it follows the browser, so on a phone whose browser doesn't pause for calls nothing changes, and the settings page says so.
- **Playback reports** (D38). Settings → About → *Send a playback report* sends the admins the player's last 38 events: pauses and plays and who made them, stalls, errors, the app hidden, shown or frozen, and a line every 5 minutes while playing. Times and places in the book, never which book; the page shows exactly what will be sent. They arrive with the start-up reports in Admin → Overview, labelled *Playback*. The log stays in the browser until sent, and is cleared at sign-out. For finding out why a book stops in the background, or plays through calls, on someone else's phone.

### Changed
- **ffmpeg's source now comes from FFmpeg's GitHub mirror** (the `n7.1.5` tag) instead of ffmpeg.org, which was unreachable for hours and failed the image build. Same source: its files are byte-identical to the signed release tarball, apart from the git files a release leaves out and `VERSION`, which the build writes; and the ffmpeg and ffprobe built from it are byte-identical too. The Dockerfile says how to check the next update the same way.

**Tests:** browser tests pause and play the audio element from outside the app, as a browser does for a call, and check the book carries on, waits the chosen time while held paused, or stays paused when switched off, and is never left muted; that after the listener's own pause a restart from outside is paused again; and that a call arriving while a book is still starting waits for the call to end, instead of the player's retry starting the book again at once (found by these tests; it fails without the fix). A failed browser test now comes with the playback log attached. Another sends a playback report and finds it in Admin → Overview, without the book's title. Unit tests cover telling the app's pauses from the browser's, what happens after the browser's restart, the saved settings, and the log (38 lines, junk in storage ignored, cleared at sign-out, the report's form and failures). Removing the hold, the listener's-pause rule or the sign-out clearing each fails a test.

## 0.13.0 (2026-10-24)

Limits per person on changes and on audio, downloads in the audit log, and a fix for listening pages around midnight.

### Security
- **One limit on every change, per person** (SPEC D37). Every change on a signed-in route counts towards 60 a minute per person, across their devices, on top of the tighter limits some routes already had. Before, bookmarks, account changes and admin changes had no limit, so a script or a stolen session could flood the database. A new route is covered automatically.
- **Audio is limited per person: 30 different books in 24 hours, and 6 at once** (D37). Playing, downloading and saving all count. A book already started that day always carries on, so the limit never stops a book mid-listen or mid-download. Before, one account could copy the whole library and nothing would show it. The player and downloads say plainly when the limit is reached, and a download waiting on another device's carries on by itself.
- **Downloads and saved files are now in the audit log**, with the book and quality, as is an account reaching the daily limit. Playing isn't recorded. PRIVACY.md says so.
- Admin → Server settings shows the new limits.

### Fixed
- **Listening pages could go blank when sessions crossed midnight out of order.** Listening done offline is recorded when the device reconnects, so a list in recorded order can mix days; grouping them by day then made two "Today" groups and the page stopped drawing. Days are now grouped whatever the order, and Admin → Listening lists a person's sessions by when they started. Found by a browser test that happened to run at midnight.

**Tests:** server tests send 60 changes across three kinds of route and check the next is refused for that person only, while reads and other people carry on and an unsigned request still gets `401`. Others check that audio from a 31st book is refused with the time until one more is allowed, while a book already started and the size check still work, and the limit is audited once; that a seventh response at once is refused and that finishing or abandoning one frees its place; and that a download or save is audited once, from its first piece. Each test was checked to fail with its control removed. App tests cover a download pausing with the server's reason, and waiting then carrying on; a browser test checks the player's message. A unit test groups sessions given out of order across midnight, and a server test checks a late-recorded session takes its place by start time; both fail on the old code.

## 0.12.0 (2026-10-23)

A distroless image, and slow connections no longer look like failures.

### Changed
- **The Docker image is now distroless** (`distroless/static`, pinned by digest; SPEC §10). There is no shell, package manager or other program in it, only ABShare's own statically linked binaries and the web app, and it shrank from about 150 MB to 41 MB. It still runs as user 65534, so existing data directories need no change. Run commands by calling `/usr/local/bin/abshare` directly, as DEPLOY.md shows; `docker exec … sh` no longer works.
- **Upgrading: set `libs = []` under `[ffmpeg]`.** An older config may list `/etc/ld.so.cache`, which the image no longer has. ffmpeg has been static since 0.9.0, so it needs no libraries. `serve`, `scan`, `check-config` and `doctor` now refuse a `libs` entry that doesn't exist and name it. Before, the server started but the jail refused every ffmpeg run, and `doctor` blamed the kernel.

- **Slow connections no longer look like failures** (SPEC D36). If the server is slow to answer at start-up, the app opens after 3 seconds for whoever last used the device, with a "Connecting…" banner, instead of showing only the logo. Downloaded books play at once, and everything else fills in when the answer comes. Nothing times out: the app goes offline only when a request actually fails. On a device no one has signed in on, the start screen says "Connecting…", then that the connection is slow.
- **Start-up reports are sent only for real failures.** All 20 reports in the first four days were false alarms: pages loaded in the background (phone locked while listening), whose fade-in hadn't run, or the start screen waiting on a slow connection. Now a page is judged only after 8 seconds on screen, a fade still running is waited for, and still connecting is reported, quietly and labelled, only after 30 seconds. Reports also say whether the page was visible, and the connection type and speed where the browser tells.

### Security
- **ctutils 0.4.5** (RUSTSEC-2026-0385): earlier versions could branch on secret values in constant-time comparisons. It sits under the HMAC and password-hashing code.

### Added
- **[`docs/DEVICE-TESTS.md`](docs/DEVICE-TESTS.md):** the checks only a real phone can do (the lock screen, two devices, airplane mode, the newer features), as a checklist.

**Tests:** a browser test holds back the sign-in answer and checks the app opens as connecting, stays connecting rather than offline, and carries on, with no start-up report. Unit tests cover the session (connecting after 3 s, never offline from slowness alone, a refusal or a different person ending it) and the start-up check (background pages, fades, connecting reported only at 30 s). CI checks that the image has no shell or package manager, and that the web app and ffmpeg are in it, without running anything inside it. The deploy test (the image behind nginx with TLS) passes against the distroless image. `doctor` (with a live jail self-test) and a jailed scan of the demo library pass inside it.

## 0.11.0 (2026-10-18)

A security review of everything added in 0.10, with every finding fixed, and a read-only Admin → Server settings page.

### Added
- **Admin → Server settings.** Shows what the config file sets: the address, listen address, trusted proxies, libraries, ffmpeg jobs, cache limit and whether the web app is served. Also shows the rules built into this version: sign-in and step-up lifetimes, devices per person, invite validity, and history and audit retention. It is read-only: settings are changed in `abshare.toml`, so a stolen admin session can't change how the server behaves. No file paths are shown (SPEC D35).

### Security
The review is in [`docs/security/review-0.11.md`](docs/security/review-0.11.md): a code review of the server and of the web app, plus a black-box test of a local server. It found no Critical or High issues.
- **Offline replay could stall the server for everyone (Medium).** Replays are now limited to 12 a minute per person across all their devices, not per device. The history cap runs once per request, not once per new stretch.
- **Replay could count the same listening again** under a new key, inflating listening totals. Reports a device has already recorded are now skipped. The app also reuses a batch's key when it retries.
- **A comment one word over the limit could be silently cut** instead of refused.
- **Review writes and dismissals are rate-limited**, and are held to 16 KiB like the other library routes. Dismissing refuses a body.
- The new GET routes refuse unknown query parameters, as documented.
- **Dismissing an "everyone" recommendation of books you can't see** now answers "not found", like any recommendation you can't see.
- **Privacy notes:** PRIVACY.md and SPEC D26 now say plainly that admins can see whether someone's history is on, and that the books someone has started or finished still show with history off.
- **"How was it?" memory:** the list of books you were asked about is removed with your other data on *Remove downloads* or remote sign-out.
- **App start-up:** a remote sign-out arriving while the app waits out a "too many renewals" answer now still removes the downloads. An outage during that wait goes offline instead of showing the sign-in screen.
- The HTML-injection scan now also bans inline styles built from data, and checks `action`, `formaction`, `poster` and `xlink:href`.

### Fixed
- Tapping the end point of a "Where was I?" stretch that ran to the end of a book no longer finishes the book at once. Start positions are kept within the book.
- Moving quickly between books could briefly show the previous book's reviews.
- Two reviews by people with the same name, saved in the same second, stopped the reviews from showing.
- You can delete your own review of a book you no longer have access to.
- While the server asks the app to wait, new positions no longer send early.

**Tests:**
- **Server:** a regression test for each server fix, each shown to fail before the fix. They cover the per-person replay limit across two devices, the same batch under three keys counting once, history off recording nothing, replay key pruning, step-up on the three new admin writes, the 16 KiB limit and the review rate limit, dismissal and query strictness, and deleting your own review after losing access.
- **Core and fuzzing:** the comment-limit regression, and a fuzz assertion that accepted text is never shortened.
- **Web unit tests:** the stable replay key, Retry-After respected while listening, the review memory wiped, start-up revocation and outage after a 429, start positions clamped, and stale or duplicate reviews.
- **Browser:** the Server settings page, read-only and without paths.

## 0.10.0 (2026-10-18)

The Paperback redesign, browser tests in CI, reviews, recommendations, "Where was I?", admin listening, offline listening in history, a review prompt and Downloads settings.

### Added
- **Reviews.** Rate any book from 1 to 5 stars with an optional comment of up to 50 words. Everyone who can see the book sees the reviews, each with the reviewer's name, and the average on the book page. Change or delete yours at any time; admins can remove any (SPEC D28).
- **Recommendations.** Admins recommend up to 10 books with a note on why, to everyone or to chosen people (Admin → Recommend). They show at the top of Home until the person chooses *Not now* or starts the book (SPEC D29).
- **"Where was I?"** In a book's menu and the player: your stretches of listening of that book, grouped by day, each with where in the book it began and ended. Tap either to play from there. Only you can see it (SPEC D31).
- **Offline listening counts.** Listening done without a connection is kept on the device and added to your history, "Where was I?" and the admin totals when it reconnects (SPEC D33).
- **"How was it?"** When you finish a book, ABShare asks once for a rating (SPEC D32).
- **Settings → Downloads:** default quality, *Download only on Wi-Fi* (where the browser reports the connection), space used and *Remove all downloads* (SPEC D34).
- **Admin → Listening.** Each person's listening time, books finished, in progress and abandoned (started, not finished, nothing heard for 30 days), and recent sessions; never their position in a book (SPEC D30). The History page no longer says admins can't see it.

### Fixed
- After rating a book in the "How was it?" prompt, the open book page now updates at once.
- An app page starting up while its device had renewed its session too often in the last minute (several tabs, quick reloads) signed out instead of waiting a moment and trying again.

### Changed
- **A new look: Paperback, in light and dark.** Paper and ink by day and a warm lamplight look at night, serif titles (Fraunces) over Instrument Sans, covers drawn as books with a spine, and hairline rules in place of cards. Home leads with the book you're reading and a Resume button; the player has a larger cover, the chapter in italics and a fine scrubber; the library has a status switch; genres read like a contents page. On wide screens the tabs become a sidebar and the mini player floats over the page. Every screen was restyled; behaviour is unchanged.
- **Themes are now Paperback and High contrast.** Material and Classic are gone; a saved Material or Classic choice becomes Paperback, keeping light, dark or system.

### Security
- The fonts are bundled into the app and served by ABShare, so the only change to the Content-Security-Policy is `font-src 'self'` (fonts were previously blocked by `default-src 'none'`). No font CDN, no third-party request (SPEC D27).

**Tests:**
- Server tests for every new route: reviews limited to the book's readers, validated and owned; recommendations reaching only their audience and only books each person can see; dismissing only your own; admin-only creation, withdrawal and review removal with step-up and audit; the timeline private and ordered; the admin view never containing a position. Core: the word limit (with fuzzing), the abandoned rule, and the history rule that a jump starts a new stretch (property-tested). Browser tests for reviews, recommendations, "Where was I?", the admin listening pages, the review prompt, Downloads settings, and offline listening reaching history. Unit tests for the heard-report outbox, replay batching, the Wi-Fi rule and the prompt's memory. Schema 9.
- **Browser tests** (Playwright) run the built app against a fresh server on the demo library, in CI on every push: sign-up from an invite (a wrong authenticator code refused), browsing and search, play, chapter skip, speed, resuming after a reload, switching to data saver, downloading a book and playing it with the connection cut, appearance, the bundled fonts, and screenshots of the main screens in light and dark compared with references.
- The theme tests now check every theme and mode for WCAG contrast, including the accent as text and the ink buttons, and that old saved themes are migrated; the CSP test pins `font-src 'self'`. The screenshots were retaken from the demo library.

## 0.9.0 (2026-10-17)

The first tagged release: everything from Phases 0 to 6, plus the work below. Device tests (SPEC §11, Phases 3 and 4) and an independent security review are still to come before 1.0.0.

### Added
- **Listening history.** Settings → History shows your listening time over the last 7 and 30 days and in all, books finished, and recent sessions, built from your progress as you listen (offline listening isn't counted yet). You can turn it off or clear it. It is kept 13 months, and admins can't read it (schema 8).
- **Author and narrator pages.** Every author and narrator on a book page links to all their books, with search and sorting.
- **Bookmark notes** can be added and edited in the app.
- **Admin → Jobs:** the media lanes, playable copies being built, failed copies with *Retry now*, the cache size and *Clear data-saver cache*.
- **Start-up reports.** A blank page shows what went wrong and sends a short text report to the server, where admins read it on the overview. Same-origin only, strictly limited, kept in memory.
- **README with screenshots** and the documentation set: architecture, API, features, building, platforms, performance.
- **A showcase demo library** (`tools/demo/make-showcase.sh`) of invented books, for screenshots and demos.

### Security
- **A minimal ffmpeg.** The image now carries a static ffmpeg and ffprobe built from checksummed FFmpeg 7.1.5 and LAME 3.100 sources, with only the `file` protocol and the demuxers, decoders and encoders ABShare uses. Every base image is pinned by digest. The image went from 770 MB to 149 MB. (WAV files in ADPCM or GSM, and AC-3 audio, are no longer playable: SPEC D10.)
- **Recovery codes force a new factor.** After signing in with one, only the account pages work until a new passkey or authenticator app is set up (schema 7).
- **Removing or replacing a factor** signs out your other devices, as a password change does. **Signing out another device** needs a fresh confirmation, and is rate-limited.
- **Media:** Content-Type comes from the probed container, never the file name, and a file whose size changed since the scan is refused (and rescanned).
- **Request bodies must be JSON objects.** serde also reads a struct from an array of its fields in order, so `["name", "password", "device"]` could sign in; any non-object JSON body is now refused before the handler (found while building history).
- **The password-only step-up route** (which could never succeed since review A4) is removed.
- **Review D1** is closed: only the reverse proxy can reach the server's port on the test deployment.
- **CI now really runs the jail tests.** The runners leak open descriptors, so the jail refused to start and its escape tests skipped silently. CI now closes them and requires Landlock (`ABSHARE_REQUIRE_LANDLOCK=1`).

### Fixed
- The app no longer goes blank where the browser offers no service worker (Chrome when a site may not store data; some other browsers). It says so when cookies are blocked.
- Home's *Recently added* shows a show as one tile, not every episode.
- Admin → Library's *Scan now* asks for the confirmation the server requires.

**Tests:**
- New HTTP tests for every new control, each checked to fail with the control removed.
- An end-to-end test on the demo library: scan with the real jail and ffmpeg, browse, stream, playable copy, data saver, offline download and progress.
- Web tests for the diagnostics, the service-worker fallback, cookies and people links.
- The new image was checked end to end in the hardened container against every accepted format, with the same books, covers and problems as the old image.
- CI runs everything on every push, in debug and release builds.

## Before 0.9.0

Phases 0 to 6 were built on 2026-10-17. They are recorded in [`SPEC.md`](SPEC.md) §11, [`docs/phase0-report.md`](docs/phase0-report.md) and the security reviews in [`docs/security/`](docs/security).
