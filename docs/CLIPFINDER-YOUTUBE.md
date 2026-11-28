# Clip finder: better YouTube finding (milestone 10)

Mo, 2026-11-28: "Improve detection of YouTube videos. Like podcast of that divorce lawyer clip should
bring up full video and that part of it."

Kotlin only. No Swift, no stored data, no new dependency. One pull request, one Mac build.

## What is wrong today (read from the code, not measured)

1. For a shared link YouTube is searched once, before listening, with the page's words only. The text
   on screen (podcast or guest name) and what was heard are never searched.
2. Only 6 videos are checked and nothing prefers long ones, so short re-cuts of the clip fill the
   list and the full video is never read.
3. A YouTube answer is shown only after the episode search has ended.

Which of these hit Mo's clip is not known (no Details screenshot). The new Details notes below tell.

## 10a. Search again after listening

- `ClipYouTube.laterQueries(clues, lines, asked)`: at most 3 new searches, in this order, leaving out
  any that is in `asked` (compared without case):
  1. the text on screen (same rule as in `queries`: first 3 pieces),
  2. the hashtags as words: up to 3 of `ClipNames.tags(clues.copy(author = ""))` through
     `ClipNames.core`, each 5+ letters, joined with spaces into ONE search,
  3. a heard phrase: the first 8 words of the heard line with the most words, only when that line
     has 6+ words.
- `ClipYouTubeFinder.collect(queries, known, tag, onNote): ClipTubeFound` replaces
  `collect(clues, onNote)`. `ClipTubeFound(videos, key, asked)` is what the rounds so far gave. A round
  never reads a video that is in `known.videos`, uses `known.key` when it has one, and returns
  `known` plus its own videos and queries. `tag` is added to the note labels so the second round does
  not overwrite the first ("YouTube searches", "YouTube searches 2").
- Round 1 as today: `ClipYouTube.queries(pageClues)`, started before listening for a link, after it
  for a file. Round 2 starts when listening is over and round 1 is done.

## 10b. The full video first

- `ClipYouTube.searchUrl(query, long = false)`: with `long` the filter is `sp=EgQQARgC` (videos only
  and over 20 minutes) instead of `sp=EgIQAQ%253D%253D`.
- In each round the first 2 queries are also asked with `long = true`. All searches of a round still
  go out together. The note lists them apart: `"words": 8, "words" (long): 5`.
- Videos to read: by rank across the searches, the long searches first within a rank, each id once,
  not in `known`, at most 8 per round (was 6), 4 at a time (was 3).
- Links in descriptions: `ClipYouTube.player` also reads `videoDetails.shortDescription` and keeps
  the YouTube video ids linked there (`youtu.be/<id>`, `youtube.com/watch?v=<id>`; not its own id; at
  most 3) in `ClipVideo.links`. After a round's videos are read, at most 2 linked ids from videos
  shorter than 20 minutes (and with a known length) that are not read yet are read too. Note
  "YouTube links": `2 followed`.
- `ClipYouTube.verify` is unchanged: among matching videos the longest comes first.

## 10c. Show the YouTube answer when it is known

- New `ClipTubeRun` (own file) holds one run's YouTube work, moved out of `ClipFinderPipeline.kt`
  (479 lines): `early(clues)`, `heard(clues, lines)`, `answers()`, `cancel()`.
  `heard` checks the videos of each finished round against the heard lines (`ClipYouTube.verify` on all
  videos so far) and hands matching videos to the pipeline at once, which puts them in
  `state.youtube` while the episode search goes on. `answers()` waits for the last round.
- Unchanged: a sure episode stays on top, and YouTube opens by itself only at the end, by the
  existing `opens` rule. Each round keeps the 60 s limit; a round that runs out keeps what the
  earlier round found.

## Guesses about YouTube (each with how sure, and what happens if wrong)

- H1 (medium): `sp=EgQQARgC` means "videos, over 20 minutes". If wrong the long search gives nothing or
  the same videos; Details shows `(long): 0`. Nothing breaks.
- H2 (high): the Android player answer carries `shortDescription`.
- H3 (low): YouTube's search finds a video by words spoken in it. That is why the heard phrase is the
  last search.
- H4 (medium): for clip-like words short re-cuts fill the first results. That is why the long search exists.
- Cost (estimate): up to 10 searches and about 20 video reads per clip, beside listening and the
  episode search. The `Timings` line in Details shows "YouTube" and "YouTube 2".

## Tests (written first, all words and ids made up)

`ClipYouTubeTest`: the long search address; `laterQueries` (order, hashtags joined, heard phrase,
nothing asked twice, nothing from short lines); description links (both link forms, not its own id,
at most 3). `ClipTubeSamples.playerJson` gets `description`.

`ClipYouTubeFinderTest`: long searches are asked for the first two queries and their videos read
first; a second round skips videos already read, asks for no key again and keeps the first round's
videos; a short video's linked full video is read, a long video's links are not followed.
`FakeTube` gets a way to answer a search by its words.

Pipeline (new file `ClipFinderPipelineTubeTest.kt`, since `ClipFinderPipelineWebTest.kt` has 400
lines): a link whose page words find nothing is found by the search after listening; the YouTube
answer is in the state before the episode search is done.

## Phone check (Mo)

Share the divorce lawyer podcast clip. Pass: an "On YouTube" card shows the full video and a tap opens
it at that part. If it fails, Details tells where: "YouTube searches" / "YouTube searches 2" (with the
`(long)` counts), "YouTube captions", "YouTube links", "YouTube match".

## Later

- Open a long YouTube video by itself as soon as it matches, without waiting for the episode search.
- Search words from the on-device model (needs a Swift edit to the model's fixed instructions).
