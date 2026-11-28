# Clip finder: smoother run + a way in from the app (milestone 9)

Mo, 2026-11-27: "works okay but a little finicky. Clean it up, make it smoother, add a place to
open it in the app." Planned by Fable; Sonnet builds 9a to 9d in order; Fable reviews.
One pull request, one merge to `cmp-rewrite` (one Mac build).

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

Speed: 7f already did the big speed-ups and its phone Timings line never came back. No new
speed guesses here (LESSONS: measure first). 9d makes repeat clips instant. For more, Mo sends a
screenshot of Details from one slow clip.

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
- Swift cannot be compiled here: 9c's Swift block is copied exactly, nothing else in Swift changes.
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

## After the build (Fable review)
Read the saved diff per phase against the "Done when" lines. Look hardest at: the Swift block (it
cannot compile here: balanced braces, main thread, `import UIKit`); upstream files touched beyond
the lines listed; the restart rule looping; history shortcut showing a stale or weak answer; any
test weakened. Fixes go back to Sonnet. Then update SPEC (25 to 28 below), ARCHITECTURE, LESSONS.

## SPEC additions (add to docs/SPEC.md when built)
25. Clip finder opens from inside the app (Library icon, Settings row); a link can be pasted.
26. Leaving Nuvio during a run does not lose it: it finishes or restarts once by itself on return.
27. "Search again" after a failed search does not listen again. A slow page gets a second try.
28. Recent clips are listed and reopen at their moment; the same clip again answers at once.

## Later (not tonight)
- A notification "Found: tap to play" when a run ends in the background (needs a new bridge method).
- Jump straight to the stream list, or auto-play the best match, when the answer is sure.
- Pick a video from Photos inside Clip finder home. Split `ClipFinderPipeline.kt` (over 300 lines).
- Speed work once a Timings line from the phone shows where the time goes.
