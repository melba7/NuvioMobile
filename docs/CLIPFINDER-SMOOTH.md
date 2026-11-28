# Clip finder: smoother run + a way in from the app (milestone 9)

Mo, 2026-11-27: "works okay but a little finicky. Clean it up, make it smoother, add a place to
open it in the app." Later the same evening: "make it as fast as possible. Don't love the delay."
Planned by Fable; Sonnet builds in this order: 9a, 9e, 9c, 9b, 9d (what Mo asked for by name
first); Fable reviews. One pull request, one merge to `cmp-rewrite` (one Mac build).

## What is finicky today (from reading the code, not yet from the phone)
1. The only way in is the share sheet. No screen in the app, no way to paste a link, no list of past clips.
2. Leaving Nuvio while it works (back to TikTok) freezes the run. On return the time limits fire at
   once ("Reading the link took longer than 45 s", "Speech recognition stopped"). Nothing asks iOS for
   extra time and nothing restarts.
3. "Try again" always starts from zero (page, download, listening), even when only the search failed.
4. One slow page load ends the run. There is no second try.
5. The same clip shared twice is worked out twice.
6. The screen reads like a debug log: a "Steps" list, no moving progress, the answer is a text row
   with no button, Details and "Heard" always open.

7. Speed (9e). No Timings line ever came back from the phone, so these are read from the code and
   every saving below is an estimate; the Timings line in Details will confirm or refute each one.
   - Every run waits for fixed things: the page reader never answers before 3 s (6 s for a page with
     no known data), and 5 video frames are read for on-screen text before listening may start.
   - On iOS 26 the whole clip is heard in one pass and the lines arrive only at the end, so 7f's
     "search while listening" and "stop listening early" never run there. Long clips pay for it.
   - A show's subtitles are fetched 6 at a time, and only until the match is found. The next clip of
     the same show fetches the rest again from the network.

## Rules for the builder (every phase)
- Read CLAUDE.md first. Edit only in `/home/user/nuvio-work` (`fork/dev-tree.sh` makes it). Never open
  `fork/*.patch`. After each phase: `fork/dev-tree.sh save`, commit, push to
  `claude/project-thread-4rdcd1`. "Fork check" on the pull request is the only test run (Gradle
  cannot run here). Push early; fix what it reports; do not go on to the next phase while it is red.
- New code goes in new files in `features/clipfinder/`. Each upstream file gets only the lines listed.
  `ClipFinderPipeline.kt` is already 443 lines: add at most the lines listed, logic lives elsewhere.
- Tests first, made-up data only. Check every import and every call's arguments by opening the
  called file (LESSONS 2026-11-17 and 11-18). No new dependency. No new native bridge method
  (the Swift/Kotlin contract in `ClipFinderNative.kt` stays as it is).
- Swift cannot be compiled here: the Swift blocks of 9c and 9e are copied exactly, nothing else in
  Swift changes. Swift is version 5 mode, deployment target iOS 16.1.
- Text shown to Mo is short and plain. Keep `CLIP_FINDER_STAGES` and the Details notes (SPEC 3, 16, 20).

## 9a. Open Clip finder from inside the app (Kotlin only)
- `AppUrlBridge.kt`: new `data object ClipHome : AppDeepLink`. In the `"clip"` branch: no `url`
  parameter gives `ClipHome`; a `url` parameter that is not a valid web link still gives null.
- `MainAppContent.kt`: `ClipHome` joins the existing `Clip, ClipFile` branch with `source = ""`,
  and does not call `activateTab(Home)` (Back must return to where Mo was).
- New `ClipFinderEntry.kt`: `fun openClipFinder() = handleAppUrl("nuvio://clip")`;
  `fun clipLinkUrl(link: String): String` = `"nuvio://clip?url="` + the link percent-encoded;
  `@Composable ClipFinderButton()` (an `IconButton` with `Icons.Rounded.ContentCut`, description
  "Clip finder"). Shown only when `ClipFinderBridge.current() != null`.
