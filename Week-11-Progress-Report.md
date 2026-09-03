
Bhudev Bhanpuriya edited this page on Sep 3

## Overview

This week focused on extending the **As-Of (Snapshot)** workflow with snapshot comparison capabilities and improving how the frontend reads and reconstructs complete version history. The Observation Graph was enhanced to compare the same datastream across two historical snapshots or between a snapshot and the current live state. At the same time, version-history retrieval was optimized to obtain all versions in a single request, improving performance and removing previous limitations in timeline reconstruction and deletion detection.

## Tasks Completed

- Extended the Observation Graph to support **snapshot-to-snapshot comparison** for a single datastream.
- Repurposed the chart's comparison slots so that both comparison states represent **different snapshots** of the same datastream.
- Added support for selecting a second Snapshot date and displaying the datastream as it existed at each selected instant.
- Changed the property selection to **single-select mode** when comparing snapshots to keep the comparison focused on the same datastream.
- Updated chart series keys to include both the **datastream and `$as_of` timestamp**, preventing the two historical series from colliding and causing one series to be silently dropped.
- Kept both snapshot series on a **single y-axis**, since they represent the same observed property and therefore do not require separate scales.
- Added visual shading for periods where the two Snapshot series **differ**.
- Added a **no-change verdict** when both compared snapshots contain the same observations over the relevant time range.
- Fixed the Snapshot comparison date picker so that selecting a date from the calendar correctly commits the comparison value.
- Added a **"Compare with Live"** option, allowing users to compare a selected historical Snapshot directly with the current live state without manually entering the current date and time.
- Updated the comparison controls by moving them into a dedicated control strip, preventing the additional Snapshot comparison control from narrowing the other temporal navigation controls.
- Fixed the comparison date picker's **upper time bound** so that it is evaluated dynamically rather than being fixed when the component is mounted.
- Added the corresponding **English and Italian translations** for the new comparison controls.
- Reworked version-history retrieval to use a single **`$from_to` request** against the version-history view instead of walking through individual versions using repeated commit requests.
- Enabled retrieval of the **complete version history in one request**, removing the previous 25-version limitation and significantly reducing the number of backend requests required for Things with multiple revisions.
- Used **`$expand=Commit`** to attach the commit associated with each version, allowing timeline ticks to display their actual commit messages instead of a generic `"Changed"` label.
- Fixed **deletion detection** by using version-history data rather than querying the current table, which could not provide the commit information for records that had already been deleted.
- Updated the existence range used by the **"did not exist yet"** dialog to derive from version validity and transaction time, matching the temporal semantics used by `$as_of`, rather than relying on `phenomenonTime`.
- Retained the previous per-version commit traversal as a **fallback mechanism** for backends that do not support `$from_to` version-history reads.
- Verified the complete implementation using **`tsc --noEmit`** and integration tests against a running istSOS4 backend.
- Tested Snapshot-to-Snapshot comparison, Snapshot-to-Live comparison, series keying, complete version traversal, commit message retrieval, deletion detection, and existence-range behavior.
- Investigated backend `$expand` behavior and confirmed that the version-history request accepts the singular **`Commit`** expansion, while the plural form and other unsupported expand values result in server errors. The frontend implementation accounts for this limitation.


## Pull Request

- **Pull Request:** [feat: add As-Of time-travel UI for viewing historical snapshots by bhudevbhanpuriya · Pull Request #37 · istSOS/istSOS4-gui](https://github.com/istSOS/istSOS4-gui/pull/37)

## Plan for Next Week

- Continue the **observation quality and provenance** work in the Observation Graph.
- Show the **commit associated with a selected observation** to provide clearer provenance information.
- Improve the comparison verdict to distinguish between **quality-flag revisions** and actual observation value changes.
- Address any further review comments received on the **As-Of Pull Request**.

## Blockers

- No current blocking issues.
- The backend's handling of `$expand` on version-history requests has been documented and handled through the frontend fallback and request logic.

---

**Regards,**

**Bhudev Bhanpuriya**