## What this proposes

LENS would analyze authorized camera feeds, group observations into hazards and show dispatchers the location and playable evidence within ten seconds for 95% of verified stops on eligible streams. Agencies would control review and delivery policy while CAD retains responsibility for dispatch. Expansion would follow measured improvements in coverage, workload and assignment outcomes.

## How the existing system works, per this document

Dispatchers monitor more cameras than they can watch continuously and often learn of hazards through 911 or passing units. The author infers that production LENS already has working camera connectors, human approval and a separate operator interface. The actual deployment, integrations and performance remain unverified.

## Findings

- **C1 · Major · S107,174,247 · P1:93 · P2:78** — Kafka stores detections and revisions. A new detector needs source frames. Explain which evaluations can replay detections alone and where authorized footage for detector comparisons comes from.
- **C2 · Major · S226,309 · P4:83** — The glossary defines one alert per camera, the review flow merges overlapping cameras, and two agencies can create separate events from one source. Define the unit of deduplication and explain how a returning vehicle differs from a dismissed stop after reconnection.
- **C3 · Major · S41–42,136,148 · P3:35 · P4:108–111** — The example grant permits live viewing and analysis. The only playback path shown requires a stored clip. Explain what a dispatcher sees with live-only rights and whether these feeds count toward the playback target.
- **C4 · Major · P2:82 · P3:65,83** — A camera returning to its calibrated preset resumes automatically, while incident recovery requires isolated replay and joint approval. Specify which conditions permit automatic recovery and when a manual pause overrides it.
- **C5 · Major · P3:22–28,81** — The metric table pages for latency and consumer lag. The operating policy sends everything outside coverage loss, stale queues and uncertain writes to tickets. Clarify which action applies when playback alone slows.
- **C6 · Major · S207–223,228 · P3:68** — The lifecycle permits resolution while the response is unknown. Define who resolves an alert and whether an unresolved response remains visible and escalates after the hazard clears.

Read all lines of S and P1–P4.
