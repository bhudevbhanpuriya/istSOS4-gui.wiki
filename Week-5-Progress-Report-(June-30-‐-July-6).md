## Overview

This week focused on completing the frontend implementation of the **As-Of (Snapshot)** workflow, improving temporal edge-case handling, and enabling seamless switching between mock data and backend APIs. The implementation was shared with mentors for review before moving on to the remaining Observation Graph integration.

## Tasks Completed

* Implemented an **adapter pattern** to seamlessly switch between mock data and backend APIs using a single environment flag, allowing frontend development to continue independently of backend readiness.
* Added **existence validation** for Snapshot (As-Of) mode, handling cases where the selected timestamp falls before a Thing's creation or after its deletion, along with recovery actions to navigate to the nearest valid snapshot.
* Refined and completed the remaining frontend implementation of the **As-Of** workflow.
* Shared the completed frontend implementation with mentors for review and documented questions regarding the expected behavior of the **Observation Graph** in Snapshot mode before proceeding with its implementation.

## Implementation Screenshots

* https://docs.google.com/presentation/d/1yX3SLo7uDqsQRV5jIn2wkX3pT7d0S37ETz6VW2f_oSM/edit?usp=sharing

## Plan for Next Week

* Complete the Observation Graph integration for As-Of mode based on mentor feedback.
* Prepare and submit the complete As-Of implementation as a Pull Request.
* Begin the frontend implementation of the approved **from_to** workflow.

## Blockers

* Waiting for clarification on the expected behavior of the Observation Graph in As-Of mode before completing the remaining implementation.

---

**Regards,**

**Bhudev Bhanpuriya**
