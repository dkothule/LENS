# LENS Detect · Question coverage and consistency

Stage 7 · Round 5. Three reviewers read the summaries, README, parts and design. The design and structure reviewers applied the feature specification standard. The style reviewer checked claim precision and reading order.

## Do the parts answer their headings?

Each row follows a heading in reading order. **Direct** means the reader can find an explicit answer. A direct answer can still contain conflicting details. **Partial** means at least one requested decision or measurement still has to be inferred. The extra prompts on reasoning, extension criteria and engineering practices are included.

| Part and heading | Coverage | Evidence and any missing answer |
| --- | --- | --- |
| 1 · Components, dependencies and system boundaries | Direct | Five components explain who does what. System boundaries names owners, data crossing each boundary and checks. Frameworks and standards ties each practice to a decision. |
| 1 · Initial investigation and assumptions | Direct | The first three tests prioritize silent misses, time saved and shift handoff. The author will trace real cases with dispatchers and spend a week with on-call. |
| 1 · Preserve, change or simplify | Direct | Retains working connectors and agency control, moves alert truth into the core, separates feed health and makes recovery a camera-level switch. |
| 1 · Expansion without overengineering | Direct | The table distinguishes agencies, sensors and safety use cases. Registry data, adapters, policy and a trigger for later abstraction answer the restraint question. The pilot default remains less clear than the alternatives. |
| 2 · Client questions and why | Direct | Each stakeholder row supplies a question, classification and consequence. Priorities, shared CAD, rights, rural links, minimal IT, union concerns and ownership all affect decisions. |
| 2 · Highest risk and direct customer involvement | Direct | Chooses the first live shift, distinguishes delay from impact and gives participants and outcomes for five sessions and three rehearsals. |
| 2 · Ready to go live | Partial | Criteria, approvers, support and rollback authority are explicit. The procedure for proving unchanged operator workload before exposure is implicit. |
| 3 · Reliability and performance metrics | Direct | Service, model and outcome measures include clocks, denominators and intended decisions. The two paging rules conflict. |
| 3 · End-to-end measurement | Partial | Detect, Save and Show cover the Console path in principle. Timing of the update in transit is ambiguous. Channel delivery gets “measured separately” without a start and end event. |
| 3 · Priority failure modes and mitigation | Direct | Ranked risks have an immediate response and a lead. The operating rules need to distinguish automatic recovery from a deliberate pause. |
| 3 · Observability, incident response and ownership as the system grows | Direct | Traces, metrics, dashboards, incident leadership, fallback and three support tiers answer the heading. The Console owner after ten agencies is implicit. The wider organizational transition is less explicit than on-call ownership. |
| 3 · Reliability versus shipping | Direct | Internal budget, progressive rollout, limits on affected releases and 20–30% at scale express a policy. Hosting and edge decisions include reasons. The safety override needs criteria. |
| 4 · Three-agency schema and reasoning | Direct | Shows state and county sources, the city event and why flat IDs with directory aliases beat geography in permanent names. |
| 4 · Extension approach and influencing factors | Direct | Stability, explicit access, reuse and placement are tied to concrete changes. Partner access needs one consistent identity rule. |
| 4 · Other considerations and opportunities | Direct | Isolation, grants, custody, shared CAD callbacks and four directory opportunities are explicit. |

## Numbers, stages and operating modes

