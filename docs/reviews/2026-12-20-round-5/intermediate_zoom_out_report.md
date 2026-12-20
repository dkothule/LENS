# LENS Detect · Final scope check

## Stage 8 · Round 5

**No Blocker.** The independent scope reviewer read the summaries first, then the README, parts, design and three reports. The review confirms 13 direct answers and two partial ones. The design gives the reader a viable operating model. The most important gaps change how readers would measure or act on the same event.

## Keep six Major findings

| ID | Heading | Reason to retain |
| --- | --- | --- |
| M1 | Part 2 · Ready to go live | Summary 2 puts “workload limits in shadow mode” beside a stage Part 2 describes as “without operator alerts”. The rehearsal can supply a timed comparison. |
| M2 | Part 3 · End-to-end performance | “The sum of the three” requires adjacent intervals. Save includes “the first clip ready” and Show starts “From the Console update”. Delivery can be missing or counted twice. |
| M3 | Part 3 · Service health and Observability | “Everything else is a ticket” omits the table’s “end-to-end p95 to playable video exceeds 10 seconds”. Include how to handle “a wrong alert reaching officers”, already classified as Sev 1. |
| M4 | Part 3 · Balancing reliability and shipping · Design · Rollout | Summary 3 says “only failures LENS causes slow down shipping”. Part 3 says “model quality gates releases” and “safety stops always win”. Limit attribution to coverage loss and identify which existing failures require a pause. |
| M5 | Part 4 · Extending the schema and Isolation | “They own no records, so they need no tenant” leaves “People belong to one tenant” unexplained. Limit or drop the exception rather than adding another access system. |
| M6 | Design · Glossary and Review and handoff | Resolve “One hazard on one camera” against “overlapping cameras merges into one alert”. The scope is a hazard per tenant with multiple possible observations. |

## Narrow the remaining recommendations

- **Minor · N1 · Operational ownership and Rollout.** Three support tiers, named leads and the handoff to operations already exist. Connect them in the existing table and identify who covers the Console. A separate approval process for each new agency would add scope.
- **Minor · N2 · Reliability, capacity and cost.** “a second active region” and “backup and restore to a second region” are different commitments. Keep the distinction clear. The recovery concern in I4 can use the existing reconciliation rule.
- **Minor · N3–N5 · CAD integration, Pausing and resuming, Review and handoff.** The wording leaves creation, manual holds and automatic authorization ambiguous. It does not prove that the running system takes unsafe actions. Clarify the existing rules.
- **Minor · N6–N9 · First read.** Keep only high-value terminology, table, navigation and scope clarifications. The README already puts the reading route ahead of the review history. Fix the count without rearranging the whole set.

The combined review records final ratings. Earlier stage ratings reflect individual reviewers’ judgments.
