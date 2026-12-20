# Scope and severity check · Stage 8

**No architectural blocker remains after consolidation.** D1 identifies an invalid detector evaluation method. The design can use separate evaluation inputs without changing how live alerts reach dispatchers. Keep the issue as a major correction. Retain the common left-to-right direction for all three figures.

The independent reviewer checked all 726 design lines, the repository overview, the architecture standard and this round’s first three reports. There was no application code to compare for reuse. This pass evaluated the suggested changes without editing the design.

| Decision | Severity | Input findings | Scope |
| --- | --- | --- | --- |
| R1 | Major | D1, Z1, I1, C1, H2, W2 | Separate rule replay from detector tests. Keep the existing PostgreSQL alternative. |
| R2 | Major | D2, D5, C2, H3, W3 | Define tenant and hazard identity across views. Reject stale input for live dwell. Review uncertain continuity. |
| R3 | Major | Z2, D6, W5 | Use the responsible center for each road and direction. Control access to shared activity and topics. |
| R4 | Major | Z3, C3, I2, D3, W1 | Establish eligibility and permitted revocation delay. Leave feeds without tested playback silent. Add a new media path only if needed. |
| R5 | Major | D4, H1, W3, C6 | Separate permission from actual delivery. Existing prose keeps pending responses visible. Clarify that clearance preserves the deadline without adding a second lifecycle. |
| R6 | Major | I3, D7, C5, H4, W4 | Use one paging table. Show fresh analysis and live alerting separately. Reserve independent verification for outcome measurement. |
| R7 | Major | C4, L2, H5 | Distinguish routine recovery from a manual hold. Measure rehearsal workload and validate on live shifts. Define safety stops where the link lands. |
| R8 | Nit | Z4, W6, W7, L1, L3 | Limit speculative promises, qualify unsupported claims and cut repeated text. Keep the figures consistent and state the direction of the retention rule. |

**R9 · Major clarification within R2.** [S 64](../../design/system-design.md) calls the edge output observations. [S 127–130](../../design/system-design.md) places detections before the tracker and observations after it. [P3 103](../../design/part-3.md) describes local inference and deferred uploads. Specify which stage runs at the edge. Sending detections to the tracker keeps Figure 2 intact. A late clip should update evidence only.
