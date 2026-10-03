Project: Time-Travel Data Access and Versioning UI for istSOS Web Administration  
Organization: OSGeo / istSOS4  
Contributor: Bhudev Bhanpuriya  
Mentors: Massimiliano Cannata, Daniele Strigaro, Claudio Primerano

I performed the following tasks during this week:

How `$from_to` behaves: Before designing the interface, I read the backend implementation of `$from_to` and ran every case against a running istSOS4 instance. It returns every version of an entity whose validity overlaps the window, each with the commit that produced it. Only `$expand=Commit` is accepted alongside it. Any other expand, a reversed range, a range without an end, or combining it with `$as_of` returns a bare 500 without the error message. A datetime without a timezone is read in the server's local time. Unlike `$as_of`, which changes what the whole application shows, `$from_to` describes one entity at a time, and that decided the design.

Mockup of the From-To interface: Designed the From-To experience as a mockup on top of the existing GUI. The first version worked as a mode, like As-Of; I then moved it to a dedicated history page with its own address. That keeps the two features clearly apart and leaves room for long comparisons. The page shows:
- the chosen window and a timeline of versions;
- the list of versions with their commits;
- the related entities, each with its own version count;
- a field-by-field comparison of any two versions.

The window and the compared versions are part of the address, so a comparison can be shared as a link.

Backend behaviour found and verified: Three behaviours shaped the implementation.
- **Nested paths duplicate rows.** A child read through its parent's path returns each of its versions once per parent version: Thing 1's five Datastreams came back as ten rows, while `$count` still reported five.
- **Many-to-many paths lose the filter.** On a path such as `Things(1)/Locations`, the parent filter is dropped entirely. The response contains every Location in the system, and `$count` is wrong in the same way.
- **Deletions are invisible.** I ran the real history triggers inside a transaction that was rolled back. The version carrying the DELETE commit is stored with an empty time range, so neither `$as_of` nor `$from_to` can return it, and a deleted entity's history ends on its creation.

As a result, every entity is read through its own top-level path. A deletion is inferred from a newest version that has an end but no successor.

Shared reader for version validity: `systemTimeValidity` arrives in more than one shape. A version that was valid for zero time is sent as a bare timestamp without the "/" separator. The As-Of reader treated that as an open range, so a superseded version could be shown as the current one. The parsing now lives in one shared module that reads this shape as a closed, zero-length interval, and both As-Of and From-To use it. (Commit 2fd507e, PR #37)

History data layer: Added the server reader and the routes the history page calls, together with the logic that turns a range of versions into something displayable:
- removing duplicate rows;
- separating an entity's own fields from the API's metadata;
- computing the differences between two versions field by field (modified, added, removed), with arrays and geometries compared as whole values;
- sizing timeline bands by how long each version was valid, with a minimum width so short-lived versions stay clickable;
- validating the window before a request is sent, so a reversed window gets a readable message instead of a 500.

(Commit e16a11c, PR #39)

Entry points from the datastream table: Added a History button for the selected Thing and a history icon on each datastream row. Both open a window picker with presets and a note that the window selects on system time (when the record changed), not on phenomenonTime. During testing the picker opened behind the map's bottom panel, so the button seemed to do nothing. It now opens above the panel and uses the same date picker as the observation chart. English and Italian translations were added. (Commits acf471a and 468465e, PR #39)

Verification and testing: The new code type-checks cleanly with tsc --noEmit. I checked the history logic with 67 assertions run against a live istSOS4 API rather than fixtures, including the duplicated and cross-entity rows described above. The History button and window picker were exercised in a real browser.

Details can be found in:

Pull Request #39 (From-To entity history): https://github.com/istSOS/istSOS4-gui/pull/39

Pull Request #37 (As-Of time-travel UI): https://github.com/istSOS/istSOS4-gui/pull/37

What do I plan to do next week?

Build the history page itself: the timeline, the version list, the related-entities rail and the comparison view.

Support every versioned entity type, not only Things and Datastreams.

Am I blocked on anything?

No, currently I do not have any blocking issues. This week's findings raised two questions for the mentors. First, is the empty time range given to deleted entities intended? A non-empty final version would make deletions visible, including who deleted an entity and why. Second, would a patch that returns 400 with the existing error messages for `$from_to` misuse, instead of 500, be welcome?

--

Regards,

Bhudev Bhanpuriya (GitHub)