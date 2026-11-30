Done: 7 (1 to 6, 7a) | Last cleanup: none | 7c to 7g are merged to `cmp-rewrite` and on TestFlight, not yet ticked (phone checks never reported line by line).
Milestone 9 (smoother run, a way in from the app, recent clips, less waiting) was built and merged to `cmp-rewrite` on 2026-11-28 (Fork check green, Fable review done); not ticked until Mo's phone check. Next: 7b, then 8.
Milestone 10 (the full YouTube video for a podcast or interview clip) was built on 2026-11-28 (Fork check green on the first run, pull request #9); not ticked until Mo's phone check.
Milestone 11 (kept shows first, no waiting for Apple's model, three downloads fixes) was built on 2026-11-30; pull request open, not merged (waits on Mo).
The long implementation notes of earlier milestones moved to docs/plan-notes/ (12k lines; open only when needed).

Waiting on Mo: 1 movie clip with its name and rough time.
Approved by Mo 2026-11-15: reading audio from the link (SPEC A2).

Rules for every milestone: edit only in the work tree, never open the `.patch` files, save
with `fork/dev-tree.sh save`. Milestones 1 and 2 need no Mac build. Each later milestone ends
with exactly one merge to `cmp-rewrite` (one Mac build). Suggested model: Sonnet; use Fable
for milestone 4 or after a check fails twice.

- [x] **1. Dev loop and fast check** (no Mac build)
  - Build: `fork/dev-tree.sh` (clone NuvioMedia/NuvioMobile at `fork/UPSTREAM_TAG` into
    `../nuvio-work`, apply the patches in `PATCHES` order, commit as baseline;
    `fork/dev-tree.sh save` writes the diff since baseline to `fork/nuvio-share-resume.patch`).
    Add that patch to `PATCHES` in `fork/build_from_source.py` and to whatever list
    `fork/check_upstream.py` uses. `fork/check.sh`: patches apply cleanly + clipfinder unit
    tests, printing only failures and a one-line summary. `.github/workflows/fork-check.yml`
    runs `fork/check.sh` on Linux for pull requests. First real code: `AppDeepLink.Clip(url)`
    for `nuvio://clip?url=...` in `AppUrlBridge.kt`, with tests in `AppUrlBridgeTest.kt`.
  - Settle: which Gradle test task runs commonTest on Linux without a Mac (try the desktop
    or Android host test target); write the answer into CLAUDE.md.
  - Done when: "Fork check" is green on the pull request and takes under 15 min.
  - Try it: GitHub, Actions tab, "Fork check" shows a green tick.
  - Files: fork/dev-tree.sh, fork/check.sh, fork/build_from_source.py, fork/check_upstream.py,
    .github/workflows/fork-check.yml, CLAUDE.md, work tree AppUrlBridge.kt + its test.

- [x] **2. The matcher** (no Mac build)
  - Built in `features/clipfinder/`: `ClipText.normalize` (lowercase, Unicode letters and digits;
    drops [music]/(laughs), speaker labels, leading dashes/notes; joins "2 00 8"). `ClipMatcher.match`
    counts distinct word triples shared with each episode. A hit needs a different hit from a
    different cue within 45 s; hits form time clusters (gap 60 s); clusters with at least 25% of
    the hits form the span. Confident = 4+ hits in the main cluster, 15%+ of the clip's triples,
    and 2x the runner-up. Order and speed do not matter.
  - Tests (made-up subtitles, never real show text): exact lines; 30% wrong words; half the
    lines missing (music); lines out of order (edited clip); two similar episodes; wrong
    show rejected; movie (one long file); empty transcript.
  - Done when: all those tests pass in the fast check.
  - Try it: Actions tab, open "Fork check", the test list shows the cases above.
  - Files: clipfinder/ClipText.kt, ClipMatcher.kt, ClipModels.kt, tests beside them.

- [x] **3. Share sheet to Clip finder screen** (Mac build 1; verified on Mo's phone 2026-11-15)
  - Build: `iosApp/ShareExtension` target (accepts 1 web URL), declared the way
    DownloadsWidgetExtension is; it opens `nuvio://clip?url=`. If the open is refused, post a
    notification that opens Nuvio. Main app: document type for movie files, routed to the
    same place. Compose `ClipFinderScreen` showing the link or file name and the stage
    names, reached from `MainAppContent.kt` on `AppDeepLink.Clip`. Signing script: bundle
    ID + profile for the new extension next to the widget one.
  - Done when: TestFlight build installs; TikTok and Instagram share sheets list Nuvio;
    tapping it opens Clip finder with the link; a saved video shared from the Files app ("Open in Nuvio") does the same (Photos needs an App Group; later).
  - Try it: open a TikTok, Share, Nuvio.
  - Files: iosApp.xcodeproj/project.pbxproj, iosApp/ShareExtension/*, iosApp/iosApp/Info.plist,
    clipfinder/ClipFinderScreen.kt, MainAppContent.kt, fork/nuvio_testflight.py.
  - Wait for OK before starting (touches 3+ files and signing).

  (Implementation notes for 3: docs/plan-notes/milestone-3.md. Large; open only if you need them.)

- [x] **4. Read the link** (Mac build 2; the riskiest step, one session only)
  - Build: `ClipLinkReader` (follow short links; caption from the TikTok page metadata, since
    oEmbed no longer has it; Instagram embed
    page) -> `ClipInfo`. Parsing is tested against saved sample responses in commonTest.
    `ClipAudio.swift`: load the platform's embed player off-screen, take the video's
    address from the page, read up to 6 min of audio into memory. Nothing written to disk.
  - Done when: for Mo's test links Clip finder shows the caption and "audio: N seconds".
  - If audio fails for a platform after this one session: stop, write it under Known
    problems, and make that platform ask for the saved video instead. Do not keep trying.
  - Try it: share each test link; read the caption and the seconds shown.
  - Files: clipfinder/ClipLinkReader.kt + tests + fixtures, iosApp/iosApp/ClipFinder/ClipAudio.swift.

- [x] **5. Hear and read the clip** (Mac build 3)
  - Build: `ClipTranscriber.swift`: Apple Speech with on-device recognition required, for
    link audio and for a shared video file (audio pulled with AVFoundation). Normalise
    loudness, then recognise 30 s chunks and add each chunk's offset (one request on a long
    file only returns the last sentence; seen on the Mac 2026-11-15). Apple Vision
    text recognition on about 1 frame per second of a shared file for burned-in captions.
    Merge into `ClipLine`s and pass to Kotlin. Add the Info.plist permission text. Check
    Apple's current docs for the newest on-device speech API before coding.
  - Done when: Clip finder shows the recognised lines for the test clips, and a shared
    video file still works in airplane mode.
  - Try it: airplane mode on, share a saved clip to Nuvio, read the lines.
  - Files: iosApp/iosApp/ClipFinder/ClipTranscriber.swift, Info.plist, clipfinder bridge file.

- [x] **6. Find it and play it** (Mac build 4)
  - Build: `ShowGuesser` (caption + hashtags -> search -> top 3; "S2E5" hints first),
    `EpisodeSubtitleSource` (episode list, add-on subtitles 6 at a time, disk cache capped
    at 50 MB, early stop), wired to `ClipMatcher`. Candidates list on Clip finder. Tap ->
    normal streams screen -> player with `initialPositionMs` = moment minus 10 s, as an
    explicit start time (do not write fake watch progress). "From clip start / after the
    clip" switch.
  - Tests: guesser on sample captions; subtitle source with a fake add-on (cache, early stop).
  - Done when: SPEC checks 4, 5, 6 and 9 pass on Mo's test clips.
  - Try it: share a test link, tap the top candidate, pick a stream.
  - Files: clipfinder/ShowGuesser.kt, EpisodeSubtitleSource.kt, ClipFinderScreen.kt,
    streams/player hand-off (StreamLaunchStore.kt or StreamsScreen.kt), tests.
  - Wait for OK before starting (touches 3+ files).

  (Implementation notes for 4-6: docs/plan-notes/milestone-4-6.md. Large; open only if you need them.)

- [x] **7a. Find the show without a good caption** (Mac build 3; notes below)
  - Phone 2026-11-16: works (Mo). Its done-when (3) and (6) were not shown yet: they are check 5 of 7c.
  - Why: Mo's first phone test (2026-11-16) read the link and heard 11 lines, then stopped at "Show guesses:
    none" for the caption "The best part of Modern family.❤️❤️#edit #movieedit #modernfamily #fyp #viral".
  - Build (Mo's picks of 2026-11-16): smarter reading of the caption (hashtags glued to emoji, half-capitalised
    names, words after "of"); names compared squashed against known titles (shows of earlier clips, popular
    catalog titles) and search results; the poster's handle, the site's hashtag list, sound title and keywords
    as clues; text on the video frames (Apple Vision); "previously on ..." and spoken season/episode numbers;
    a quick check of the names heard ("Nancy") against one subtitle file per suspect; Apple's on-device model
    as a weak clue (iOS 26, iPhone 15 Pro Max); a small memory of shows and posters of earlier clips; the
    type-the-show box that reuses what was heard; Details lists every search tried. Not built (Mo): Continue
    Watching or library candidates, episodes near his watch progress.
  - Done when: (1) "Fork check" is green, including the tests with that caption; (2) on the phone that clip
    reaches a Modern Family episode; (3) a clip with no caption (shared video file) reaches its episode after
    typing the show, with "Listening" run once; (4) a second clip of the same show or poster shows "shared
    before" or "this poster before" in Details; (5) Details shows `Text on screen`, `Known titles`, `Searches`
    and, when the clues are weak, `Apple's model`; (6) no clip ever stops only because the caption is empty.
  - Try it: share the Modern Family clip again; then a saved video from Files and type the show's name.
  - Files: clipfinder/* (13 Kotlin files, 9 test files), iosApp/iosApp/ClipFinder/ (2 new Swift files, 1 changed).
  - Wait for OK before starting (25 files, a new stored text on the phone).

  (Implementation notes for 7a: docs/plan-notes/milestone-7a.md. Large; open only if you need them.)

- [ ] **7b. Fallbacks, tuning, ship** (Mac build 6; as before. Do 7c, 7d and 7e below FIRST: 7b tunes with their Match and Timings lines)
  - Build: clear failure messages (SPEC 8), 60 s stage limit with a message, tune matcher thresholds on Mo's
    real clips, flip the default to "After the clip" if Mo still wants SPEC 6 as written, add a Clip finder
    section to FORK.md.
  - Tune the 15% clip-share bar on Mo's real clips. In simulation, correct matches on noisy 6-min clips (45% wrong words) were confident only 72% of the time. Consider measuring share against matchable lines.
  - Done when: every SPEC check passes on the phone.
  - Try it: one clip of each kind: named show, no caption, music only, movie.
  - Files: clipfinder/*, FORK.md.

- [ ] **7c. Open the YouTube video, fix Instagram** (Mac build 4, together with 7d; notes below)
  - Why (Mo, 2026-11-16, after 7a worked): many clips are cut from a YouTube video, often not from a show at all
    (interviews, podcasts). And an Instagram reel stopped at "Video address found: no"; its caption was read as
    "585K likes, 550 comments - handle on December 15, 2025: "...", with the counts and quote marks in it.
  - Build: search YouTube with words from the page (no account, no API key of ours), read the captions of up to
    6 videos while the clip is listened to, keep only videos whose captions match what was heard (the same
    matcher as for episodes) and open the YouTube app at that moment: by itself when it is the only sure answer,
    on a tap otherwise. Instagram: try the embed page and the post page for the video address (never a blob:
    address), clean the og:description into caption + handle, and when there is still no video but the caption
    names a show, offer that show's page (episode list) and the type-the-show box. Details lists every
    Instagram page tried, every YouTube search and why a video's captions could not be read.
  - Done when: (1) "Fork check" is green, including the new YouTube, Instagram and pipeline tests; (2) on the
    phone a clip cut from a YouTube interview (no show) opens the YouTube app within 10 s of the clip's moment;
    (3) a show clip that is also on YouTube shows the episode first and the YouTube card below, and nothing
    opens by itself; (4) the Instagram reel that failed shows `Instagram: ...` in Details and either reaches
    listening or offers the show named in its caption; its `Caption` line has no "likes" and no quote marks,
    and `Author` is the handle; (5) 7a's open checks: a saved video with no caption reaches its episode after
    typing the show with "Listening" run once, and no clip stops only because the caption is empty.
  - Try it: share a clip of a YouTube interview or podcast; share a show clip; share the Instagram reel again;
    share a saved video from Files and type the show. Send a screenshot of Details for each.
  - Files: clipfinder/* (7 new, 6 changed Kotlin; 6 new test files, 1 changed), MainAppContent.kt (one line),
    iosApp/iosApp/ClipFinder/ClipPageReader.swift (page script only; droppable).
  - Wait for OK before starting (20+ files; a new kind of network use: YouTube's own page key).

- [ ] **7d. Faster and more accurate** (Mac build 4, together with 7c; notes below)
  - Why: Mo finds the search slow. Nothing on the screen says where the time goes, so first measure, and
    change only what the code shows is serial waiting.
  - Build: a `Timings` line in Details (seconds per stage, work beside the stages, total); while the clip is
    listened to, the show the page names strongly (score 90+) has its episode list and up to 36 subtitle files
    fetched into the cache, and YouTube is searched; episodes whose summary holds a rare word that was heard are
    tried earlier; a `Match` line with the numbers behind "sure" (shared phrases, share, runner-up) for 7b's
    tuning. No matcher threshold changes (that is 7b, with these numbers).
  - Done when: (1) "Fork check" is green, including the timing, ranking and prefetch tests; (2) every run on the
    phone ends with a `Timings` line; (3) for a clip whose page names the show (an exact hashtag), Details shows
    `Fetched while listening: <show>: N subtitle files` and the `subtitles` stage after listening is shorter
    than the `prefetch` work beside it; (4) the hypotheses H1-H4 of decision 9 are written down as confirmed or
    not, with the Timings lines of Mo's test clips, in docs/LESSONS.md or under "Later".
  - Try it: share the Modern Family clip again and read `Timings`, `Fetched while listening` and `Match`.
  - Files: in the 7c list (ClipTimings, ClipPrefetch, ClipEpisodeRank, ClipShowSearch, pipeline, session).

- [ ] **7e. Pick the show, land on the right moment** (Mac build 5, after Mo's phone check of 7c-7d; notes below)
  - Why (Mo, 2026-11-16): typing the show should give a list to tap, not a guess; and on some streams playback
    lands a few seconds off, because the subtitle file the clip was matched with can come from another release
    than the stream he picks.
  - Build: (1) under "Know the show?" a pick list fills as Mo types (poster, name, year, Series or Movie), from the
    catalogs' search plus the titles Nuvio knows, with the squashed-name matching of `ClipNames`; a tap searches
    exactly that show with what was already heard (no second listen). (2) Play-time check: when a stream opened
    from a Clip finder answer starts, the subtitle add-ons are asked what the player asks them (file name, size,
    hash); when they give a file made for this video, the clip's matched lines are found in it (offset, plus the 4%
    PAL speed difference) and the player seeks there ONCE, never after Mo moved himself. A toast and Details say
    what happened, e.g. "Moved to the matching line in this video's subtitles (+3.2 s)" or "Kept the clip time: no
    subtitles for this video". (3) Only in a stream list opened from Clip finder: the best match is pinned on top
    under "Best match for the clip" and up to 5 streams are tagged "Best match"; the order does not change, and
    Details says why (`Stream order`). (4) Lead-in 10 s -> 15 s.
  - Done when: (1) "Fork check" is green, with the new `ClipAlignTest`, `ClipPlayCheckTest`, `ClipStreamRankTest`,
    `ClipShowPickerTest` and the changed pipeline and state tests; (2) on the phone, typing "modern fam" lists Modern
    Family with poster and year, and a tap reaches the episode with "Listening" run once; (3) after an answer and a
    stream, a toast appears within 60 s of playback, Details has `Player` and `Player subtitles` lines, the player
    jumps at most once, and not at all when Mo seeks first; (4) a stream list opened from a normal show page looks
    as before; one opened from Clip finder has a `Stream order` line, and a pinned "Best match for the clip" exactly
    when that line starts "best match"; (5) Details has `Matched subtitle` after every search with an answer.
  - Try it: share the Modern Family clip; type "modern fam" and tap the show; tap the answer and a stream; read the
    toast. Then once more, and seek away in the first seconds: nothing may move you back. Screenshot Details each time.
  - Files: clipfinder/* (6 new, 4 rewritten, 6 edited Kotlin; 4 new test files, 2 edited), upstream
    `PlayerScreenContent.kt` (1 import + 1 call; new to the patch), `StreamDestination.kt` (already the fork's;
    3 imports, 1 call, 2 lines changed). No Swift, no new dependency, no new permission.
  - Wait for OK before starting (20+ files, one more upstream file in the patch).

  (Implementation notes for 7c-7d: docs/plan-notes/milestone-7c-7d.md. Large; open only if you need them.)

- [ ] **7f. Speed-ups (PR #6, 2026-11-18)** Fable ideas, Sonnet built, Opus reviewed. Search while listening
  (warms caches), sliding window of 6 subtitle files, parallel show guesses, answer shown before YouTube, stop listening
  early on a decisive match whose start is in the first 8 s, disk-cached subtitles matched first, episode lists cached
  1 day and "no English file" 7 days, top shows interleaved, Instagram embed beside the page read, iOS 26
  SpeechAnalyzer with the old engine as fallback. Tick after Mo's phone check (Timings line, Modern Family still found).

- [ ] **7g. Cut-up clips (2026-11-18)** Mo: still find the show when parts in the middle are cut out.
  `ClipMatcher` also counts the longest run of hits in clip order (hops up to 3 min) as a scene; no
  extra network or audio work, about 2 ms more per 24 episodes on a laptop. Tests: single lines a
  minute apart, middle cut out, wrong order, too far apart, stray openers, repeated piece, stray bridge,
  scattered lines in a wrong episode. Pieces of only 4 words at the ends of a cut clip are not used. Tick after Mo's phone check with a cut-up clip.

- [ ] **9. Smoother Clip finder + a way in from the app** (one pull request, one Mac build; plan: docs/CLIPFINDER-SMOOTH.md)
  - [ ] 9a. Open Clip finder from inside the app (Library icon, Settings row, paste a link)
  - [ ] 9b. A clearer screen (moving progress, one clear Play button, Details closed by default)
  - [ ] 9c. Fewer dead ends (search-only retry, second try for the page, restart after the background)
  - [ ] 9d. Recent clips; the same clip twice answers at once
  - [ ] 9e. Faster (Mo: "don't love the delay"): fill the show after a find, 10 fetches at a time, frames beside listening, shorter page floor, iOS 26 in two passes
  - Built 2026-11-28 in the order 9a, 9e, 9c, 9b, 9d; Fork check green; merged in one pull request (#8).
  - Tick after Mo's phone check: the scissors icon in Library and the row in Settings open Clip finder and a
    pasted link runs; leaving Nuvio for 30 s mid-run does not lose the run; the same clip shared twice answers
    at once and is listed under Recent clips; a second clip of the same show is faster (`Kept for next time` on
    the first, a shorter `Timings` line on the second); a clip over 100 s on iOS 26 shows two `Listening` lines.

- [ ] **10. Better YouTube finding** (Mo 2026-11-28: a podcast clip should bring up the full video at that part; one pull request, one Mac build; plan: docs/CLIPFINDER-YOUTUBE.md)
  - [ ] 10a. Search YouTube again after listening (text on screen, hashtags as words, a heard phrase)
  - [ ] 10b. The full video first (a second search for videos over 20 minutes, 8 videos a round, links in descriptions)
  - [ ] 10c. The YouTube answer is shown when it is known, not after the episode search
  - Built 2026-11-28 (Sonnet built, Fable planned and reviewed). Kotlin only. The model search words and
    opening a long video at once are parked under Later in docs/CLIPFINDER-YOUTUBE.md.
  - Tick after Mo's phone check: the divorce lawyer podcast clip shows the full video under "On YouTube" and a
    tap opens it at that part. If not, Details tells where: `YouTube searches` (the `(long)` counts),
    `YouTube searches 2`, `YouTube captions`, `YouTube links`, `YouTube match`.
  - Bug 2026-11-28 (Mo: "It's not skipping to the right part of the YouTube video"): two causes found in the code.
    A passage said twice (an opening teaser) started the span at the teaser; YouTube opened 15 s early. Fixed:
    the later place wins, YouTube opens 3 s early, and `YouTube match` in Details now says where ("at 2:05 to
    3:10"). Mo's clip could not be read here, so his phone check decides: SPEC 31.

- [ ] **11. More speed and accuracy, and a downloads check** (Mo 2026-11-30; one pull request, one Mac build; plan: docs/CLIPFINDER-IDEAS.md)
  - [ ] 11a. Kept shows first: what was heard is matched with the subtitle files already on the phone before any guessing
  - [ ] 11b. Apple's model is not waited for when a clue already names a show; it is asked only when that search fails
  - [ ] 11c. Downloads: a new link more than once per download, a network failure tried again by itself (2 times), a link that expired while Nuvio was closed gets a new one on the next open
  - Fable planned, Sonnet built, Opus reviewed. Kotlin only. Not merged until Mo says so.
  - Tick after Mo's phone check: a second clip of a show found before shows `Kept shows: found in ...` in Details and a
    short `Timings` line; a clip whose caption names the show shows `Apple's model: not waited for`.

- [ ] **8. Arabic** (after v1 ships; Mo wants it). Speech locale picked from the show's
  language or a setting; Arabic subtitles from OpenSubtitles; Arabic text normalising
  (diacritics, letter forms). Test clip: Love Is Blind: Habibi (on Mo's Mac).

  (Implementation notes for 7e: docs/plan-notes/milestone-7e.md. Large; open only if you need them.)

## Later (parked, not v1)
- "Listen" mode: Nuvio records ~10 s of any app's sound through iOS screen broadcast. Works
  for every app and never breaks when a site changes, but takes more taps.
- ShazamKit: recognise the show's theme song or soundtrack in the clip (needs a new app capability and a
  signing change). Parked by Mo 2026-11-16.
- Candidates from Continue Watching and the library, and episodes near Mo's watch progress first: dropped by Mo
  on 2026-11-16 (what TikTok shows him is not what he watches).
- Clip finder memory: a "forget" button; counting shows per poster instead of keeping the last one.
- More popular titles (second catalog page, more catalogs); the poster's display name as a clue; the sound
  title as a search phrase when it is not "original sound".
- The new iOS 26 SpeechAnalyzer for listening; more or smarter frame times for the text on screen.
- Android. Other languages. Mirrored caption reading.
- From 9 (2026-11-28): a clip opened from Recent clips plays at its stored time with no per-stream line-up (no
  lines are kept; keep 12 anchor lines per entry if the time is often off); an Instagram clip found before still
  starts one embed request that is then dropped; a notification when a run ends in the background; jump straight
  to the streams when the answer is sure; pick a video from Photos on the start screen; more speed once a
  `Timings` line from the phone shows where the time goes.
- Fold the three older patches and this one into fewer, smaller patches.
- From 7c-7d (each comes back when the named Details line shows the need): stop listening early once a match is
  confident (`listen` over half of `total`); a sliding window of 6 subtitle files instead of batches (`subtitles`
  long with few episodes); reading frames while the clip downloads (`frames` over 3 s); Instagram's GraphQL route
  (all three `Instagram` tries say `video key no`); another YouTube captions route if every video says `captions
  need YouTube's token`; YouTube captions in other languages (with milestone 8); split `ClipFinderPipeline.kt`
  (341 lines) by moving the native `call` into its own file.
- From 7e: compute the OpenSubtitles file hash on iOS (`computeVideoHash` returns null there), so the add-ons can
  name this video's own subtitle file (when `Player subtitles` keeps saying "their usual list"); check each stream's own
  subtitle file before playing instead of after; a real reorder of the stream list by best match (needs a
  `StreamsScreen` edit).
