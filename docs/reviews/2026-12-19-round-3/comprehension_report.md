## What this proposes

LENS would analyze approved camera feeds, combine repeated sightings into alerts and show dispatchers playable evidence within ten seconds for 95% of verified stops on eligible streams. Each agency would control reviews and notifications while retaining dispatch authority in CAD. The team would test in shadow mode, rehearse failures and launch one camera group before expanding.

## How the existing system works, per this document

LENS already runs in production. The author understands it to have working camera connectors, human approval and a web interface separate from agency CAD. The author inferred much of this from a pilot demonstration and plans to verify the architecture, staffing and operational performance.

## Findings

**C1 — Major · S107, 173, 246, P1:93, P2:78.** Kafka stores detections and alert revisions, yet the design promises to replay them through a new detector. A reader can follow how to retest a dwell rule but cannot tell where the new detector gets the original frames or which feeds permit their retention. Rehearsal mentions approved footage without connecting it to model evaluation.

**C2 — Major · S225, 308, P4:83.** The glossary limits an alert to one camera. The lifecycle merges sightings across overlapping cameras, while two agencies watching the same camera produce separate events. Define the unit of alert identity and explain how contributing cameras relate to the owning agency.

**C3 — Major · S206–222, P3:67.** `OPEN` means automatic notices went out, yet destinations can fail independently. The reader cannot determine the alert state when Slack succeeds and CAD remains uncertain, or what rejecting an already announced alert does to recipients.

**C4 — Major · P2:82, P3:65, 83.** A moved camera resumes automatically at its calibrated preset. The recovery instructions require isolated replay and joint approval before resuming. Operators need to know which incidents qualify for automatic recovery.

**C5 — Major · S43, P3:34, 71, 95.** Every camera has a 99% coverage requirement, yet rural cellular sites receive a lower target. The text also leaves unclear whether reduced coverage from glare or obstruction counts toward fresh analysis. These choices change whether a group passes launch criteria.

**C6 — Nit · P2:80, P3:38, 95, S274–282.** The rollout links for “better assignment outcomes” and “Safety stops” lead to a section that defines neither. The assignment measure appears in P3:38. The conditions that override the error budget need a direct explanation.

Read all lines of S1–316, P1:1–93, P2:1–82, P3:1–113 and P4:1–121.
