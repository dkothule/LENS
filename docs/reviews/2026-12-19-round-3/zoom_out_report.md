# Architecture review · Stage 5 · 65eb7d8

Both independent reviewers read all 725 lines. The architecture reviewer also checked the project overview and found no application source for reuse. The design makes dispatch ownership clear. The largest gap in Figure 2 is the route from stored video to the person reviewing an alert. S denotes the system design and P1–P4 denote the four parts.

## Skeptical architect

| ID | Severity | Evidence | Recommendation |
| --- | --- | --- | --- |
| Z1 | Major | [S 107](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 10](../../design/part-1.md), [P1 93](../../design/part-1.md) | Detections support rule replay. New detectors need approved frames or parallel shadow runs. Decide whether tracking replay and independent consumers justify Kafka relative to the proposed PostgreSQL fallback. |
| Z2 | Major | [P2 77–80](../../design/part-2.md), [P3 40](../../design/part-3.md) | Silent testing cannot establish operator workload. Use comparable timed rehearsals before launch and measure actual handling time during a limited live trial. |
| Z3 | Major | [S 225](../../design/system-design.md), [S 308](../../design/system-design.md), [P4 83](../../design/part-4.md) | Define an alert by tenant and hazard episode across cameras. Showing another agency’s activity requires both a match and permission. |
| Z4 | Major | [S 126–137](../../design/system-design.md), [S 187–189](../../design/system-design.md), [P3 103](../../design/part-3.md), [P4 108](../../design/part-4.md) | Clip delivery ends at S3 in Figure 2. Explain how the core authorizes playback, how live-only feeds qualify and what dispatch sees if an upload is late. |

## Inventive catalyst

| ID | Severity | Evidence | Conflict, resolution and cost |
| --- | --- | --- | --- |
| I1 | Major | [S 107](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 93](../../design/part-1.md), [P4 108](../../design/part-4.md) | Testing a new detector requires image inputs. Labeled footage needs rights and storage. Parallel live evaluation costs GPU time. |
| I2 | Major | [S 116–134](../../design/system-design.md), [S 151](../../design/system-design.md), [S 187–189](../../design/system-design.md), [S 246](../../design/system-design.md), [P3 50–52](../../design/part-3.md), [P3 103](../../design/part-3.md) | Tracking can survive worker loss while the local video buffer disappears. Explain how an authorized clip is selected, tied to the alert and marked playable. Expose missing evidence and score playback failures. Managing the buffer and correlating readiness adds work and leaves a possible loss window. |
| I3 | Major | [S 173](../../design/system-design.md), [S 225](../../design/system-design.md), [S 308](../../design/system-design.md), [P3 42](../../design/part-3.md), [P4 80–83](../../design/part-4.md) | A second vehicle may appear during a gap. Use road position, direction, time and continuity to associate observations. Return uncertain cases to review at the cost of occasional repeat work. |
| I4 | Major | [S 133](../../design/system-design.md), [S 159](../../design/system-design.md), [S 256](../../design/system-design.md), [P4 83](../../design/part-4.md), [P4 96–108](../../design/part-4.md) | Keep shared topics behind trusted services. Use the existing authorized Console stream and check permissions for shared status. This requires subscription authorization and revocation handling. |