| Check | Result and evidence |
| --- | --- |
| 10 s and 95% | The design, Alert path, gives cumulative deadlines of 5, 7 and 10 seconds. Part 3, end-to-end performance, and its summary give durations of 5, 2 and 3 seconds for Detect, Save and Show. The arithmetic and names agree. The pilot counts verified live-lane stops on eligible streams, including misses and unusable video as failures. The shorter wording loses that denominator. |
| 99% and 99.5% | The design, Requirements, and Part 3, Service health, measure fresh analysis per scheduled camera, including source outages and a rural exception. Part 3, balancing reliability and shipping, uses 99.5% internally for LENS-caused loss. Over 28 continuous days there are 40,320 minutes. One percent is 403.2 minutes. Half a percent is 201.6 minutes, consistent with “about 200 minutes” in summary 3. Separate targets can coexist. The remaining allowance cannot guarantee that outside outages fit. |
| Console | Part 3, Service health, uses 99.9% of staffed hours for the Console. This has a different denominator from camera coverage. |
| 140 cameras | Part 2, Questions by what they inform, and the design, Requirements, align with the client profile. The design, Overview, attributes “roughly 300 cameras” to a different example. |
| 248 Mb/s | Design, Reliability, capacity and cost. The 100 streams at 2 Mb/s use 200 Mb/s. Forty 150 kB images each second contribute 48 Mb/s using decimal units. The total is before overhead and assumes worst-case snapshot cadence. |
| Five GPU workers | Design, Reliability, capacity and cost. The 100 streams yield 1,500 decoded frames/s and 200 sampled inputs/s. Snapshots add 40 inputs/s. At 100 inputs/s capped at 70%, four workers provide 280 inputs/s. A fifth covers one worker loss. This is an inference estimate, not measured decode capacity. |
| Activation and growth | Part 2, Ready to go live, progresses from Run silently to Rehearse, Go live and Expand. The design, Rollout, describes the same sequence. Its Now and Next bands match Part 3, operational ownership, at 1–2 and 3–10 agencies. “Later” is technology-dependent. “Beyond 10” is a support tier. The two labels need not mean the same thing. |
| Review and CAD | The design, Review and handoff, separates default `review_all` from tested `selective`. Part 1, preserve, change or simplify, adds freshness and reliable location. Part 2, Questions by what they inform, and the design, CAD integration, use standalone, read-only and bidirectional. These are independent of review policy. Only the agency dispatches. |
| Identity | The design, Security and compliance, uses issuer and subject for a person. Part 4, the three-agency schema, names resources by environment, tenant, kind and ID under v1. CAD records add the source instance. Neither an alias nor a matching external number establishes access. |
| Recovery | The design, Reliability, capacity and cost, distinguishes restoring a region from replacing lost workers in a zone. The pilot accepts temporary camera loss during replacement. A passive copy can coexist with a single active region. The parts need to say which is being deferred. |

## Evidence behind the decisions

The IDs identify the design, structure and style reviewers’ observations. L marks checks by the review lead. Severity applies to the shared finding, so duplicates add no extra work.

### Timing and paging

**Major · D2, H1, W2 · Part 3, Why end to end and end-to-end performance.** Save ends with “the alert being saved and the first clip ready”. Show begins “From the Console update”. The update can arrive before or after the clip is ready. “The sum of the three” can double-count or miss elapsed time. Calculate onset to usable playback directly, then use the stages for diagnosis. Give each channel a start such as notice eligibility and an end such as recipient acknowledgement. Keep human review separate.

“Here is a failure that every component metric would call a success” goes beyond what “the clip was ready at second 6” and “the 12 seconds before playback at second 18” establish. Show has a 3 s budget and the update time is unknown. Only detection is shown to have passed. The human report at 15 s demonstrates a separate three-second loss of lead time.

**Major · L1 · Part 3, end-to-end performance · Design, Observability and operations.** “The trace ID travels in Kafka message headers” is incomplete beside “through gRPC calls and Kafka headers”. In particular, “they don't call each other directly” is an overstatement given Alert path’s “The tracker sends the observation to the core over gRPC”. Explain the same trace across the synchronous call and Console update. Also distinguish “the first frame playing” from “when the dispatcher can play the video”. A manual click can change one time without changing the other. The unsynchronized fallback “from when LENS received the frame” omits upstream delay, so label it separately from the onset target.

**Major · D1, H3, W1 · Part 3, Service health and Observability · Summary 3, Observability and ownership.** The table pages when “the end-to-end p95 to playable video exceeds 10 seconds”. The summary says “Only lost coverage, stale queues and uncertain CAD writes page.” The operations section adds “Everything else is a ticket.” The design, Observability and operations, repeats the short list without the word “only”. Choose one rule including workstation failures and make the shorter accounts refer to it.

