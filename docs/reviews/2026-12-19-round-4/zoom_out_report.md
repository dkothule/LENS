# Architecture review · Stage 5

Both independent reviewers read all 726 lines of the current five files. The architecture reviewer also checked the project overview. No application code was available to check for reuse. All three figures use the same left-to-right direction. S refers to the system design and P1–P4 to the four parts.

## Architecture and scope

| ID | Severity | Evidence | Finding and suggested change |
| --- | --- | --- | --- |
| Z1 | Major | [S 107](../../design/system-design.md), [S 174](../../design/system-design.md), [S 247](../../design/system-design.md), [P1 93](../../design/part-1.md) | Replay of detections can test downstream rules. Testing a replacement visual detector needs approved frames, including missed hazards, or a live shadow comparison. Judge pilot MSK costs against remaining replay and recovery needs. |
| Z2 | Major | [S 50](../../design/system-design.md), [S 226](../../design/system-design.md), [S 238](../../design/system-design.md), [P4 83](../../design/part-4.md), [P4 108–110](../../design/part-4.md) | Two independent queues need a rule for who can initiate a response. Apply the existing one-center assumption by road and direction. Require independent authorization for another agency’s status. |
| Z3 | Major | [S 30](../../design/system-design.md), [S 41–42](../../design/system-design.md), [S 135–136](../../design/system-design.md), [S 148](../../design/system-design.md), [P4 108](../../design/part-4.md), [P2 77–79](../../design/part-2.md) | The DOT example grants live viewing and analysis. Figure 2 covers stored clips. Decide before rollout if an authorized live view qualifies. Keep unqualified feeds silent. |
| Z4 | Nit | [S 163–170](../../design/system-design.md), [P1 87–91](../../design/part-1.md) | Treat manufacturing and construction as examples of possible reuse. Defer a shared interface until a second deployment confirms the common requirements. |

## Conflicts and costs

| ID | Severity | Evidence | Finding and trade-off |
| --- | --- | --- | --- |
| I1 | Major | [S 107](../../design/system-design.md), [S 174](../../design/system-design.md), [S 247](../../design/system-design.md), [P1 93](../../design/part-1.md), [P2 78](../../design/part-2.md) | Live comparison avoids retaining footage but uses more GPU capacity and is harder to reproduce. An independent set of approved clips needs rights and labels. |
| I2 | Major | [S 42](../../design/system-design.md), [S 136](../../design/system-design.md), [S 148](../../design/system-design.md), [P3 35](../../design/part-3.md), [P3 103](../../design/part-3.md), [P4 108–111](../../design/part-4.md) | A clip link can remain usable after a grant changes. State the permitted delay and check current rights on media requests where immediate enforcement is needed. Live playback adds bandwidth and latency costs. |
| I3 | Major | [S 21](../../design/system-design.md), [S 250](../../design/system-design.md), [P3 24–27](../../design/part-3.md), [P3 34](../../design/part-3.md), [P3 66](../../design/part-3.md), [P3 95](../../design/part-3.md) | A fresh camera in shadow mode or behind a stalled tracker can look covered. Show dispatch which feeds can produce live alerts alongside frame freshness. Tracking downstream progress adds telemetry and requires well-chosen timeouts. |
