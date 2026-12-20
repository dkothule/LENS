# LENS Detect · Architecture and operating model

## Stage 5 · Round 5

The parts explain the technology and who takes calls as the service grows. A reader still has to infer who decides the next agency can be supported, and on what evidence. Both reviewers read the four summaries first, the README, Parts 1–4 and the design. Neither found a Blocker. Repeated IDs below reflect independent observations and count once in the [combined review](consolidated_review_report.md).

## Architecture and scope

**Z1 · Major · Part 1, future expansion · Part 3, operational ownership · Design, Rollout.** The exit test “Operations onboards cameras without an ML engineer” gives a concrete handoff. The move from “One 24/7 rotation” to “Tiered support” lacks a comparable decision. Use the existing capacity, page volume and coverage evidence to explain when the current team can take another agency and who owns onboarding after the handoff. The “Later” row on Rust and reporting could yield space for that decision.

**Z2 · Major · Part 3, Service health and Observability.** The table pages when “the end-to-end p95 to playable video exceeds 10 seconds”. The operations section says “Lost coverage, stale queues and uncertain CAD writes page. Everything else is a ticket.” The same delay can produce different responses. Choose one policy.

**Z3 · Major · Part 4, extending the schema and Isolation.** “They own no records, so they need no tenant” conflicts with “People belong to one tenant” and “only through that agency's grant to their tenant”. Explain the home of an external user or remove the exception. An organization owning no records and a person lacking a home tenant are separate cases.

**Z4 · Major · Design, Glossary and Review and handoff.** “One hazard on one camera” conflicts with “overlapping cameras merges into one alert”. This changes the unit being counted and dismissed. See I3.

## Operational trade-offs

**I1 · Major · Part 3, Why end to end and end-to-end performance.** The phrase “every component metric” is too broad. The text claims “every component metric would call a success” yet gives Show “3 s” and describes “the 12 seconds before playback at second 18”. Either a stage missed its budget or a delay fell outside the clocks. “The sum of the three” requires adjacent boundaries. Record the save, clip-ready and Console-update times so an early or late update cannot distort the total.

**I2 · Major · Part 3 summary, Observability and ownership · Part 3, Service health.** “Only lost coverage, stale queues and uncertain CAD writes page” omits “exceeds 5 seconds” for Detect in the table, as well as workstation failures. Use one source for the thresholds. Paging on individual workstation failures may increase the load on the first rotation.

**I3 · Major · Design, Review and handoff and Glossary · Part 4, extending the schema.** “The same stop seen in consecutive frames or overlapping cameras merges into one alert” conflicts with “One hazard on one camera”. Part 4 adds “Each creates its own event” for different agencies. Keep one alert per tenant and hazard, with each contributing source subject to its own permissions.

**I4 · Major · Design, Reliability, capacity and cost · Part 2, Pausing and resuming.** “database snapshots” can predate a completed CAD write. The design names “Detections in flight” as lost. Part 2 “checks CAD for any write whose result is unknown before retrying it”. Explain how the same check applies across the restore window when a write or review is missing from the snapshot. This is a recovery gap, not evidence that duplicates have occurred. Holding uncertain deliveries can delay notices.