- `LibraryScreen.kt` (+1 line): `ClipFinderButton()` just before the `if (onDownloadsClick != null)`
  that holds `LibraryDownloadsButton`.
- `SettingsRootPage.kt` (+ about 9 lines): after the Watch Party row, a `SettingsNavigationRow`
  "Clip finder" / "Find the episode and moment of a TikTok or Instagram clip", same icon,
  `onClick = ::openClipFinder`, same guard. No new parameters threaded through other files.
- New `ClipLinkInput.kt`: `fun firstLink(text: String): String?` = the first `http(s)://` link in
  pasted text, trailing `.,)!"'` trimmed, accepted only if
  `parseAppDeepLink(clipLinkUrl(it)) is AppDeepLink.Clip`.
- New `ClipFinderHome.kt`, shown by `ClipFinderScreen` when `source.isBlank()` (then no
  `ClipFinderSession.start`): header; card "Paste a link" with a `NuvioInputField`, a "Paste" chip
  (`LocalClipboardManager.current.getText()`), and a primary button "Find this clip", enabled when
  `firstLink` is not null, which calls `handleAppUrl(clipLinkUrl(link))`; one muted line: "Or share a
  clip from TikTok or Instagram and pick Nuvio." (9d adds "Recent clips" here.)
- Tests: `AppUrlBridgeTest` (`nuvio://clip` gives ClipHome; `nuvio://clip?url=ftp://x` still null);
  `ClipLinkInputTest` (plain link; link inside a sentence; trailing `)` and `.`; no link; ftp; over
  2048 characters); `ClipFinderNavigationTest` (opening a link from home replaces the home screen).
- Done when: Fork check green. Phone: Library shows the scissors icon, Settings shows the row,
  both open Clip finder; a pasted TikTok link runs like a shared one.

## 9b. A clearer screen (Kotlin only; `ClipFinderScreen.kt`, `ClipFinderParts.kt`, new `ClipStatus.kt`)
- `ClipStatus.kt` (pure, tested): `clipHeadline(state)`: "Reading the link", "Listening to the clip",
  "Searching episodes" (or `state.progress` when set), "Found it", "Best guess (not sure)" when the
  top answer is not confident, "Found on YouTube", and for a failure "Stopped: " + the stage name.
  `clipRunning(state)` = not failed and not Done.
- Status card replaces the Steps card: headline, a `LinearProgressIndicator` while running, and a
  muted line "Step 2 of 3, 14 s" (seconds counted on the screen while running).
- Answer card: the first answer gets a thumbnail (`answer.thumbnail ?: answer.show.poster`), title,
  detail line and a `NuvioPrimaryButton`: "Play from 3:52" (confident) or "Try this one (31%)". The
  two chips stay. Other answers go below under "Other possibilities" as tappable rows, as now.
- Failure card: short headline + the message + the button. Button text is "Search again" when lines
  were heard, else "Try again" (9c makes that button skip the listening).
- One "Details" card, closed by default (tap to open, open by itself after a failure), holding the
  shared link, the notes and the heard lines. Nothing is removed from Details.
- Tests: `clipHeadline` for each stage, weak answer, YouTube only, failure; existing tests still pass.
- Done when: Fork check green. Phone: a run shows a moving bar and seconds; a found clip shows a
  picture and one clear button.

## 9c. Fewer dead ends (Kotlin + one Swift block)
1. Search-only retry. `ClipFinderPipeline.runAgain(previous, emit)` = what `runTyped` does, keeping
   `previous.clues.typed` and `picked`. `ClipFinderSession.retry()`: lines heard and not `noClip`
   gives `runAgain`; else `start(source, restart = true)`. The failure button calls `retry()`.
   Test: after a NO_SUBTITLES failure a retry calls neither `readPage` nor `listen` on the fake.
