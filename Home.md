<div align="center">

# Time-Travel Data Access and Versioning UI for istSOS

### Google Summer of Code 2026 · OSGeo · istSOS4

[![Google Summer of Code 2026](https://img.shields.io/badge/Google%20Summer%20of%20Code-2026-fbbc04?style=for-the-badge&logo=google&logoColor=white)](https://summerofcode.withgoogle.com/)
[![OSGeo istSOS4](https://img.shields.io/badge/OSGeo-istSOS4-5cae58?style=for-the-badge)](https://istsos.org/)
![GSoC completed](https://img.shields.io/badge/GSoC-completed-2ea44f?style=for-the-badge)
![Medium project, 175 hours](https://img.shields.io/badge/size-medium%20%C2%B7%20175%20h-0a7ea4?style=for-the-badge)
![18 weeks](https://img.shields.io/badge/duration-18%20weeks-6f42c1?style=for-the-badge)

**See any SensorThings entity as it was at a past instant, trace how it changed between two dates, and find out who changed it and why, straight from the istSOS web administration, without writing a single API query.**

[Weekly reports](#weekly-progress-reports) · [What was built](#what-was-built) · [Proposal and outcome](#proposal-deliverables-and-outcome) · [Pull requests](#pull-requests-and-issues) · [Try it locally](#try-it-locally)

</div>

---

## Project at a glance

| | |
|---|---|
| **Project** | Time-Travel Data Access and Versioning UI for istSOS Web Administration |
| **Organization** | [OSGeo](https://www.osgeo.org/) · [istSOS](https://istsos.org/) |
| **Contributor** | Bhudev Bhanpuriya · [@bhudevbhanpuriya](https://github.com/bhudevbhanpuriya) · IIIT Gwalior, India |
| **Mentors** | [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata) · [Daniele Strigaro](https://wiki.osgeo.org/wiki/Daniele_Strigaro) · [Claudio Primerano](https://www.supsi.ch/claudio-primerano) |
| **Size** | Medium, 175 hours |
| **Duration** | May / June(Coding Period) to October 2026, 18 weekly reports (extended timeline) |
| **Repositories** | [istSOS/istSOS4-gui](https://github.com/istSOS/istSOS4-gui) (web administration) · [istSOS/istSOS4](https://github.com/istSOS/istSOS4) (SensorThings API) |
| **Project branch** | [`GSoC_2026-TimeTravel`](https://github.com/istSOS/istSOS4-gui/tree/GSoC_2026-TimeTravel) |
| **Outcome** | Completed. The work is in 3 GUI pull requests and 2 backend pull requests, plus 1 backend issue. See [Pull requests and issues](#pull-requests-and-issues). |

<div align="center">

| 5 | 37 | 84 | 9 | 2 | 18 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| pull requests<br><sub>3 GUI · 2 backend</sub> | commits<br><sub>in the GUI pull requests</sub> | files changed<br><sub>+17.8k / −1.5k lines</sub> | versioned entity types<br><sub>with a history page</sub> | languages<br><sub>English · Italian</sub> | weekly reports<br><sub>linked below</sub> |

</div>

---

## Overview

The istSOS4 API already keeps a full version history of every SensorThings entity. With versioning enabled, an edit does not overwrite a record: the old version is kept together with the time range in which it was valid and the commit that produced it (author, message and action). The API exposes this history through two query parameters: `$as_of` for a single instant and `$from_to` for a time range. Before this project none of it was visible in the web administration, so looking at the past meant writing API requests by hand.

This project adds that missing layer to the GUI. A user can now:

- **Go back in time:** switch the whole interface to a past instant and see the map, tables and charts exactly as the database held them.
- **Compare:** overlay a datastream at two instants, or a past instant against today, and see which values and which quality flags changed.
- **Trace an entity's history:** open a dedicated page for any versioned entity between two dates, with every version, its commit and a field-by-field diff.
- **See who changed what:** every commit shows its author, and clicking the name opens that user's details.
- **Read data quality:** a quality strip under each chart series, interpreted by rules that each user can configure.

---

## Weekly progress reports

| Week | Phase | Focus and highlights |
|:-:|---|---|
| [**Week 1**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-1-Progess-Report) | Design | **Scope and first mockups.** Agreed the scope of `as_of` and `from_to` with the mentors, researched how other tools present point-in-time and historical data, and drew the first mockups. |
| [**Week 2**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-2-Progress-Report) | Design | **As-Of design finalised.** Iterated the As-Of mockup to its final form, and changed From-To from an overview of changes to a dedicated history page for one resource. |
| [**Week 3**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-3-Progress-Report) | As-Of | **First As-Of interface.** Set up istSOS4 and the GUI on Linux and built the first As-Of component. |
| [**Week 4**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-4-Progress-Report) | As-Of | **As-Of frontend complete.** Finished the As-Of interface and explored three design directions for From-To. |
| [**Week 5**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-5-Progress-Report) | As-Of | **Mock/live switch and existence checks.** An adapter switches between mock data and the real API, and snapshot mode handles instants before a Thing was created or after it was deleted. |
| [**Week 6**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-6-Progress-Report) | As-Of | **Pull request opened.** Made snapshot mode consistently read-only, moved the work onto `GSoC_2026-TimeTravel` and opened [#37](https://github.com/istSOS/istSOS4-gui/pull/37). |
| [**Week 7**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-7-Progress-Report) | As-Of hardening | **Validated on a live backend.** The chart follows the snapshot with debounced scrubbing, and existence is decided from transaction time (commit history) instead of phenomenonTime. |
| [**Week 8**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-8-Progress-Report) | As-Of hardening | **Clean-up and localisation.** Cleaned the branch and moved the As-Of interface to react-i18next, in English and Italian. |
| [**Week 9**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-9-Progress-Report) | As-Of hardening | **Translations verified, From-To branch created.** Verified the type checks and the translation keys, and started the From-To branch. |
| [**Week 10**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-10-Progress-Report) | As-Of hardening | **Snapshots resolved on the server.** Fixed failing `$as_of` reads (Docker host name, missing CORS headers), rebuilt the timeline from version validity, and added safe timestamp boundaries. |
| [**Week 11**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-11-Progress-Report) | As-Of hardening | **Comparing snapshots.** One datastream at two instants or against live, and a Thing's whole version history in a single `$from_to` request. |
| [**Week 12**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-12-Progress-Report) | As-Of hardening | **Quality and provenance.** Quality strip and legend, a single module that interprets resultQuality, the commit behind each reading, and quality-aware comparison. |
| [**Week 13**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-13:-Designing-From%E2%80%90To-History-and-Building-Its-Foundations) | From-To | **Design and foundations.** Studied `$from_to` against a live API, verified three backend behaviours, and built the history data layer and its entry points. |
| [**Week 14**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-14:-Completing-the-Entity-History-Page-and-Improving-Chart-Readability) | From-To | **History page complete.** Timeline, version list, related entities and a linkable diff for all nine versioned entity types, plus a more readable chart. |
| [**Week 15**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-15:-Testing-at-Scale-and-Publishing-the-As%E2%80%90Of-and-From%E2%80%90To-Work) | From-To | **Scale tests and publishing.** Fixed bugs found with 120-version histories, pushed the quality work to [#37](https://github.com/istSOS/istSOS4-gui/pull/37) and opened [#39](https://github.com/istSOS/istSOS4-gui/pull/39). |
| [**Week 16**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-16:-Addressing-the-Maintainer's-Testing-Feedback) | Feedback and completion | **Maintainer feedback.** Map positions as of a date, a full-width history page, and change counts for a Datastream's Observations. |
| [**Week 17**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-17:-Commit-Authors,-Branch-Updates-and-Quality-Strip-Improvements) | Feedback and completion | **Commit authors and backend pull requests.** `GET /Users(id)` ([istSOS4 #218](https://github.com/istSOS/istSOS4/pull/218)), clickable authors ([#40](https://github.com/istSOS/istSOS4-gui/pull/40)), demo quality data ([istSOS4 #220](https://github.com/istSOS/istSOS4/pull/220)) and quality-strip fixes. |
| [**Week 18**](https://github.com/bhudevbhanpuriya/istSOS4-gui/wiki/Week-18:-Configurable-Quality-Rules,-Final-Fixes-and-Completing-GSoC) | Feedback and completion | **Quality rules and completion.** Configurable resultQuality rules, the deletion issue ([istSOS4 #222](https://github.com/istSOS/istSOS4/issues/222)), fixes for large deployments, contact details for administrators, and the design for observation-data history. GSoC completed. |

---

## What was built

### As-Of: the whole interface at a past instant

- A snapshot control in the navbar, with a date picker and quick presets. A banner always shows the snapshot date, and turns red if the snapshot could not be read and live data is shown instead.
- A timeline scrubber with a tick for every change to the selected Thing, including relocations and Location edits. Each tick carries its commit message and author, and clicking it moves the snapshot there.
- The map, the datastream table, the side panel and the charts are all read at the chosen instant. Markers are placed from the location history in force at that instant; Things created later disappear, and Things deleted since come back.
- Snapshot mode is read-only: edit and delete actions are disabled with a tooltip that says why, combined with the role-based write permissions from `main`.
- When the instant falls before a Thing existed or after it was deleted, a dialog says so and offers the nearest valid instant.
- Comparison of one datastream at two instants, or at an instant against live. Changed spans are shaded, the quality strips are labelled A and B, and the verdict counts value changes and quality-flag changes separately.

### From-To: the history of an entity between two dates

- A "Thing history" button and a history icon on each datastream row open a window picker with presets. The picker explains that the window selects on system time (when the record changed), not on measurement time.
- A dedicated, shareable page, for example `/history/Things(1)?from=…&to=…`, for all nine versioned entity types: Things, Locations, HistoricalLocations, Datastreams, Sensors, ObservedProperties, FeaturesOfInterest, Networks and Observations.
- A timeline of versions sized by how long each one was valid, a version list with author, action and commit message, and a rail of related entities with their own version counts.
- A field-by-field diff between any two versions, grouped and filterable, with the compared pair kept in the address so that a comparison can be shared as a link.
- For large relations, such as a Datastream's Observations, the rail shows how many times they changed inside the window, computed from two count requests instead of listing every row.

### Observation quality and provenance

- A quality strip under each plotted series, with runs collapsed so large windows stay fast, a legend and a pass rate. A grey strip states it plainly when no reading carries a quality value.
- A reading-details panel showing the value, its quality and the commit behind it: author, action, message, and the measured and committed times. Hovering a strip snaps to readings, and clicking opens the panel.
- **Customize resultQuality:** ordered rules with presets for the istSOS index, ftp2istsos4 and mqtt2istsos4, a live "Now / New" preview, and warnings for rules that can never be reached. Rules are personal and stored in the browser; the data itself is never changed.
- The spreadsheet export keeps resultQuality exactly as stored, and adds a verdict column when custom rules are active.

### Who changed what

- Commit authors are clickable in the timeline scrubber, on the history page and in the reading-details panel. The card shows username, role and id, and contact details for administrators.
- It works on any backend: it uses `GET /Users(id)` where available, falls back to the administrator-only user list on older APIs, and shows plain text when authorization is turned off.
- Login tokens are now refreshed before they expire, so an open tab no longer outlives its session.

### Backend contributions to istSOS4

- [#218](https://github.com/istSOS/istSOS4/pull/218) `GET /Users(id)`, readable by any authenticated user, so that commit authors can be resolved by every role.
- [#220](https://github.com/istSOS/istSOS4/pull/220) Demo observations seeded with resultQuality (100 for a pass; 91, 92 and 93 with matching injected faults), so the quality features are visible on a fresh install.
- [#222](https://github.com/istSOS/istSOS4/issues/222) Deletions are invisible to time travel: the root cause, a reproduction and a proposed fix.

All new interface text is available in **English and Italian**.

---

## Proposal deliverables and outcome

| | Deliverable in the proposal | What was delivered | Status |
|:-:|---|---|:-:|
| **D1** | Time-selection UI components | As-Of snapshot picker with presets, a banner and a timeline scrubber in the navbar; From-To window picker from the datastream table; plain-language labels throughout. | ✅ |
| **D2** | Time-travel query mapping layer | Adapters and Next.js server routes for `$as_of` and `$from_to`; validation of every input (reversed windows, future instants, second-precision boundaries); paging past the API's 100-row pages. | ✅ |
| **D3** | Historical entity viewer | Map, table, side panel and charts at a snapshot; a history page for all nine versioned entity types; snapshot and version comparison; clear live-versus-history indicators; totals and summaries for large histories. | ✅ |
| **D4** | Commit history and data lineage viewer | Commit ticks on the timeline that jump to their snapshot; version list with author, action and message; the commit behind each reading; clickable authors. | ✅ |
| **D5** | Backend support completion | `GET /Users(id)` ([#218](https://github.com/istSOS/istSOS4/pull/218)), demo quality data ([#220](https://github.com/istSOS/istSOS4/pull/220)), the deletion bug reported with a proposed fix ([#222](https://github.com/istSOS/istSOS4/issues/222)), and the other API behaviours documented below. | ✅ <sub>in review</sub> |
| **D6** | Tests, documentation and examples | Type checks, assertion suites against a live API and end-to-end browser checks throughout development; detailed pull request descriptions, commit messages and weekly reports. The GUI repository has no test runner yet, so the suites were not committed. | 🟡 <sub>partial</sub> |

**Beyond the proposal:** snapshot comparison against another snapshot or against live; observation quality strips with configurable rules; change counts for large relations; Thing positions on the map at a past instant; author details with role-aware contact information; and a design, built on real data from the maintainer's deployment, for showing which observations changed between two dates.

---

## Pull requests and issues

| Repository | Pull request or issue | Branch → base | Status |
|---|---|---|:-:|
| istSOS4-gui | [#37 As-Of time-travel UI for viewing historical snapshots](https://github.com/istSOS/istSOS4-gui/pull/37) | `feature/as-of-ui` → `GSoC_2026-TimeTravel` | ![#37](https://img.shields.io/github/pulls/detail/state/istSOS/istSOS4-gui/37) |
| istSOS4-gui | [#39 From-To entity history](https://github.com/istSOS/istSOS4-gui/pull/39) | `feature/from-to-ui` → `GSoC_2026-TimeTravel` | ![#39](https://img.shields.io/github/pulls/detail/state/istSOS/istSOS4-gui/39) |
| istSOS4-gui | [#40 Show who made each change, with clickable user details](https://github.com/istSOS/istSOS4-gui/pull/40) | `feat/time-travel-commit-authors` → `GSoC_2026-TimeTravel` | ![#40](https://img.shields.io/github/pulls/detail/state/istSOS/istSOS4-gui/40) |
| istSOS4 | [#218 Add `GET /Users(id)` readable by any authenticated user](https://github.com/istSOS/istSOS4/pull/218) | `feat/users-read-by-id` → `main` | ![#218](https://img.shields.io/github/pulls/detail/state/istSOS/istSOS4/218) |
| istSOS4 | [#220 Seed resultQuality and matching faults in dummy observations](https://github.com/istSOS/istSOS4/pull/220) | `feat/demo-quality-flags` → `main` | ![#220](https://img.shields.io/github/pulls/detail/state/istSOS/istSOS4/220) |
| istSOS4 | [#222 Deletions are invisible to `$as_of` and `$from_to`](https://github.com/istSOS/istSOS4/issues/222) | issue | ![#222](https://img.shields.io/github/issues/detail/state/istSOS/istSOS4/222) |

The GUI pull requests are stacked and merge in order: #37, then #39, then #40. Until #37 is merged, #39 also shows #37's commits, and #40 shows both. #40 relies on istSOS4 #218 for non-administrators to see author names.

```mermaid
flowchart LR
    TT["GSoC_2026-TimeTravel"] --> A["PR 37 · As-Of"] --> F["PR 39 · From-To"] --> C["PR 40 · Commit authors"]
    M["istSOS4 main"] --> U["PR 218 · GET /Users(id)"]
    M --> Q["PR 220 · Demo quality data"]
    C -. needs .-> U
```

---

## Architecture

```mermaid
flowchart LR
    subgraph GUI["istSOS4 web administration (Next.js)"]
        UI["As-Of controls · history page<br/>charts · map"]
        R["Server routes<br/>/api/as-of · /api/from-to · /api/users"]
    end
    UI --> R
    R -- "$as_of · $from_to · $expand=Commit" --> API["istSOS4 SensorThings API<br/>(FastAPI)"]
    API --> DB[("PostgreSQL<br/>current tables + version history")]
```

Every time-travel read goes through the GUI's own server routes. The browser cannot resolve the API's Docker host name and the API sends no CORS headers, so direct requests failed and silently fell back to live data. The routes also check the requested endpoint against the configured data sources, forward the user's token, and return errors the interface can explain.

Snapshot reads use top-level collections, because `$as_of` does not filter nested expands. History reads address every entity by its own path, follow the API's pages, and use `$count` to report totals.

### What the API taught us

| Behaviour of the istSOS4 API | How the GUI handles it |
|---|---|
| `$as_of` and `$from_to` select on system time (when a row changed), not on phenomenonTime (when it was measured). | Snapshot charts fall back to the latest data that existed at the snapshot, and the pickers explain the difference. |
| Version times are stored to the microsecond but read and printed to the second. | Safe first and last valid instants; versions written in the same second are told apart by their commit. |
| Collections are returned in pages of 100 rows. | Version histories are read page by page, and truncated histories say "Showing 100 of N". |
| Under `$from_to`, a child read through its parent repeats once per parent version, and many-to-many paths lose the parent filter. | Every entity is read through its own top-level path. |
| `$from_to` accepts only `$expand=Commit`, and any misuse returns a bare 500. | Related entities are separate reads, and inputs are validated before a request is sent. |
| `$as_of` does not filter nested expands, and the Thing–Location link is not versioned. | Positions come from HistoricalLocations and Locations read at the instant. |
| A deleted entity's last history row gets an empty time range ([#222](https://github.com/istSOS/istSOS4/issues/222)). | Deletion is inferred from a newest version with an end and no successor; a fix is proposed upstream. |
| resultQuality is untyped `jsonb` with no declared scale. | One module interprets it, with rules that users can configure. |

---

## Try it locally

1. **Backend ([istSOS/istSOS4](https://github.com/istSOS/istSOS4)).** Set `VERSIONING=1` and `DUMMY_DATA=1` in `.env`, and `AUTHORIZATION=1` to see commit authors. Branch `feat/demo-quality-flags` ([#220](https://github.com/istSOS/istSOS4/pull/220)) adds quality data to the demo observations, and `feat/users-read-by-id` ([#218](https://github.com/istSOS/istSOS4/pull/218)) lets every signed-in user see author names.
2. **GUI ([istSOS/istSOS4-gui](https://github.com/istSOS/istSOS4-gui)).** Check out `feat/time-travel-commit-authors`, which contains #37, #39 and #40, set `NEXT_PUBLIC_VERSIONING_ENABLED=true` in `.env`, and start it with Docker Compose. It is served on port 2000.
3. **Explore.** Sign in and select a Thing on the map. The seeded demo Things are spread around the globe, so zoom out to find them. Then:
   - pick a past date in the navbar's snapshot control, or drag the timeline scrubber;
   - open a datastream's chart to see the quality strips, click a reading, or press **Customize resultQuality**;
   - use **Thing history**, or the clock icon on a datastream row, to open the history page.

---

| Phase | Duration | Key activities | Hours |
|---|---|---|---|
| Community bonding | May 1 – May 24 | Study the traveltime models, the versioning schema and the tutorials; identify the `as_of` and `from_to` endpoints; audit backend support per entity; set up the environment; agree on mockups with the mentors. | — |
| Coding phase 1 (weeks 1–4) | May 25 – June 21 | Time-selection components, the query mapping service, and the first historical views for Things and Sensors. | ~55 |
| Coding phase 1 (weeks 5–6) | June 22 – July 6 | Historical views for the remaining entities, real API calls, edge cases and pagination; midterm demo. | ~30 |
| Midterm evaluation | — | Working prototype: time selection, historical views and query mapping. | — |
| Coding phase 2 (weeks 7–9) | July 7 – July 26 | Commit history viewer, commit-to-snapshot navigation, current-versus-historical comparison. | ~55 |
| Coding phase 2 (weeks 10–11) | July 27 – August 15 | Backend gap closure, tests, bug fixes and performance for large histories. | ~25 |
| Final phase (week 12) | August 17 – August 24 | Documentation, clean-up, review with the mentors and the final demo. | ~10 |

**How it went:** design and mockups took the first two weeks, As-Of was built and hardened from week 3 to week 12, From-To was built in weeks 13 to 15, and weeks 16 to 18 went to the maintainer's testing feedback, commit authors, configurable quality rules and the backend pull requests. The timeline was extended to 18 weeks to finish this work.

</details>

---

## Next steps

- Review and merge of the stacked pull requests (#37, #39, #40) and the backend pull requests (#218, #220).
- A fix for [#222](https://github.com/istSOS/istSOS4/issues/222), after which deletions can be shown as real events: who deleted an entity, and why.
- The observation-data history view: which measurements changed between two dates, from what to what, and through which operation. The design is ready, and the API already supports the queries it needs.
- A test runner for the GUI repository, so that the verification suites can live next to the code.

---

## About the contributor

I am Bhudev Bhanpuriya, a B.Tech student at IIIT Gwalior, India, working across frontend engineering, REST APIs and database-backed applications. Before GSoC I contributed security and access-control fixes to the istSOS4 API.

[GitHub](https://github.com/bhudevbhanpuriya) · [LinkedIn](https://www.linkedin.com/in/bhudev-bhanpuriya-805546212)

<details>
<summary><b>Contributions to istSOS4 before GSoC</b></summary>

| Topic | Issue | Pull request |
|---|:-:|:-:|
| Refresh token generation used the access token's logic and expiration | [#59](https://github.com/istSOS/istSOS4/issues/59) | [#60](https://github.com/istSOS/istSOS4/pull/60) |
| Login rate limiting and audit logging | [#73](https://github.com/istSOS/istSOS4/issues/73) | [#74](https://github.com/istSOS/istSOS4/pull/74) |
| Role updates in `PATCH /Users` with strict role validation | [#77](https://github.com/istSOS/istSOS4/issues/77) | [#78](https://github.com/istSOS/istSOS4/pull/78) |
| `PATCH /Users` returned "Policy not found" instead of "User not found" | [#85](https://github.com/istSOS/istSOS4/issues/85) | [#86](https://github.com/istSOS/istSOS4/pull/86) |
| Safely quoting the username identifier in the `SET ROLE` helper | [#96](https://github.com/istSOS/istSOS4/issues/96) | [#98](https://github.com/istSOS/istSOS4/pull/98) |
| Custom policy creation for multiple users | [#103](https://github.com/istSOS/istSOS4/issues/103) | [#104](https://github.com/istSOS/istSOS4/pull/104) |
| Database role context in the policy create and update endpoints | [#113](https://github.com/istSOS/istSOS4/issues/113) | [#114](https://github.com/istSOS/istSOS4/pull/114) |
| Unauthorized access to Users and Policies in anonymous viewer mode | [#115](https://github.com/istSOS/istSOS4/issues/115) | [#117](https://github.com/istSOS/istSOS4/pull/117) |
| A viewer could create a Sensor through `POST /Sensors` | [#119](https://github.com/istSOS/istSOS4/issues/119) | [#120](https://github.com/istSOS/istSOS4/pull/120), [#121](https://github.com/istSOS/istSOS4/pull/121) |
| Authorization failures returned 401 instead of 403 | [#122](https://github.com/istSOS/istSOS4/issues/122) | [#123](https://github.com/istSOS/istSOS4/pull/123) |
| Unsafe inline `SET ROLE` in CreateObservations | [#128](https://github.com/istSOS/istSOS4/issues/128) | [#129](https://github.com/istSOS/istSOS4/pull/129) |
| Create endpoints rejected JSON with a charset in Content-Type | [#132](https://github.com/istSOS/istSOS4/issues/132) | [#133](https://github.com/istSOS/istSOS4/pull/133) |
| Multi-user custom policy creation and identifier handling | [#135](https://github.com/istSOS/istSOS4/issues/135) | [#136](https://github.com/istSOS/istSOS4/pull/136) |

</details>

### Technology

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![HeroUI](https://img.shields.io/badge/HeroUI-111111?style=for-the-badge)
![Apache ECharts](https://img.shields.io/badge/Apache%20ECharts-AA344D?style=for-the-badge&logo=apacheecharts&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![i18next](https://img.shields.io/badge/i18next-26A69A?style=for-the-badge&logo=i18next&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OGC SensorThings API](https://img.shields.io/badge/OGC%20SensorThings%20API-1F6FEB?style=for-the-badge)

---

## Acknowledgements

Thanks to my mentors, **Massimiliano Cannata**, **Daniele Strigaro** and **Claudio Primerano**, for their guidance, their reviews and the careful testing that shaped much of this work; to OSGeo and the istSOS community; and to Google Summer of Code for making the project possible.

<div align="center"><sub>Last updated: October 2026</sub></div>
