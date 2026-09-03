
Bhudev Bhanpuriya edited this page on Jul 26

## Overview

This week focused on refining the **As-Of (Snapshot)** experience, improving the Observation Graph behavior, and validating the complete workflow against the live istSOS4 backend. The implementation was updated to react correctly to snapshot changes, provide more consistent chart behavior, and accurately determine entity existence using transaction-time commit history. After completing the backend integration, the As-Of workflow was thoroughly audited and the improvements were committed to the existing Pull Request.

## Tasks Completed

- Refined the **As-Of Observation Graph** to make it fully reactive to snapshot changes. The chart now updates correctly when navigating between snapshots using the timeline scrubber, calendar picker, or existence dialog.
- Added **debounced refetching** during timeline scrubbing to prevent unnecessary API requests while continuously changing the selected snapshot.
- Improved the Snapshot chart experience by enforcing a default **7-day observation window** for As-Of mode.
- Reset persisted chart state when switching between **live and Snapshot modes**, preventing stale chart configurations from affecting the selected mode.
- Preserved **multi-datastream comparisons** when navigating between different snapshots.
- Added informative feedback for cases where the selected Snapshot window contains **no observations**.
- Improved Observation Graph rendering by pinning the **x-axis to the queried Snapshot time window**, providing a consistent time range even for sparse or empty datasets.
- Ensured that the **Snapshot marker is rendered only once**, improving the consistency of the chart visualization.
- Identified and fixed a correctness issue in the **As-Of existence-state validation**. The implementation now uses **transaction-time (commit history)** rather than phenomenon-time to determine whether an entity existed at a selected Snapshot.
- Improved handling of entity lifecycle states by correctly distinguishing between entities that **had not yet been created** and entities that had already been **deleted**, while providing the appropriate recovery Snapshot.
- Migrated testing from the local mock adapter to the **live istSOS4 backend** and validated the complete As-Of workflow against the real API.
- Verified Snapshot behavior, observation retrieval, commit history handling, and existence-state transitions using the live backend.
- Performed a complete audit of the **As-Of functionality** after backend integration and committed all resulting improvements to the existing Pull Request.

## Pull Request

- **Pull Request:** [feat: add As-Of time-travel UI for viewing historical snapshots by bhudevbhanpuriya · Pull Request #37 · istSOS/istSOS4-gui](https://github.com/istSOS/istSOS4-gui/pull/37)

## Plan for Next Week

- Address review comments and feedback received on the **As-Of** Pull Request.
- Continue the frontend implementation of the **from_to** temporal navigation workflow.
- Integrate the **from_to** interface with the backend APIs.
- Refine the **from_to** user experience based on mentor discussions and feedback.

## Blockers

- No current blocking issues.

---

**Regards,**

**Bhudev Bhanpuriya**