### Launch and operations

**Major · D5, H2 · Part 2, Ready to go live · Part 3, operational ownership · Design, Rollout.** The design’s first exit is “One camera group meets the live criteria with existing staff”. Expansion requires “Both leads confirm” better outcomes “on comparable shifts while retaining all limits”. These are different decisions. The expansion link points back to Rollout instead of Part 3, Outcomes. In the failure table “Stale or unavailable console” belongs to “Platform”. The later list “ingest, detection, core, delivery” leaves that responsibility implicit. Carry the existing owner through the transition.

**Major · L2 · Part 2, highest-risk phase · Design, CAD integration and Key decisions · README, AI disclosure.** The rehearsal says LENS “finds none and starts to create one” after looking for an incident. The design says it “creates a CAD alert only if the vendor prevents a second response”. Specify which object the connector creates. The README says “LENS writes to CAD only where the installed release supports it and prevents a second response” while Risks says “Otherwise attach to a verified match.” Distinguish creating alerts from attaching evidence to an existing incident. Keep agency dispatch authority explicit.

**Major · L3 · Part 2, Pausing and resuming · Part 3, failure modes and Incident response.** “resume automatically” at a preset would bypass “only after its fix passes on replay in the test queue and both leads approve” if a manual hold also exists. A routine return to calibration and lifting an explicit pause can be different events. Give the pause priority.

**Major · L4 · Design, Review and handoff · Part 3, failure modes.** “notices went out automatically” in Figure 3 treats a send as complete. Yet Part 3 says “check CAD for any write that got no reply”. Say whether OPEN means authorized, attempted or delivered when Slack succeeds but CAD remains uncertain. Keep the existing separate agency response status.

### Identity and recovery

**Major · D3, H4 · Part 4, extending the schema and Isolation · Design, Security and compliance.** “They own no records, so they need no tenant” sits beside “People belong to one tenant” and “one home tenant”. Explain whose identity a partner uses and which grant is checked. An external organization can own no resources while its people still have a home tenant.

**Major · D4, H5, W4 · Design, Glossary and Review and handoff · Part 4, extending the schema.** “One hazard on one camera” conflicts with “The same stop seen in consecutive frames or overlapping cameras merges into one alert.” Part 4 says “Each creates its own event” for two agencies. Use one hazard per tenant with multiple source observations.

**Major · D6, W3 · Summary 3, Balancing reliability and shipping · Part 3, balancing reliability and shipping · Design, Reliability, capacity and cost.** “backup and restore to a second region” is supported by the design’s “database snapshots and permitted evidence are copied to a second GovCloud region”. The part itself says “one spare GPU worker in one region, not a second region” and mentions a general restore drill. Part 1, future expansion, has both “a second active region” and “a second region each needs a measured reason”. Apply “active” consistently. Name the backup destination in Part 3 if the summary keeps the claim.

### Reading friction

**Minor · W5.** Summary 1 uses CAD and DOT before expansion. Summary 2 asks “Will LENS hold CJI” while the design, Glossary, calls it “the data it protects”. Spell out computer-aided dispatch, Department of Transportation and criminal justice information on first use. The first summary’s “SRE SLOs” and the third summary’s “managed EKS, MSK and RDS” are easier to scan as functions.

**Minor · W6.** Part 2, Ready to go live, puts isolation, both modes and three CAD scenarios into the Rehearse cell. Separate the expected outcomes for a racing call, lost reply and late status.

**Minor · H6, W7.** The README’s review history competes with the four opening answers. Put the reading route first. The README, AI disclosure, says “Resolved all twelve, listed below” but shows nine rows. Label grouped examples or reconcile the count.

**Minor · H7.** The expansion link resolves, but Part 3, Outcomes, contains the decision it promises.
