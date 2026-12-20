# Initial architecture review · Stage 5

The proposed pilot has a clear test. Can the same staff cover more roads and assign help sooner? The most consequential gaps concern what the system can infer from the data it retains.

Reviewed the system design and Parts 1–4 after the first round's fixes, with the README as context. Both independent reviewers completed the full reading. The repository contains no application source to compare for reuse. References use S for system-design.md and E1–E4 for Parts 1–4.

## Skeptical architect

| ID | Severity | Where | Finding and recommended change |
| --- | --- | --- | --- |
| Z1 | Major | S 109, 159, 232 · E1 93 | The stated case for Kafka includes testing a new detector on prior detections. A missed vehicle leaves no image input there. Separate rule replay from detector evaluation and justify the pilot broker on the remaining replay and recovery value. The design already names a PostgreSQL fallback. |
| Z2 | Major | S 211, 296 · E3 42 | The glossary limits alerts to one camera. The workflow merges overlapping views and the pilot counts one stop. Define the alert as a hazard episode owned by one tenant, with one or more camera observations. Show how an uncertain match affects dismissal. |
| Z3 | Major | E4 83, 103, 108–110 · S 124, 146 | Two grantees of one camera need separate permission to learn about each other's events. Omit the county indicator by default. Show how the Console receives an authorized stream through `watchAlerts`. Describe the Kafka key as a routing input. |

## Inventive catalyst

| ID | Severity | Where | Conflict, response and cost |
| --- | --- | --- | --- |
| I1 | Major | S 109, 159, 232 · E1 93 · E4 108 | The detector needs image inputs even when recording rights are absent. Replay approved independent footage or run a candidate in shadow where permitted. Budget for controlled footage or extra compute. |
| I2 | Major | S 29, 211, 296 · E3 64–65 | A dismissed car may leave during an outage. An identical view on reconnect can represent a replacement car. Suppress only with continuity evidence, such as an uninterrupted second view. Show the prior decision on an uncertain case and ask for review. This costs some repeat reviews and a threshold for gaps. |
| I3 | Major | S 50, 223 · E4 83, 108–110 | Tenant-specific queues can each act on the same stop. Record the responsible center per road and direction. Give other authorized queues a referral path and disclose activity only under a separate grant. Routing needs an owner and a disputed-boundary procedure. |

The six entries are reviewer observations. Overlapping observations are combined in the [consolidated report](consolidated_review_report.md).