2. Second try for the page. In `readAndListen`: first `readPage` gets 20 s; on a timeout or no page:
   progress "Trying the link again", note `Link: second try`, second `readPage` gets 25 s; fail as
   today only after both. Tests: fails once then works (run goes on); fails twice (PAGE_FAILED).
3. Coming back from the background. New `ClipAway.kt` (pure, tested): `left(nowMs)`,
   `cameBack(nowMs)` (away 5 s or more opens a 5 s window), `shouldRestart(state, nowMs)` = the
   state is failed, the failure arrived while away or inside the window, and this source was not
   restarted before (one restart per source). `ClipFinderSession.left()/cameBack()` use it; a restart
   calls `retry()` and adds the note `Restarted: Nuvio was in the background for N s`.
   `ClipFinderScreen` calls them from a `DisposableEffect` with a `LifecycleEventObserver` on
   `androidx.lifecycle.compose.LocalLifecycleOwner` (ON_STOP, ON_START; `RootTabHost.kt` shows the import).
   Tests: away 2 s, no restart; away 40 s and failed on return, restart once; second failure, none.
4. Swift, `ClipFinderNativeImpl.swift` only. Add `import UIKit` and inside the class:
   ```swift
   private var background: UIBackgroundTaskIdentifier = .invalid

   private func beginBackground() {
       guard background == .invalid else { return }
       background = UIApplication.shared.beginBackgroundTask(withName: "nuvio.clipfinder") { [weak self] in
           self?.endBackground()
       }
   }

   private func endBackground() {
       guard background != .invalid else { return }
       UIApplication.shared.endBackgroundTask(background)
       background = .invalid
   }
   ```
   Call `self.beginBackground()` in `readPage` and in `listen`, on the line after `self.stopWork()`.
   Call `endBackground()` as the last line of `stopWork()`. Nothing else. (iOS gives about 30 s; the
   handler ends it. It also covers the search for those seconds.)
- Done when: Fork check green. Phone: share a clip, go back to TikTok for a minute, return: the
  run finishes or restarts by itself, and Details says so.

## 9d. Recent clips, and the same clip twice is instant (Kotlin only; stores data on the phone)
- New `ClipHistory.kt`, built like `ClipMemory.kt` (same `read`/`write`/`now` constructor, same
  tab-separated encode/decode with tabs and line breaks cleaned, bad text decodes to empty). Key
  `"history"`. Entry: source, pageUrl, show (metaId, type, name, poster), videoId, season, episode,
  episodeTitle, thumbnail, startMs, endMs, confidence, foundAtMs. Newest first, at most 20, one
  entry per pageUrl (or per source when pageUrl is blank). `find(sourceOrPageUrl)`, `all()`, `clear()`.
- Written where `memory.remember` is called today (confident top answer only). The pipeline gets
  `history: ClipHistory? = null`; right after the page is parsed, `history?.find(pageUrl)` shows
  that answer as Done with the note `Found before: <date>` and returns (no download, no listening).
  "Search again" in Details runs `start(source, restart = true)`, which skips this shortcut.
- Home screen: card "Recent clips" (show, season and episode, time, how long ago); a tap opens the
  stream list at that moment through the same `onOpen`; a "Clear" text button.
- A rebuilt `ClipAnswer` has no anchors and no subtitle link: open `ClipPlayCheck.kt` and make sure
  `ClipPlayTargets.arm` and the player check accept that (add a test), instead of guessing.
- Because this stores data: a subagent reviews the diff against these lines before the commit
  (CLAUDE.md step 6). Nothing leaves the phone. No clip audio or text is stored.
- Tests: round trip with tabs and line breaks; cap of 20; one entry per pageUrl; bad text; pipeline:
  a second run with the same pageUrl never calls `listen`; a restart does.
- Done when: Fork check green. Phone: share the same clip twice, the second answer is immediate;
  Clip finder home lists it.

