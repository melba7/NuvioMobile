# Clip finder and downloads: new ideas (milestone 11, 2026-11-30)

Mo asked for more ideas to make Clip finder faster and more accurate, and for the same check of
downloads. Read from the code as it is after pull requests #8, #9 and #10. Nothing here repeats what
those shipped. Every gain is an estimate until a `Timings` line from the phone confirms it.

## Clip finder, ranked

| # | Idea | Gain | Risk | Built now |
|---|------|------|------|-----------|
| 1 | **Kept shows first.** Before guessing the show, match what was heard against every subtitle file already on the phone (shows found before). No network. A decisive match is the answer. Also runs in the search beside listening, so listening can stop early with no clue on the page. | Speed: skips the guess (searches, Apple's model), episode list and downloads for a show found before. Accuracy: a clip with no caption, hashtag or name is still found when its show was found before. | Low. The same matcher and the same "decisive" bar decide. Costs disk reading, so it has a 2 s budget and a file cap. | Yes (Kotlin) |
| 2 | **Do not wait for Apple's model when a clue already names a show.** Today a caption that names the show (score 85) still waits up to 12 s for the model before any subtitle is read. Search first; ask the model only when that search finds nothing sure. | Speed: up to 12 s on the most common kind of clip. | Low. The model is still asked when the first search fails, so no answer is lost. | Yes (Kotlin) |
| 3 | **Lines as they are heard on iOS 26.** The new engine gives all lines at the end of a pass; send them while it works, so the search beside listening and the early stop get more to work with. | Speed on long clips, if `listen` is still a large part of `Timings`. | Medium. Swift, compiles only in the Mac build. | No: needs a `Timings` line first |
| 4 | **Read the captions burned into the clip** (about one frame a second, not 5 frames) and match them like heard lines. | Accuracy on clips with loud music, where speech is misheard. | Medium. Swift, and several seconds of frame reading. | No: next round |
| 5 | **Top up kept shows** when Clip finder's start screen opens (the fill after a find stops after 3 minutes or at the next clip). | Speed for the next clip of a show. | Low; uses data in the background. | No: only if idea 1 proves useful |
| 6 | **A scene that is also in the next episode's recap** should not make the answer unsure. | Accuracy on dramas, rare. | Low. | No: wait for a real case |

Looked at and dropped: more fetches at a time (add-on limits unknown), a longer life for cached episode
lists (new episodes are what clips are made of), mishearing word lists (English-only, small gain).

### How 1 is built
`ClipKeptShows`: the shows in `ClipMemory` (most shared first, at most 8), each with its cached episode
list read even when older than a day (it only names the files), searched with
`EpisodeSubtitleSource.search` and a deadline already passed, so nothing is fetched. Best episodes carry
over from show to show; stop at a decisive match, after 2 s, or after 1,000 files. Skipped for a typed
or picked show. Details: `Kept shows` note and a `kept shows` lap in `Timings`.

### How 2 is built
`ClipShowFinder.find(patient = false)`: with a suspect at 70 or more, step 5b does not wait and sets
`modelSkipped`. `ClipShowSearch` searches; when the top answer is not confident and the model was
skipped, it asks again with `patient = true` and searches only the shows not searched yet, keeping the
best so far.

## Downloads (iPhone), from a read of the code

| # | Finding | For Mo | Built now |
|---|---------|--------|-----------|
| D1 | Only one automatic new link per download, ever (`resolveAttempts` is never reset by progress). | A big file whose link expires twice ends Failed. | Yes (shared Kotlin): the count resets once a new link has delivered 1 MiB |
| D2 | A network failure is never tried again by itself after the 3 quick tries. | After 2 minutes of bad signal an item stays Failed until tapped. | Already fixed by pull request #11, merged the same night |
| D3 | A link that expires while Nuvio is closed shows Failed on the next open instead of getting a new link. | Episodes of an overnight season need a manual Retry. | Already fixed by pull request #11 |
| D4 | No free-space check before a download starts. | A too-big download fills the phone, then fails. | No: the expected size is often a guess; needs Mo's OK |
| D5 | Queued episodes are not started when iOS wakes Nuvio in the background. | The rest of a season waits until Nuvio is opened. | No: iOS-only code, cold start risk |
| D6 | An expired link throws away what was downloaded. | A file paused at 90% starts again from zero the next day. | No: large and risky |
| D7 | Pause at the very end leaves "Paused" at 100%; the mobile-data setting can be forgotten in a background start. | Rare, small. | No |

Found fine: delete and delete all, pause and resume, Wi-Fi/any-network moves, back-off, storage totals.
