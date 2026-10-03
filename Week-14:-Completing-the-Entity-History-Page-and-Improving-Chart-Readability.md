Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano

I performed the following tasks during this week:

History page: Added the page at `/history/<entity>(id)`. It reads the window from the address and validates it on the server. The header shows the entity, its type, the window and the number of versions found, with a button to copy the link. The As-Of control is hidden on this page, because `$as_of` and `$from_to` cannot be combined, and history is a page rather than a mode of the whole application. (Commits 468465e and acf471a, PR #39)

All nine versioned entity types: The page works for Things, Locations, HistoricalLocations, Datastreams, Sensors, ObservedProperties, FeaturesOfInterest, Networks and Observations. A small registry describes each type, including how to title one of its versions, since HistoricalLocations and Observations have no name. HistoricalLocations are titled by their time, and Observations by result and phenomenonTime. Types that keep no history, such as Commits, are recognised before any request is made. (Commits e16a11c and 468465e, PR #39)

Timeline, version list and related entities: The page has three parts.
- **Timeline:** one band per version, sized by how long it was valid and marked by action type, with the two compared versions labelled A and B.
- **Version list:** each version's commit, author and message.
- **Related-entities rail:** each related entity with its own version count in the window. They are read in parallel, each through its own path, so a station's Datastreams, Location and Sensor can be opened directly from its history.

(Commits e16a11c and 468465e, PR #39)

Version comparison: A compare bar selects any two versions, swaps them, filters fields by name, and shows or hides unchanged fields. Changes are grouped by top-level field, such as unitOfMeasurement or properties, with the old and new values side by side. The compared pair is kept in the address, so reloading the page or opening a shared link shows the same comparison. (Commit 468465e, PR #39)

Review fixes and better use of the API: Reviewing the page against the API found several problems, now fixed.
- The related-entities rail silently dropped HistoricalLocations and Observations, because requesting a name field on a type without one fails the whole request.
- Relations too large to list, such as a Datastream's thousands of Observations, are now summarised instead of being read one by one.
- The window picker opens fitted to the entity's own lifetime instead of a fixed 30 days, which would soon have hidden older versions in the demo data.
- Histories longer than one page now use `$count`, so the page says how many versions it shows out of the total, instead of only noting that more exist.

(Commits e16a11c and 468465e, PR #39)

Clearer entry points: The toolbar button is now labelled "Thing history", so it can be told apart from the history icon on each datastream row. That icon now has an accessible name that includes the Datastream's name. (Commit acf471a, PR #39)

Observation chart readability: In As-Of mode, a chart with a large value range, or one comparing two snapshots, left little room for the plot. Changes:
- The chart window now uses 90% of the screen height instead of 62%.
- The y-axis re-fits to the zoomed range, so a zoomed line fills the plot instead of staying flat under a distant outlier.
- The zoom tool can also select a vertical range.
- The quality strip stays aligned with the plot when zooming.

(Part of commit 0d06caa, PR #37)

Mentor meeting: Prepared a walkthrough of the As-Of, comparison, quality and From-To work, together with the backend findings, for this week's meeting with the mentors.

Verification and testing: tsc --noEmit is clean. Each part of the page was exercised in a real browser: all nine entity types, the comparison on an Observation with three versions, filtering, swapping, collapsing groups and reloading a shared link. I checked the chart changes with a headless render. Zooming into a short range re-fitted the y-axis from 0–10,000,000 to the 18–22 range of the zoomed values.

Details can be found in:

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

What do I plan to do next week?

Test the history page with much longer histories than the demo data provides.

Push the observation quality and provenance work to the As-Of pull request, and open the From-To pull request.

Am I blocked on anything?

No, currently I do not have any blocking issues. The questions on deletions and on `$from_to` error codes are still open. I would also like to confirm whether history of the observation data itself is in scope for this project.

--

Regards,
Bhudev