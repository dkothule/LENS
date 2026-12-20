# Critic review · Stage 7

Three independent reviewers read the five files in full. Design and structure used the feature specification standard. The style reviewer checked the claims against the proposal. This report preserves each reviewer’s severity before the scope check. S denotes the system design and P1–P4 denote the four parts.

## Design and deployment

| ID | Severity | Evidence | Finding and recommendation |
| --- | --- | --- | --- |
| D1 | Blocker | [P3 50–52](../../design/part-3.md), [P3 103](../../design/part-3.md), [S 126–138](../../design/system-design.md), [S 187–189](../../design/system-design.md), [P4 108–111](../../design/part-4.md) | A complete three-second clip at 2 Mb/s takes at least six seconds over a hypothetical 1 Mb/s uplink. Starting at second five misses the deadline if playback waits for the upload. Show how the worker selects the clip and the Console gets the first playable segment. Test authorized live or low-bitrate playback and define eligibility. |
| D2 | Major | [S 107](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 93](../../design/part-1.md), [P2 78](../../design/part-2.md) | A new visual detector needs approved frames or a live comparison. Reassess Kafka against downstream replay needs. |
| D3 | Major | [S 151–153](../../design/system-design.md), [S 173](../../design/system-design.md), [S 225](../../design/system-design.md), [S 246](../../design/system-design.md), [S 308](../../design/system-design.md), [P3 113](../../design/part-3.md) | Old and replacement workers may both publish. Describe how to recognize the current source, restore tracker state and avoid repeated writes. Test restart during a dismissed stop and after a vehicle changes. |
| D4 | Major | [P3 95](../../design/part-3.md), [P3 101–113](../../design/part-3.md), [S 262](../../design/system-design.md) | Four evenly loaded workers each need 25 streams, 375 decoded frames/s and 60 inference inputs/s. Confirm simultaneous decode, buffering, inference and reconnect capacity. With a 3+2 split, losing a zone leaves 140 or 210 inputs/s at the cap. Measure recovery time and affected feeds. |
| D5 | Major | [P4 96–110](../../design/part-4.md), [S 128–136](../../design/system-design.md), [S 159](../../design/system-design.md), [S 256](../../design/system-design.md) | Identify trusted topic consumers. Show the checked Console stream and test revocation during a subscription or queued delivery. Require permission for the other agency’s activity indicator. |
| D6 | Major | [S 153–155](../../design/system-design.md), [S 199–206](../../design/system-design.md), [S 212–220](../../design/system-design.md), [P3 67](../../design/part-3.md) | Validate review, policy and grants on delayed first sends as well as retries. Describe how stale work is canceled, uncertain attempts reconciled and completed notices corrected. |

## Structure

The standard’s required areas are present. Headings, fences and tables are intact.

| ID | Severity | Evidence | Finding and recommendation |
| --- | --- | --- | --- |
| H1 | Major | [S 109–147](../../design/system-design.md), [S 159](../../design/system-design.md), [S 174](../../design/system-design.md), [P4 98–110](../../design/part-4.md) | Figure 2 appears to bypass the Console API and leaves out playback. Name the service hosting the consumer and distinguish the web app from the core deployment. |
| H2 | Major | [S 107](../../design/system-design.md), [S 127–130](../../design/system-design.md), [S 147](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 93](../../design/part-1.md) | Match the replay argument to the inputs shown. Identify the permissions for each evaluation path. |
| H3 | Major | [S 155](../../design/system-design.md), [S 199–206](../../design/system-design.md), [S 211–222](../../design/system-design.md), [P3 67](../../design/part-3.md) | Figure 3 conflates automatic authorization and completed sends. Track outcomes by destination. |
| H4 | Major | [S 225](../../design/system-design.md), [S 308](../../design/system-design.md), [P3 42](../../design/part-3.md), [P4 83](../../design/part-4.md) | Align the glossary with one event per tenant and hazard, supported by one or more camera observations. |
| H5 | Nit | [P2 80](../../design/part-2.md), [P3 38](../../design/part-3.md), [P3 95](../../design/part-3.md), [S 274–282](../../design/system-design.md) | Link expansion to the assignment measure and safety stops to named rollback conditions. |

## Style

| ID | Severity | Evidence | Action |
| --- | --- | --- | --- |
| W1 | Major | [S 11](../../design/system-design.md), [S 20](../../design/system-design.md), [S 42](../../design/system-design.md), [P3 35](../../design/part-3.md), [P3 107](../../design/part-3.md) | CALIBRATE the overview to 95% of verified live-lane stops on eligible streams. Distinguish snapshots. |
| W2 | Major | [S 107](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 10](../../design/part-1.md), [P1 93](../../design/part-1.md) | CALIBRATE the replay claim to the inputs available. |
| W3 | Major | [S 225](../../design/system-design.md), [S 308](../../design/system-design.md), [P4 83](../../design/part-4.md) | CALIBRATE the single-camera definition to match tenant ownership and overlapping views. |
| W4 | Major | [P1 76](../../design/part-1.md), [S 245](../../design/system-design.md) | CALIBRATE claims of trust, first-year value and measured review behavior. Describe the proposed choice and how to validate it. |
| W5 | Major | [P4 66](../../design/part-4.md), [P2 53](../../design/part-2.md) | CALIBRATE the retention example to the unspecified jurisdiction and identify a minimum or maximum. |
| W6 | Major | [P3 22–28](../../design/part-3.md), [P3 81](../../design/part-3.md) | CALIBRATE the blanket ticket rule by referring to the full paging table. |
| W7 | Nit | [P1 7–16](../../design/part-1.md), [P2 8–18](../../design/part-2.md), [P3 7–18](../../design/part-3.md), [P4 70–86](../../design/part-4.md) | DROP repeated summaries, attribution and table introductions. |

## Checks by the review lead

**L1 · Nit · [S 97–102](../../design/system-design.md), [S 109–147](../../design/system-design.md).** The installed Mermaid CLI rendered all three diagrams. Figure 2 has a 2,490 × 787 viewBox and a 16 px base font. Scaling it to a 900 px column reduces that font to roughly 5.8 px. White text on the external gray and container blue has contrast ratios of about 2.85 to 1 and 3.49 to 1. Shorten labels, move implementation names into the table, darken the fills and check the diagram at reading width. Actual sizing depends on the viewer.

**L2 · Major · [S 155](../../design/system-design.md), [S 175](../../design/system-design.md), [P1 26](../../design/part-1.md), [P3 67](../../design/part-3.md).** The change to connector modules clarifies deployment. Independent consumer groups let each destination progress at its own pace, but a stalled CAD request can still occupy the core’s shared resources. State how capacity is bounded per destination and test CAD timeouts while dispatchers keep reviewing and Slack continues. A new service is unnecessary to describe this behavior.

**L3 · Major · [S 173](../../design/system-design.md), [P3 64–65](../../design/part-3.md).** The key groups camera messages. It cannot establish capture order if a worker flushes an older frame after a replacement has published a fresh one. Keep an old observation from advancing live dwell or resetting the freshness clock.

All 32 local Markdown links in the five files resolved. A valid anchor can still point readers to a section that lacks the promised answer.
