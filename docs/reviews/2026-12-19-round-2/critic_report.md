# Critic review · Stage 7

Three independent reviewers read all five files and the README. Design and structure used the feature specification standard. The style reviewer checked wording against what the documents establish. S refers to the system design, E1–E4 to Parts 1–4. Prior review reports and external references were excluded.

## Design

The proposal presents alternatives and addresses the required design areas. These findings concern the behavior implied by those decisions.

| ID | Severity | Evidence | Finding and change |
| --- | --- | --- | --- |
| D1 | Major | [S 109](../../design/system-design.md), [S 159](../../design/system-design.md), [S 232](../../design/system-design.md), [E1 93](../../design/part-1.md) | A detector needs frames. Retain the Kafka replay argument for tracking and downstream rules, use approved labeled footage or parallel live feeds for detectors, then reconsider the cost of MSK against the narrower benefit. |
| D2 | Major | [S 140–142](../../design/system-design.md), [S 188–205](../../design/system-design.md), [E3 67](../../design/part-3.md) | A delayed first attempt can carry an obsolete approval just as a retry can. Check current authorization, policy and review version before every send. Specify the response to an in-flight or completed notice when facts change. |
| D3 | Major | [S 211](../../design/system-design.md), [S 296](../../design/system-design.md), [E3 42](../../design/part-3.md) | Dismissal can hide a replacement car after a feed gap. Use tenant, time, location and continuity to associate observations. Return uncertain matches to review. |
| D4 | Major | [E4 83](../../design/part-4.md), [E4 96–110](../../design/part-4.md), [S 124–127](../../design/system-design.md), [S 146](../../design/system-design.md) | A shared topic delivers records to its readers before filtering. Identify trusted consumers, authorize each Console stream and delivery, and require permission to reveal a second agency's activity. |
| D5 | Major | [E2 77–80](../../design/part-2.md), [E3 40](../../design/part-3.md) | Silent operation cannot measure operator workload with alerts. Time comparable rehearsals with and without LENS before limited launch. Confirm observed workload before expanding. |
| D6 | Nit | [E3 22–28](../../design/part-3.md), [E3 81](../../design/part-3.md), [E3 87](../../design/part-3.md) | A wrong alert reaching officers is Sev 1 and absent from the exclusive paging list. Page for dispatch impact and reference one table for thresholds. |

## Structure

Headings, tables and fences pass inspection. Local links resolve. Some take the reader to the wrong decision.

| ID | Severity | Evidence | Finding and change |
| --- | --- | --- | --- |
| H1 | Major | [S 211](../../design/system-design.md), [S 296](../../design/system-design.md) | Align the glossary with the lifecycle. One tenant's alert may have several supporting cameras. |
| H2 | Nit | [E2 80](../../design/part-2.md), [S 262–270](../../design/system-design.md), [E3 38](../../design/part-3.md) | The expansion test links to rollout, which links back to activation. Point to the assignment measure in Part 3 §1. |
| H3 | Nit | [S 250](../../design/system-design.md), [E3 58–72](../../design/part-3.md), [E3 91–95](../../design/part-3.md), [E3 109–113](../../design/part-3.md) | The link lands at sizing below the other two promised topics. Link failure modes, error budget and sizing separately. |
| H4 | Nit | [E4 115–121](../../design/part-4.md) | Put directory opportunities under their own heading alongside CAD updates. |

## Style and precision

| ID | Severity | Evidence | Editorial action |
| --- | --- | --- | --- |
| W1 | Major | [S 109](../../design/system-design.md), [S 159](../../design/system-design.md), [S 232](../../design/system-design.md), [E1 10](../../design/part-1.md), [E1 93](../../design/part-1.md) | CALIBRATE the model replay claim to the inputs retained. |
| W2 | Major | [S 211](../../design/system-design.md), [S 296](../../design/system-design.md), [E4 83](../../design/part-4.md) | CALIBRATE the alert definition to the owning tenant and one or more cameras. |
| W3 | Major | [E3 22–28](../../design/part-3.md), [E3 81](../../design/part-3.md) | CALIBRATE the blanket ticket rule to include the table's actual paging conditions. |
| W4 | Major | [E4 66](../../design/part-4.md), [E2 53](../../design/part-2.md) | CALIBRATE the retention example. The jurisdiction remains open. State whether an applicable rule sets a minimum or maximum before describing local overrides. |
| W5 | Nit | [E1 12–14](../../design/part-1.md), [E1 57–76](../../design/part-1.md) | DROP claims about existing trust and the first year's replacement value until investigation supports them. Preserve the recommendation. |
| W6 | Nit | [E1 7–16](../../design/part-1.md) | DROP the repeated demo citation, outcome and ownership statement. Keep the distinction between the Console and CAD. |

## Additional checks by the review lead

**P1 · Major · [E3 25](../../design/part-3.md), [E3 35](../../design/part-3.md), [E3 54](../../design/part-3.md).** The two stage percentiles can pass while the proposed joint target fails. In a constructed set of 100 stops, 90 meet both deadlines, five detect at 6 s and play at 9 s, and five detect at 4 s and play at 11 s. For the 90, use 4 s and 8 s. The nearest-rank p95 values are 4 s and 9 s. Only 90% meet both. Compute the joint pass rate directly for launch and keep the stage metrics for diagnosis.

**P2 · Major · [S 159](../../design/system-design.md), [E3 64](../../design/part-3.md), [E3 70](../../design/part-3.md).** Keying by camera does not say what happens if a buffered older observation arrives after a fresh one during failover. Give the tracker a capture-time or source-sequence rule so that stale data cannot extend dwell or restore coverage.

The published sizing inputs yield 248 Mb/s, 1,500 decoded video frames/s and 240 inference inputs/s. Four workers at the proposed cap provide 280 inputs/s. A 1% allowance over 28 days is 403.2 minutes. These are arithmetic checks only.