## 9e. Faster (Kotlin + three small Swift edits)
Kotlin:
1. Fill the show after a find. New `ClipShowFill.kt` (built like `ClipPrefetch.kt`):
   `run(show): Int` loads the episode list and fetches, 4 at a time, the subtitles of every episode
   not yet in the disk cache (`subtitles.cachedCues` is null), for at most 3 minutes; a movie (one
   entry) is skipped. `ClipFinderPipeline` gets `fill: ClipShowFill? = null` (only
   `ClipFinderSession` passes one). At the very end of the success path of `search()`, after the
   YouTube card, for a confident top answer: `clipQuietly { fill.run(top.show) }`, then the note
   `Kept for next time: N subtitle files of <show>`. A new run or a typed search cancels it (it runs
   inside the run's job). Test: after a confident answer the fake counts fetches for the episodes
   that were not searched; a weak answer starts no fill; cancelling the run stops it.
2. Fetch 10 at a time, not 6: the default `inFlight` of `EpisodeSubtitleSource` and `IN_FLIGHT` in
   `ClipPrefetch`. The test "at most six episodes are asked at the same time" becomes ten (same
   test, new number). To see if the add-on pushes back: `cues()` delegates to an internal function
   that also says whether the list request failed (null); the search loop counts those (no shared
   variable), `SearchResult` gets `listFailed`, and the `Subtitles` note becomes
   "31 of 120 episodes, 4 lists failed" when it is not 0.
Swift (copy exactly):
3. Frames beside listening, `ClipFinderNativeImpl.swift`. Two new properties next to
   `afterListening`: `private var framesRunning = false` and `private var afterFrames: (() -> Void)?`.
   `transcribe` and the completion inside `startListening` become:
   ```swift
   private func transcribe(_ file: URL, run: Int, listener: ClipNativeListener, cleanUp: @escaping () -> Void) {
       afterListening = cleanUp
       framesRunning = true
       afterFrames = nil
       DispatchQueue.global(qos: .userInitiated).async {
           let screenLines = ClipFrameReader.read(file)
           DispatchQueue.main.async {
               guard run == self.run else { return }
               if !screenLines.isEmpty {
                   listener.onScreenText(text: screenLines.joined(separator: "\n"))
               }
               self.framesRunning = false
               let work = self.afterFrames
               self.afterFrames = nil
               work?()
           }
       }
       startListening(file, run: run, listener: listener)
   }
   ```
   ```swift
       }, completion: { error in
           guard run == self.run else { return }
           self.transcriber = nil
           let end = {
               self.runAfterListening()
               if let error = error {
                   listener.onFailed(stage: "Listening", message: error)
               } else {
                   listener.onDone()
               }
           }
           if self.framesRunning { self.afterFrames = end } else { end() }
       })
   ```
   In `stopWork()`, before `runAfterListening()`: `afterFrames = nil` and `framesRunning = false`.
   Same file, `ClipSubtitleDiskCache`: `maxBytes` 50 becomes 200, `trimToBytes` 40 becomes 160 (a
   filled show is about 15 MB).
4. Page reader floor, `ClipPageReader.swift`, four edits: `maxPolls = 25` becomes `50`;
   `.now() + 1.0` becomes `.now() + 0.5`; `polls >= 3` becomes `polls >= 4` and `polls >= 6` becomes
   `polls >= 8`; the note becomes `"yes, after \(polls / 2) s"`. (Answers after 2 s, not 3; 4 s, not 6.)
5. iOS 26 engine in two passes, `ClipTranscriber.swift`: a clip over 100 s is heard as its first
   75 s, then the rest, so the lines of the first pass reach Kotlin while the rest is heard (the
   second `Listening` note is what starts Kotlin's search beside listening and early stop).
   New members next to `fastTimeout`:
   ```swift
   private static let fastHeadSeconds = 75.0
   private static let fastSplitOver = 100.0
   private var fastFirst = 0
   private var fastLast = 0
   private var fastHeard = false
   ```
   In `startFast`: the signature becomes `private func startFast(from first: Int = 0)`; replace
   `let all = samples` with
   ```swift
       let seconds = Double(samples.count) / Double(sampleRate)
       let head = first == 0 && seconds > ClipTranscriber.fastSplitOver
       let last = head ? Int(ClipTranscriber.fastHeadSeconds * Double(sampleRate)) : samples.count
       fastFirst = first
       fastLast = last
       let part = samples[first..<last]
   ```
   the `note?("Speech", "trying the faster iOS 26 engine")` line gets `if first == 0 { ... }` around
   it, and `ClipAudioReader.wav(all[0..<all.count], ...` becomes `ClipAudioReader.wav(part, ...`.
   `fastDone` gets `@available(iOS 26.0, *)` above it and its body after the two file lines becomes:
   ```swift
       guard let words = words, !words.isEmpty else {
           if fastHeard {
               partIndex = Int(Double(fastFirst) / Double(sampleRate) / ClipTranscriber.stepSeconds)
           }
           note?("Speech", fastHeard ? "iOS 26 engine stopped, the older one hears the rest" : "iOS 26 engine gave nothing, using the older one")
           started = Date()
           nextPart()
           return
       }
       fastHeard = true
       note?("Listening", String(format: "iOS 26 engine, %.0f s", Date().timeIntervalSince(started)))
       committed = words
       partOffset = Double(fastFirst) / Double(sampleRate)
       partLength = Double(fastLast - fastFirst) / Double(sampleRate)
       sendLines()
       if fastLast < samples.count {
           note?("Listening", "iOS 26 engine, rest of the clip")
           startFast(from: max(0, fastLast - 2 * sampleRate))
       } else {
           finish(nil)
       }
   ```
- Estimates (to be checked against the phone's Timings line): frames and page floor, 2 to 5 s off
  every run; 10 at a time, a first search of a long show about a third shorter; fill, the next clip
  of the same show searches from disk in a second or two instead of 10 to 25 s; two passes, long
  clips only.
- Done when: Fork check green. Phone: Details of a second clip from the same show says its
  subtitles came from the cache and `Timings` shows a short `subtitles` stage; a clip over 100 s
  shows two `Listening` lines.

## After the build (Fable review)
Read the saved diff per phase against the "Done when" lines. Look hardest at: every Swift edit (it
cannot compile here: balanced braces, main thread, `import UIKit`, `@available` on `fastDone`, the
frames and listening ends both firing exactly once); upstream files touched beyond
the lines listed; the restart rule looping; history shortcut showing a stale or weak answer; any
test weakened; the fill not starting on a weak answer and stopping when a new clip starts. Then look
once more for delay: any wait in the run that is a fixed number, any two network calls made one
after the other that could go together. Fixes go back to Sonnet. Then update SPEC (25 to 29 below),
ARCHITECTURE, LESSONS.
After the merge: the Mac build is the first time the Swift compiles. Check the TestFlight workflow
run about 80 min later; a Swift error is fixed forward on a new branch at once.

## SPEC additions (add to docs/SPEC.md when built)
25. Clip finder opens from inside the app (Library icon, Settings row); a link can be pasted.
26. Leaving Nuvio during a run does not lose it: it finishes or restarts once by itself on return.
27. "Search again" after a failed search does not listen again. A slow page gets a second try.
28. Recent clips are listed and reopen at their moment; the same clip again answers at once.
29. A second clip from a show found before is searched from the phone's own cache. Nothing waits
    on a fixed timer longer than 2 s. Details still ends with the `Timings` line.

## Later (not tonight)
- A notification "Found: tap to play" when a run ends in the background (needs a new bridge method).
- Jump straight to the stream list, or auto-play the best match, when the answer is sure.
- Pick a video from Photos inside Clip finder home. Split `ClipFinderPipeline.kt` (over 300 lines).
- More speed once a Timings line from the phone shows where the time is left: stream the iOS 26
  lines as they are heard; warm up Apple's model; read the sound without the whole video file.
