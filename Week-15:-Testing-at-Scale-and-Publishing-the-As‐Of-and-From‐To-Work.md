Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano

I performed the following tasks during this week:

Testing with longer histories: The demo data has at most a few versions per entity, so I created three test stations through the API: one with five varied edits, one with a location and three Datastreams, and one with 120 versions. This exposed problems the demo data could not, all now fixed:
- **Same-second edits merged.** The API reports validity to the second, so edits made within the same second looked identical, and 120 versions were merged into 3. Versions are now told apart and ordered by their commit.
- **"held 0 min".** Versions that lasted a few seconds showed this. Durations now go down to seconds.
- **Timeline overflow.** With 100 versions the timeline ran off the page. It now scrolls inside its own track.
- **False "No longer exists".** A live station with more than 100 versions was labelled as deleted, because only the oldest 100 versions are loaded. The deletion inference no longer runs on a truncated history.
- **Meaningless A/B pair.** A single-version entity wrote an A/B pair into the address. The pair is now written only when there is something to compare.

(Commits e16a11c and 468465e, PR #39)

Observation quality and provenance pushed: Pushed the work described in my Week 12 report to the As-Of pull request:
- the quality strip and legend;
- the single module that interprets resultQuality;
- the reading details rail, showing the commit behind each reading;
- the quality-aware snapshot comparison;
- `$expand=Commit` on the observation request, and resultQuality in the spreadsheet export.

The same commit carries last week's chart readability changes. It also changes series B in snapshot comparison from light orange to a dark slate, which separates more clearly from the teal series. (Commit 0d06caa, PR #37)

Validity reader and demo data pushed: Pushed the shared validity reader from Week 13. Also pushed a fix that declares the coordinate system (EPSG:2056) of the demo Locations, which carry Swiss coordinates that a GeoJSON reader could otherwise treat as degrees. PR #37 then had 16 commits across 41 files and could be merged cleanly. (Commits 2fd507e and 6ea0138, PR #37)

From-To pull request: Organised the From-To work as its own branch, stacked on the As-Of branch because it shares the validity reader. It has three commits: the data layer, the history page and the entry points. I wrote the pull request description, covering the API behaviour that shaped the implementation and the known limitations, and opened PR #39. (Commits e16a11c, 468465e and acf471a, PR #39)

Merge conflicts analysed: PR #39 reported conflicts with upstream main. Dry-run merges showed they come from the As-Of branch, not from From-To. Main added role-based write checks to the same table and map actions that As-Of makes read-only in snapshot mode. The two conditions have to be combined rather than one of them chosen. From-To adds no conflicts of its own.

Design for configurable quality rules: resultQuality has no declared scale, and the ingestion tools in this project use different ones. On the istSOS index 100 is a pass, while ftp2istsos4 sends 3 and mqtt2istsos4 sends 11 for a reading that passed, so readings from those tools are shown as failures. I planned how users could set how resultQuality is read:
- ordered rules mapped onto the existing quality classes;
- presets for each convention;
- a rollout in phases.

This was implemented in Week 18.

Deleted readings in snapshot comparison: Traced what the comparison shows when readings were deleted between two snapshots. The shaded change region is correct, but the second line bridges the gap with a straight segment, and no message says that readings were removed. I documented two follow-ups: break the line where readings are missing, and count removed readings separately from changed values.

Verification and testing: Both branches type-check cleanly and independently with tsc --noEmit, so the As-Of pull request builds without any From-To code. The seeded histories, including the 120-version station, were exercised in the browser. ESLint cannot run on the project's base branch, because of a configuration error that has been fixed on main but not on `GSoC_2026-TimeTravel`.

Details can be found in:

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

What do I plan to do next week?

Address the maintainer's feedback from testing both pull requests.

Resolve the conflicts with upstream main on the As-Of branch, where they belong.

Am I blocked on anything?

No, currently I do not have any blocking issues. The conflicts in PR #39 come from the new role-based checks on main and will be resolved on the As-Of branch.

--

Regards,

Bhudev