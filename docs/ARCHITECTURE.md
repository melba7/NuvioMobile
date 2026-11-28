# Architecture (Mo's fork, Clip finder)

## How this fork ships
- The shipped app = upstream release named in `fork/UPSTREAM_TAG` + the patch files in `fork/`,
  applied in the order listed in `PATCHES` in `fork/build_from_source.py`.
- Code outside `fork/`, `docs/`, `.claude/` and `.github/` is upstream's and is NOT what ships.
- Pushing a change under `fork/` to `cmp-rewrite` starts the TestFlight workflow (about 70 min
  on a GitHub Mac, then Apple's processing). See FORK.md.
- Clip finder lives in its own patch: `fork/nuvio-share-resume.patch`, applied last.

## Stack
Kotlin Multiplatform + Compose (shared app code), Swift (iOS shell and extensions), Python
(build and signing scripts), GitHub Actions.

## Folder map (paths inside the work tree, i.e. upstream + patches)
- `composeApp/src/commonMain/kotlin/com/nuvio/app/features/clipfinder/` : new. Matcher, show
  guesser, subtitle source, link reader, Clip finder screen. No iOS-only code here.
- `composeApp/src/commonTest/kotlin/com/nuvio/app/features/clipfinder/` : new. Unit tests.
- `iosApp/ShareExtension/` : new target. Receives the link, forwards it to the app.
- `iosApp/iosApp/ClipFinder/` : new. Swift for audio capture, speech-to-text, OCR.
- `fork/` : patches, build scripts, `dev-tree.sh`, `check.sh` (both made in milestone 1).

## Existing code to reuse (found 2026-11-15, do not re-search)
- Deep links: `core/deeplink/AppUrlBridge.kt` (`AppDeepLink`, `parseAppDeepLink`, scheme
  `nuvio://`), consumed in `MainAppContent.kt` (`is AppDeepLink.Meta`). Swift entry:
  `iosApp/iosApp/iOSApp.swift` `.onOpenURL` -> `AppUrlBridgeKt.handleAppUrl`.
- Subtitles: `features/player/AddonSubtitleLoader.kt` (`loadAddonSubtitles(type, videoId)`),
  `features/player/PlayerSubtitleCueParser.kt` (SRT, VTT, ASS, TTML -> cues with times).
- Search: `features/search/SearchRepository.kt`. Episode lists: `features/details`.
- Player start time: `features/player/PlayerScreenArgs.kt` `initialPositionMs`. Stream
  launch: `features/streams/StreamLaunchStore.kt`, `StreamsScreen.kt`.
- Extension precedent: `iosApp/DownloadsWidgetExtension` (how a second target is declared).
- Signing: `fork/nuvio_testflight.py` registers bundle IDs and profiles per target and stops on
  any extension it doesn't know (`sign_and_package`). A new extension needs an entry there.

## Data flow
1. Share extension gets the link -> opens `nuvio://clip?url=<encoded link>` (no shared storage,
   so no App Group to set up). Saved video files arrive through "Open in Nuvio" (document
   type on the main app), also no extension storage.
2. `ClipLinkReader` (Kotlin): caption, hashtags, author, thumbnail from the platform's public
   page metadata (TikTok's public oEmbed no longer returns caption or author, checked
   2026-11-15). Short links are followed first.
3. `ClipAudio` (Swift): audio for up to 6 min (clips are often 5-6 min), from the link's embed player or from the shared
   file. Held in memory only.
4. `ClipTranscriber` (Swift): normalise loudness, split into 30 s chunks, Apple Speech
   (on-device only) per chunk with time offsets added -> lines with clip times. Apple
   Vision reads burned-in captions from about 1 frame per second. Both lists go to Kotlin.
5. `ShowGuesser` (Kotlin): caption words and hashtags -> Nuvio search -> up to 3 shows. A
   "S2E5"-style hint in the caption is tried first.
6. `EpisodeSubtitleSource` (Kotlin): for a show, fetches one subtitle per episode through the
   installed subtitle add-ons, 10 at a time, cached on disk (cap 200 MB), stops early on a
   decisive match. After a sure find `ClipShowFill` keeps the show's other files (4 at a time).
7. `ClipMatcher` (Kotlin, pure): finds where the transcript's word triples cluster in an
   episode's cues. Returns episode, start, end, confidence. A guessed show is only accepted
   if its subtitles actually match, so wrong guesses fall away by themselves.
8. Clip finder screen lists candidates -> normal streams screen -> player with
   `initialPositionMs` = matched time minus 10 s.

## Data model (in memory unless noted)
- `ClipRequest(link | fileUrl)`; `ClipInfo(caption, hashtags, author, thumbnailUrl)`
- `ClipLine(text, startMs, endMs)`; `EpisodeCues(videoId, season, episode, cues)`
- `ClipCandidate(videoId, season, episode, startMs, endMs, confidence, hits, confident)`
- Disk: subtitle cache (`clipfinder-subs/<metaId>/<videoId>.txt`). No clip is ever stored.
- Phone settings (UserDefaults `clipfinder.<key>`): `memory` (shows and posters shared before) and `history`
  (`ClipHistory`: the last 20 sure answers: link, page address, show, episode, times; no clip sound or text).

## Decisions log
- 2026-11-15 | On-device recognition, no API key, no Claude at runtime | Mo's usage and privacy.
- 2026-11-15 | Own patch file, applied last | keeps the feature isolated; upstream bumps easier.
- 2026-11-15 | Link passed by URL scheme, not an App Group | App Groups can't be created by the
  signing script's API key; this avoids manual Apple portal setup.
- 2026-11-15 | Matching logic in shared Kotlin with tests | tests run on Linux in about 10 min
  instead of a 70 min Mac build.
- 2026-11-15 | English first; Arabic is the first milestone after v1 | Mo. Keep the matcher
  language-neutral (Unicode-aware normalising, no English-only word lists baked in).
- 2026-11-15 | Start 10 s early | subtitle timing differs between releases.
- 2026-11-15 | Read clip audio from the link first, saved video as backup | Mo's choice; one tap.
- 2026-11-15 | Matcher: distinct word triples, no fixed window; a hit counts if another hit is within
  45 s; confident = 4+ hits and 2x the runner-up | clips are compilations with jumps.
- 2026-11-15 | Start/end: a cluster is substantial with 4+ distinct hits from 3+ cues; span = earliest
  to latest substantial cluster, hits = total over them (none substantial: biggest cluster) |
  a share-of-hits cut dropped real compilation segments; a lone stray phrase stays ignored.
- 2026-11-18 | Cut-up clips: the longest run of hits in clip order (each within 3 min of the previous,
  each hit backed by its own 4+ word line or a hit within 45 s; end pieces need 5+ words or a
  neighbour) also counts as a scene when it has 4+ hits from 3+ cues; resting on the chain alone,
  confident needs 40% of the clip's triples | pieces of a clip with the middle cut out were too
  small or too far apart to count; the extra bars keep stray short lines from moving the start.
- 2026-11-15 | Share extension opens the app through the responder chain, notification as fallback |
  extensions cannot name UIApplication.open; the notification tap reuses the app's existing "deeplink" handler.
- 2026-11-15 | Shared video = file:// link parsed in Kotlin, opened in place | no copy of the video is stored.
- 2026-11-28 | Milestone 9. `nuvio://clip` with no link opens a start screen (paste a link, recent clips);
  entry points are one icon in Library and one row in Settings | smallest touch of upstream files.
- 2026-11-28 | A run that failed while Nuvio was in the background restarts once on return (`ClipAway`), and
  iOS background time is asked for while the clip is read and heard | timeouts used to fire on return.
- 2026-11-28 | "Search again" reuses the heard lines (`runAgain`); the page gets a second try (20 s + 25 s) |
  listening is the slow part and a first page load often just stalls.
- 2026-11-28 | `ClipHistory`: a clip is the same when its link is the same, or its page address names a clip
  (`/video/`, `/reel/`, `/p/`) and matches without the share tags; a stored answer plays at its stored time
  with no per-stream line-up (no lines are kept) | a login wall address is shared by many clips (review find).
- 2026-11-28 | Speed: window 6 -> 10, frames read beside listening, page poll 0.5 s with a 2 s floor, iOS 26
  speech in two passes over 100 s, background fill of the found show | every saving is an estimate until a
  `Timings` line from the phone confirms it.
- 2026-11-28 | Milestone 10. YouTube is searched in two rounds (`ClipTubeRun`): before listening with the page's
  words, after it with the text on screen, the hashtags and a heard phrase. The first two searches of a round
  are also asked for videos over 20 minutes, 8 videos a round are read, and a short video's linked video is
  read too. The YouTube card shows as soon as a video matches; opening by itself still waits for the episode
  search | short re-cuts filled the 6 videos checked and the full video was never read. Every guess about
  YouTube is listed in docs/CLIPFINDER-YOUTUBE.md and unproven until the phone's Details notes show it.
- 2026-11-28 | A passage a video says twice (a podcast's opening teaser and the real place) is one place: the
  matcher keeps the later one, unless the earlier one has more than twice its phrases (`withoutRepeats`). A
  YouTube video opens 3 s before the moment (`CLIP_VIDEO_LEAD_IN_MS`), an episode still 15 s | Mo: YouTube did
  not skip to the right part. Found by reading the code; his clip could not be read from the workspace.

## Known problems
- Mac test 2026-11-15 (3 real clips): one Speech request on a long file returns only the last
  utterance; 30 s chunks fixed it. A clip at -33 dB needed loudness normalisation. Background
  music cost some words but left plenty to match. Arabic clip: en-US found nothing.
- No Mac in the cloud: Swift code can only be compiled by the TestFlight workflow (70 min).
- tiktok.com and instagram.com are blocked from the cloud workspace; link reading is tested
  with saved sample responses, and live on the phone.
- The patch files are huge (12k+ lines). Never open them; work in the work tree.

## Glossary
- Clip: the TikTok/Instagram video Mo shares. Clip finder: this feature and its screen.
- Line: a piece of recognised speech or caption text with its time in the clip.
- Cue: one subtitle entry with its time in the episode.
- Candidate: a possible answer (episode + moment + confidence). Moment: the matched time.
- Work tree: upstream at the tag with all patches applied; where code is edited.
- Fast check: `fork/check.sh` and the "Fork check" workflow. Mac build: the TestFlight workflow.
