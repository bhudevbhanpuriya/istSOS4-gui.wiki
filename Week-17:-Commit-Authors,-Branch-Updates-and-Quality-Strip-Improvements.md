Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano
---
### Task Completed

Looking up a commit's author (backend): Commits record their author as a user URI such as /Users(1). The only way to resolve it was the administrator-only `GET /Users`, which returns the whole table. I added `GET /Users(id)`, readable by any authenticated user. Everyone gets id, username, role and uri, and administrators also get contact. The columns are listed explicitly, so nothing added to the User table later is exposed by accident. (Commit 9aac723, istSOS4 PR #218)

Clickable commit authors (GUI): Wherever a commit's author is shown, it is now a username that opens a card with the user's role and id. That covers the As-Of timeline, the From-To version list and version details, and the chart's reading details panel in live and As-Of mode. Lookups are cached per data source, user and session, so a list of commits by one author costs one request. It works on every backend setup:
- it uses `GET /Users(id)` where that exists;
- on older APIs it falls back to the administrator-only list, forwarding only public fields, because an open upstream pull request would add password hashes to that list;
- when authorization is turned off, it shows plain text.

While testing, I also found that an open tab could outlive its login token while still showing the user as signed in. The token is now refreshed before it expires. (Commits 5da8dc4 and eb5b2de, PR #40)

Branches updated with main: At the maintainer's request, merged main into the As-Of branch, and the As-Of branch into the From-To branch. The conflicts came from main's new role-based write checks meeting As-Of's read-only snapshot mode. Both are kept: write actions are disabled for users without write permission and in snapshot mode, and the tooltip says which reason applies. (Merge commits 935b163, PR #37, and 5955bf1, PR #39)

Demo data with quality flags (backend): A fresh installation stored no resultQuality, so the quality features from Week 12 could not be reviewed without seeding data by hand. The dummy-data generator now writes the istSOS quality index: 100 for passing readings, and 91, 92 or 93 inside an injected stuck-value, spike or out-of-range fault. The fault also changes the values, so each flag describes something visible in the series. (Commit 5f56f27, istSOS4 PR #220)

Choosing versions from the compare row: The history page had two controls for the same choice. The compare row now sits above the validity periods and is the only place to pick the compared versions. The validity periods only show where A and B fall, with the A/B marker inside each band so it is no longer clipped. (Commit 043a6c9, PR #39)

Quality strip improvements: Three changes, all in PR #37:
- In compare mode, each quality strip is now labelled A or B in its series' colour (commit daab2ec).
- The strip is always shown. When no reading carries a quality value, it is drawn grey and the legend says "no quality values", or "no quality values as of" the snapshot date. This makes missing quality data distinguishable from a missing feature (commit cfffb0b).
- Series B in snapshot comparison is light orange again. The dark slate from Week 15 read as a dotted blue line and lost the pairing with the As-Of colours (commit 5c76050).

One quality strip per plotted series: Fixed the maintainer's report from Week 16. In live mode, each plotted series now has its own quality strip and readings summary, lettered A and B in plotting order, and the legend names the property each letter stands for. A single series stays unlettered, as before. (Commit 798bd22, PR #37)

Pull requests organised: Retargeted PR #39 to `GSoC_2026-TimeTravel`, the project's branch. Opened PR #40 for the commit authors, stacked on PR #39 and depending on istSOS4 PR #218. All three time-travel pull requests now target `GSoC_2026-TimeTravel` and merge in order: #37, then #39, then #40. I also prepared the user-details part separately on top of `GSoC_2026-RBAC`, in case it is wanted there too.

Verification and testing: `GET /Users(id)` was tested as an administrator and as a viewer, for a missing user, and without a token. The GUI lookup was tested against the new API, against an API without the new endpoint, and with authorization turned off, for administrators, other roles, expired sessions and signed-out users. Every branch type-checks with tsc --noEmit, and ESLint reports nothing new on the changed files.

---

### Details can be found in:

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

Pull Request #40 (commit authors in the time-travel views): https://github.com/istSOS/istSOS4-gui/pull/40

istSOS4 Pull Request #218 (GET /Users(id)): https://github.com/istSOS/istSOS4/pull/218

istSOS4 Pull Request #220 (resultQuality in the demo data): https://github.com/istSOS/istSOS4/pull/220

---
### What do I plan to do next week?

Let users configure how resultQuality is read, as designed in Week 15.

Report the deletion problem upstream, with a reproduction and a proposed fix.

Continue with the maintainer's feedback.

Am I blocked on anything?

No, currently I do not have any blocking issues. PR #40 depends on istSOS4 PR #218: without it, only administrators can see who made a change.

--

Regards,

Bhudev Bhanpuriya
