# Scope and severity check · Stage 8

**No residual blocker.** The design critic’s D1 example depends on a hypothetical uplink and a wait for the entire clip. The proposal does not mandate either. It does need to explain and demonstrate authorized playback for eligible feeds. Keep this as a major design issue.

The independent reviewer read all 725 design lines, the repository overview, the zoom-out standard and all three new reports. There was no application code available for reuse comparison. This was a scope check on proposed changes.

| Decision | Severity | Inputs | Keep in the design |
| --- | --- | --- | --- |
| R1 | Major | D1, Z4, I2, W1, H1 | Connect evidence to an alert and authorized playback. Predefine eligibility, live-only handling, snapshot scope and scoring. Leave protocol choices open. |
| R2 | Major | Z1, I1, C1, D2, H2, W2 | Separate downstream replay from detector evaluation. Revisit Kafka on that basis without redesigning the pipeline. |
| R3 | Major | Z3, I3, C2, D3, H4, W3, L3 | Define one tenant’s hazard episode, continuity after a gap, handling of dismissed stops and late frames. Omit recovery algorithms. |
| R4 | Major | I4, D5, H1, Z3 | Keep shared messages behind the checked API. Require a grant and an event match before revealing another agency’s status. There is no demonstrated leak. |
| R5 | Major | C3, D6, H3, L2 | Keep connectors in the core. Bound shared resources, recheck authority at send time and separate delivery results from automatic approval. |
| R6 | Major | Z2, C4, C5, W6 | Use timed rehearsals and then actual shifts. Reconcile coverage, recovery and paging. The consolidated report separates launch measurement from incident operations. |
| R7 | Major | W5 | Make the retention policy an illustrative minimum or maximum subject to records review. |
| R8 | Nit | D4, W4, C6, H5, W7, L1 | Keep one combined load test because the sizing already acknowledges decoder limits and zone loss. Qualify unsupported claims, repair decision links and simplify Figure 2. Preserve useful standalone summaries and attribution. |

No additional service, cross-agency workflow or infrastructure expansion is needed to explain these decisions.
