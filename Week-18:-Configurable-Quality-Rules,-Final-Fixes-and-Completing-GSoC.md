Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano

---
### Task Completed

I performed the following tasks during this week:

Customize resultQuality: Users can now decide how resultQuality is read, which answers the open question in my Week 12 report. A Customize resultQuality button beside the quality legend opens a three-step view inside the chart window:
- **Choose a starting point:** the current rules, or a preset for the istSOS index, ftp2istsos4, mqtt2istsos4 or a blank list. Each shows how many of the stored values it explains.
- **Edit the rules:** =, ≠, <, ≤, >, ≥, between and one of. The first matching rule wins, there's a fallback for unmatched values, and any rule that can never be reached gets a warning.
- **Review and save:** check the pass rate and the values whose verdict changes before saving.

While editing, the chart shows the current and the new verdicts as two strips. Rules are personal: they stay in the browser, per Datastream or per data source, and never change the stored data. A reading with no value is always "not checked", whatever the rules say. Other details:
- the default rules give exactly the previous verdicts;
- the reading details panel names the rule behind a verdict;
- snapshot comparison judges both snapshots with the same rules;
- the export adds a verdict column for Datastreams with custom rules.

(Commit 8cb483b, PR #37)

Deletion problem reported upstream: Opened istSOS4 issue #222 with the root cause, reproduction steps through the API and in SQL, and a proposed fix. A delete runs an UPDATE and a DELETE in one transaction, and the history trigger stamps both with the transaction's start time. So the version carrying the DELETE commit gets an empty time range that no `$as_of` or `$from_to` query can match. The proposed fix closes that version with an inclusive end bound, together with a change to how equal bounds are serialised. I also worked out what the As-Of and From-To interfaces will need once the fix is merged. (istSOS4 issue #222)

Quality strip hover and click: With the cursor on a quality strip, the crosshair snapped to the edge of a run instead of the nearest reading, so on a long run the tooltip could name a reading days away. It now snaps to readings exactly as it does over the plot, in live mode, As-Of, comparison and the rules preview. Clicking a strip opens that reading's details. (Commit 2f3d666, PR #37)

Validity periods without sideways scrolling: At the maintainer's request, the validity periods row now always fits its column. Bands share the space left after the gaps. A band too narrow for its labels hides them, and they still show on hover. Beyond twenty versions the gaps shrink, so a full page of 100 versions fits. (Commit 366454a, PR #39)

Snapshot map on a large deployment: On the maintainer's deployment, with 248 Datastreams, the snapshot map still showed current positions. The Location data was correct. The problem was the request for each Datastream's latest reading under `$as_of`: it timed out after about 50 seconds, and the timeout made the whole snapshot fall back to live data. The latest readings are now a separate request with an 8-second limit. If it does not finish, the map keeps the snapshot positions and says the readings took too long; live readings are never shown under a past date. Tested read-only against the maintainer's server, where the 21/09 snapshot now places the station at that date's coordinates in about 10 seconds. (Commit 57579c3, PR #37)

Contact details for administrators: The author card now shows administrators the author's contact details. Email addresses, web addresses and phone numbers are links, "None on record" appears when the user has none, and a note says contact details are visible to administrators only. Other roles see username, role and id, as the backend decides. (Commit b57724e, PR #40)

`$from_to` on observation data (design): Designed how From-To can show which measurements changed in a window, as the maintainer requested. The API already accepts `lower(systemTimeValidity)` and `upper(systemTimeValidity)` in `$filter` under `$from_to`. So it can return only the versions that began or ended inside the window, and the counts match the database exactly. On the maintainer's deployment, which holds 34 million observations, a count takes about a second and a page of 100 changes about 1.5 seconds. Plain `$from_to` would instead return every observation that existed during the window. The mockup is built on real data from that deployment and adds an Observations tab to a Datastream's history page, with:
- a summary of the changes;
- where they fall in measurement time;
- a before-and-after chart;
- the changes grouped by operation.

I prepared it as a seven-step walkthrough for the maintainer's review, with two backend suggestions for scale: UNION ALL in the `_traveltime` views, and an index on `datastream_id` in the history tables.

Final submission: Submitted my final work for GSoC 2026 and successfully completed the program. The work covers the As-Of, From-To and commit-author pull requests in istSOS4-gui, together with the supporting istSOS4 pull requests and issue.

Verification and testing: Customize resultQuality was exercised end to end in the browser: a rule was created from a stored value and saved, the chart, legend and reading details reflected it, and discarding unsaved rules asked for confirmation. The default rules matched the previous classifier on 590 values. The contact details were tested with one user per role and against an API without `GET /Users(id)`. The hover fix was checked with the real chart code in a headless browser, and the validity periods at several widths with 6 and 100 versions. All branches type-check with tsc --noEmit.

---
### Details can be found in:

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

Pull Request #40 (commit authors in the time-travel views): https://github.com/istSOS/istSOS4-gui/pull/40

istSOS4 Pull Request #218 (GET /Users(id)): https://github.com/istSOS/istSOS4/pull/218

istSOS4 Pull Request #220 (resultQuality in the demo data): https://github.com/istSOS/istSOS4/pull/220

istSOS4 Issue #222 (deletions invisible to time travel): https://github.com/istSOS/istSOS4/issues/222

---
### What do I plan to do next week?

GSoC 2026 is now complete. I plan to keep contributing to istSOS: following the pull requests above through review and merge, opening the fix for issue #222, and building the observation history view once the mockup has been reviewed.

---
### Am I blocked on anything?

No, I do not have any blocking issues.

I would like to thank my mentors, Massimiliano Cannata, Daniele Strigaro and Claudio Primerano, for their guidance and feedback throughout the program.

--

Regards,

Bhudev