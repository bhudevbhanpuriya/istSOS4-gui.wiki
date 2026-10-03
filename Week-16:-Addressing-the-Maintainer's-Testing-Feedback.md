Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano

---
### Task Completed

I performed the following tasks during this week. The maintainer tested both pull requests and reported four issues: three are fixed below, and the fourth was diagnosed and prototyped.

Thing positions in As-Of mode: After a Thing's Location was changed, a snapshot from before the change still drew its marker at the current position. There were two causes:
- The map was always drawn from the live list of Things.
- The link between Things and Locations is not versioned, so even `$as_of` with `$expand=Locations` joins a past Thing to its current Location.

What changed:
- The map now loads the Things as they were at the chosen instant. It places each one from its HistoricalLocations, which are versioned, using the Location's coordinates at that instant.
- Things created later disappear, and Things deleted since reappear.
- The datastream panel reads through the same code. That also fixed its latest value, which showed today's reading because `$as_of` does not filter nested expands.
- A position that cannot be confirmed for the date is drawn faded and marked "≈".
- A Thing deleted since then, whose location links the delete removed, is reported in a notice instead of silently missing.

(Commit b61cfcd, PR #37)

Complete version history: The API returns at most 100 rows per page, and the timeline read only the first page, so a Thing with 120 versions looked deleted. Its history is now read page by page. (Commit 178a8e9, PR #37)

Timeline ticks for moves: Moving a Thing, or correcting its Location's coordinates, creates no new Thing version, so the move had no tick on the timeline. These changes now get their own ticks, timed by their commits. (Commit 0a4408a, PR #37)

History page layout: The comparison used only a central column, and long values such as descriptions, observationType URLs and phenomenonTime intervals were cut off behind scrollbars. Changes:
- The page uses the full window width.
- The side rails sit beside the comparison only from 1280px, and stack below it.
- Values wrap instead of scrolling.
- Very long values, such as polygon coordinates, are capped in height and scroll inside their own box.
- The selected version's commit message is no longer cut off.

(Commit 860bfed, PR #39)

Versions written in the same second: Several versions written within one second shared a start time, which the page used to identify them. This caused React "two children with the same key" errors. Versions are now identified by their commit. (Commit 154ed99, PR #39)

Observation changes on the history page: The Observations entry of a Datastream's history only said "343460 in total — too many to list". Large relations were deliberately not listed, and that total ignored the window. The entry now shows how many times the Observations changed inside the window, computed from two counts without listing any: the versions overlapping the window, minus the Observations existing at its end. That difference equals edits plus deletions. It works for every parent–child relation with a key column, such as `datastream_id`. If the count takes over 10 seconds, it falls back to the previous line rather than show a guessed number. (Commit 8dbd10e, PR #39)

Quality strips for several series: In live mode only one quality strip appeared when two observed properties were plotted, while compare mode showed one per series. I traced this to live mode building a strip for the first series only, and prepared an interactive prototype of one strip per series for review. The fix followed in Week 17.

From-To on observation data: The maintainer asked for `$from_to` to cover the observed data as well as each entity's own fields. I outlined three steps:
- the change count above;
- a list of a Datastream's changed readings;
- the history of a single reading, which the history page already supports.

Branches and reply: Synced my fork's main with upstream, rebased the From-To branch onto the updated As-Of branch, and pushed both. Replied to the maintainer point by point, with the commit for each fix.

Verification and testing: To reproduce the location report, I created two test Things through the API, one moved between two Locations and one deleted. I checked the map at each step in a headless browser, using the actual marker coordinates. The marker followed every move and correction, and the deleted Thing was reported. The change counts matched counts taken directly from the database in 20 of 20 cases, including windows ending on the exact second of an edit. With all fixes running together on the application, 28 of 28 checks passed with no console errors, and tsc --noEmit is clean.

---
### Details can be found in:

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

What do I plan to do next week?

Give each plotted series its own quality strip.

Show who made each change, by making commit authors readable and clickable in the history views.

Keep both branches up to date with main for the maintainer's testing.

---
### Am I blocked on anything?

No, currently I do not have any blocking issues. One limitation needs a backend change. Deleting a Thing also deletes its links to Locations, which are not versioned, so a deleted Thing's past position cannot be recovered. Versioning the Thing–Location link, or keeping it on delete, would solve this.

---

Regards,

Bhudev