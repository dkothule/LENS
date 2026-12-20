# LENS Detect · Round 5

**0 Blocker · 6 Major · 9 Minor.** The first two fixes are the evidence for going live and the clock used to judge delivery. Both affect whether the same pilot would pass or fail. The technical plan is explicit. The organizational plan is present across the parts, but the reader has to connect the rollout stages to the support owners.

## Which questions get direct answers?

All 15 headings are present. **13 have direct answers and two have a material gap.** No question is wholly unanswered. The [heading-by-heading check](critic_report.md#do-the-parts-answer-their-headings) covers every clause, including the reasons for the schema and what influences extension.

| Part | Direct | What the first read establishes |
| --- | --- | --- |
| 1 · Architecture and technical strategy | 4 of 4 | The investigation has a priority order. Components, dependencies, ownership, trade-offs and the reasons to defer work are explicit. |
| 2 · Product activation | 2 of 3 | The questions have consequences and the first live shift has a clear rationale. **Ready to go live** leaves the prelaunch workload comparison implicit. |
| 3 · Reliability, performance, and operational excellence | 4 of 5 | Metrics, ranked mitigations, support tiers and release policy are present. **End-to-end performance** leaves a time boundary and delivery measurement implicit. The ownership answer names the stages but leaves the later Console owner implicit. |
| 4 · Namespace schema | 3 of 3 | The three agencies, alternatives, reasons, extension criteria and opportunities are explicit. The exception for external users conflicts with the general identity rule. |

## Major findings

**M1 · Part 2, Ready to go live.** Summary 2 says “workload limits in shadow mode”. Part 2 says “Measure live feeds without operator alerts” and requires “No net increase in handling time”. Part 3, Outcomes, counts “the time to open LENS, approve and retype details into CAD”. Silent detection cannot demonstrate those operator costs. Time matched cases in the planned rehearsal, then check comparable live shifts before expansion.

**M2 · Part 3, end-to-end performance.** Save ends at “the alert being saved and the first clip ready”. Show starts “From the Console update”. An early update can overlap clip preparation. A late update can leave transport time uncounted. Measure the total directly from verified onset to playable evidence and give each stage a shared boundary. “Approval and delivery to each channel are measured separately” also needs the events that start and stop delivery timing. In Why end to end, “every component metric would call a success” is unproven given “the 12 seconds before playback at second 18” and a 3 s Show budget. Detection alone is known to have passed.

**M3 · Part 3, Service health and Observability.** The table pages when “the end-to-end p95 to playable video exceeds 10 seconds”, but summary 3 says “Only lost coverage, stale queues and uncertain CAD writes page.” Part 3 adds “Everything else is a ticket.” Choose one rule for playback delays and workstation failures. Use it in the summary and the design’s Observability and operations section. Include how a wrong alert reaching officers is handled, since operational ownership classifies it as Sev 1.

**M4 · Part 3, balancing reliability and shipping · Design, Rollout.** Summary 3 says “only failures LENS causes slow down shipping”. Part 3 says “model quality gates releases” and “safety stops always win”. The attribution rule applies to coverage loss. It does not describe every release decision. Part 3 links to “rollout's safety stops”, but Rollout says only that either lead “can pause a faulty camera or destination”. Identify which existing failures, such as a wrong attachment or an unauthorized disclosure, override normal release decisions.

**M5 · Part 4, extending the schema and Isolation.** Partners “need no tenant”, yet “People belong to one tenant” and the example names “both tenants”. Explain which home tenant a tow operator signs in under or explicitly limit the exception. The design’s Security and compliance section also requires “one home tenant”.

**M6 · The design, Glossary and Review and handoff.** “One hazard on one camera” conflicts with “The same stop seen in consecutive frames or overlapping cameras merges into one alert.” Part 4 says “Each creates its own event” when agencies share a camera. Define one hazard episode per owning tenant, supported by one or more camera observations.

## Does each summary match its part?

| Summary | Assessment | What to retain or qualify |
| --- | --- | --- |
| 1 · Architecture | Supported | The five components, investigation priorities, week with on-call, ownership, deferred work and frameworks are present. The short version says “Kafka keeps every detection for replay”. Part 1, future expansion, limits that to calibration, tracking and dwell rules. It explicitly uses live shadow testing for new detectors. Keep that distinction. |
| 2 · Activation | One material overstatement | The agency questions, five sessions, three rehearsals, first live shift and two weeks of support all match. The timing of workload evidence does not, as M1 explains. The discovery bullets give categories but rely on the part’s “Why it matters” column for the consequences. |
| 3 · Reliability | Needs the most attention | The three stages, support tiers, budget arithmetic and reliability capacity match. M3 and M4 cover the paging and release rules. The second-region destination is explicit only in the design. The short version drops the target exceptions and lists five failures without giving an example mitigation. |
| 4 · Namespace | Supported with one simplification | The format, county example, minimum retention, grants, directory and reporting opportunities match. “mergers change aliases, not IDs” captures stable identity. Part 4, extending the schema, also says “approve transfers and new grants explicitly”. Preserve that condition. The tuple for CAD includes kind and external ID as well as tenant and instance. |

## Consistency checks that passed

- **Timing.** Detect, Save, Show use 5, 2 and 3 seconds. The design’s 5, 7 and 10 seconds are cumulative. These match the 95% target numerically. M2 concerns measurement.
- **Coverage.** 99% is the standard agency target across causes. 99.5% is the internal target for losses LENS causes. Over 28 continuous days, 0.5% of 40,320 minutes is 201.6 minutes. The summary’s approximation is sound. The Console uses a separate 99.9% of staffed hours.
- **Sizing.** 100 streams plus 40 snapshot cameras give 140. At the stated rates, 200 plus 48 gives 248 Mb/s before overhead. The 240 inference inputs/s fit four workers at 70 each. The fifth covers one worker failure. The design accepts reduced coverage during zone loss.
- **Modes and stages.** Default `review_all` and tested `selective` govern notices. Standalone, read-only and bidirectional govern CAD capability. The parts and design agree on the four activation stages. Growth tiers describe support as agency count increases.

[Detailed checks and source headings](critic_report.md#numbers-stages-and-operating-modes)

## Minor findings

**N1 · Part 3, operational ownership · Design, Rollout.** Pair the existing 1–2 and 3–10 agency stages with the support owner and the condition for handing onboarding to operations. The failure table names “Platform” for the Console. The later rotations list “ingest, detection, core, delivery”. Make that owner explicit. For one agency, the named Rust and report-assistant options in Later distract from this handoff. The managed Kafka choice already has a database fallback. Make the condition for choosing it visible before the technology list.

**N2 · Part 3, balancing reliability and shipping.** Summary 3 promises “backup and restore to a second region”. The part describes “one spare GPU worker in one region, not a second region”. The design, Reliability, capacity and cost, says “database snapshots and permitted evidence are copied to a second GovCloud region”. These can coexist as one active region plus a recovery copy. The part does not explicitly support the summary’s destination. State the distinction there and in Part 1’s last paragraph.

**N3 · Part 2, highest-risk phase, and the design, CAD integration.** The rehearsal says LENS “finds none and starts to create one” after searching for an incident. The design says it “creates a CAD alert only if the vendor prevents a second response”. Say which object LENS requests. The README, AI disclosure, says it “writes to CAD only where the installed release supports it and prevents a second response”. The design, Risks, allows “Otherwise attach to a verified match.” Apply duplicate protection to creation and distinguish evidence attachment.

**N4 · Part 3, failure modes · Part 2, Pausing and resuming.** “resume automatically at the calibrated preset” and “only after its fix passes on replay in the test queue and both leads approve” can both hold if automatic recovery applies only when there is no manual pause.

**N5 · Design, Review and handoff.** Figure 3 says “notices went out automatically”. Part 3, failure modes, says “check CAD for any write that got no reply”. Clarify whether OPEN means authorization or a completed send when destinations disagree.

**N6 · First-use terminology.** Expand computer-aided dispatch and Department of Transportation in summary 1, and criminal justice information in summary 2. Part 2, Questions by what they inform, leaves RMS unexplained. Use records management system. Replace “SRE SLOs” with service-level objectives. The dense list of technology initials can stay in the parts.

**N7 · Part 2, Ready to go live.** The Rehearse cell combines isolation, both modes and three distinct CAD tests. Put the expected result beside each test. In Part 1, future expansion, the sentence beginning “The mechanism that keeps this cheap” repeats the table. Retain the deferral rule.

**N8 · Reading path.** The expansion link in Part 2 goes to “then expansion” in Rollout. Part 3, Outcomes, supplies the actual comparison. The README, AI disclosure, says “Resolved all twelve, listed below” and lists nine rows. Label grouped examples or reconcile the count.

**N9 · Summary 3, Metrics and End to end.** “99% of scheduled camera minutes” omits “or the rural target agreed before launch”. “95% within 10 seconds” applies to “verified live-lane stops on eligible streams” in Part 3, Service health. Use that scope in the design’s Overview too. Summary 3 compares against “the first 911 call” while Outcomes includes “the first 911 call or officer report”.

## Reading time and traceability

The set contains roughly 12,800 words after excluding diagram code and link destinations. In 30 minutes, use the summaries first, scan the four opening answers, then read the launch table, timing table, access example and the design’s Key decisions and Rollout. Keep the README review history optional.

| Final rating and ID | [Architecture](zoom_out_report.md) | [Comprehension](comprehension_report.md) | [Critics](critic_report.md) |
| --- | --- | --- | --- |
| Major M1 | — | C3 | Ready to go live |
| Major M2 | I1 | C1 | D2, H1, W2, L1 |
| Major M3 | Z2, I2 | C2 | D1, H3, W1 |
| Major M4 | — | C6 | Balancing reliability and shipping |
| Major M5 | Z3 | C4 | D3, H4 |
| Major M6 | Z4, I3 | C5 | D4, H5, W4 |
| Minor N1 | Z1 | — | D5, H2 |
| Minor N2 | I4 | — | D6, W3 |
| Minor N3–N5 | — | — | L2, L3, L4 |
| Minor N6 | — | C7 | W5 |
| Minor N7 | — | — | W6 |
| Minor N8 | — | — | H6, H7, W7 |
| Minor N9 | — | — | Numbers, stages and operating modes |

The [final scope check](intermediate_zoom_out_report.md) explains the severity changes. Seven independent reviewers completed stages 5–8. This review covers the current README, the design, four parts and their summaries against the supplied questions. It evaluates reasoning and internal consistency. It does not verify external references or deployed behavior. No detailed implementation plan was in scope.
