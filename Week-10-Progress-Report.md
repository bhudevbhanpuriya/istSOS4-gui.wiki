
Bhudev Bhanpuriya edited this page on Aug 26

## Overview

This week focused on hardening the **As-Of (Snapshot)** workflow, resolving backend integration issues, and improving consistency across the Snapshot interface. The work addressed read-only behavior, Observation Graph window handling, server-side Snapshot resolution, historical version reconstruction, and timestamp precision boundaries. The complete implementation was validated through type checking, automated assertions, and integration testing against a running istSOS4 backend.

## Tasks Completed

- Improved the **Datastream Table** behavior in Snapshot mode by keeping edit and delete actions visible while disabling them to clearly communicate the read-only state.
- Added appropriate **read-only tooltips** for disabled actions and introduced the corresponding English and Italian translations.
- Fixed a table re-rendering issue that occurred when switching between **live and Snapshot modes**, ensuring that the available actions are updated correctly.
- Updated the **Snapshot Observation Graph window** so that the `[as_of − 7d, as_of]` range is used as a default anchor rather than a strict restriction.
- Added fallback behavior for cases where the default Snapshot window contains no observations, allowing the chart to fall back to the latest available observation.
- Extracted shared **observation-window calculations** into a reusable utility to keep the temporal chart logic consistent across the application.
- Fixed browser-side `$as_of` request failures caused by the Docker API hostname not being resolvable from the browser and the absence of required CORS headers.
- Updated Snapshot reads to go through **Next.js route handlers**, allowing API requests to be resolved server-side.
- Added endpoint validation and explicit error handling for Snapshot API requests.
- Fixed **Datastream Table refresh behavior** when entering, changing, or leaving Snapshot mode.
- Updated the **Timeline Scrubber** to reconstruct historical versions using `systemTimeValidity` instead of relying solely on the `/Commits` endpoint.
- Improved historical version traversal for cases where the backend's commit endpoint exposes only the current version.
- Fixed **Snapshot timestamp boundary issues** caused by the difference between the backend's microsecond timestamp precision and the second-level precision used by `$as_of`.
- Added safe **earliest and latest valid Snapshot boundaries** so that timeline navigation, commit markers, and recovery actions always resolve to timestamps accepted by the backend.
- Verified the implementation using **`tsc --noEmit`**, automated assertions for timestamp boundary handling, and integration tests against a running istSOS4 backend.
- Successfully tested Snapshot resolution, authentication and token forwarding, historical version traversal, and API boundary behavior.

## Pull Request

- **Pull Request:** [feat: add As-Of time-travel UI for viewing historical snapshots by bhudevbhanpuriya · Pull Request #37 · istSOS/istSOS4-gui](https://github.com/istSOS/istSOS4-gui/pull/37)

## Plan for Next Week

- Address any additional review comments and backend issues identified during testing.
- Continue the frontend implementation of the **from_to** temporal navigation workflow.
- Integrate the approved **from_to** design with the existing temporal navigation architecture.
- Begin connecting the **from_to** workflow with the relevant backend APIs.

## Blockers

- No current blocking issues.

---

**Regards,**

**Bhudev Bhanpuriya**