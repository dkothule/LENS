## What this proposes

LENS would detect hazards, merge sightings into a shared alert and show dispatchers playable evidence. Agencies would start with human review, enable automatic notices selectively and retain control of dispatch. A pilot would test coverage, speed and workload before expansion.

## How the existing system works, per this document

Dispatchers have more cameras than they can watch continuously. The author infers that LENS already provides an operator interface separate from agency CAD, which records incidents and dispatch. The installed interfaces and production behavior still need verification.

## Findings

- **C1 · Major · Part 3, Why end to end and end-to-end performance.** The example says “every component metric would call a success”, yet playback takes “12 seconds” against “3. Show, 3 s”. That stage fails if it includes the full wait. The example shows why detection alone is insufficient.
- **C2 · Major · Part 3, Service health and Observability.** “Everything else is a ticket” excludes the table’s “end-to-end p95 to playable video exceeds 10 seconds” and workstation failures. The summary repeats the narrower paging rule. Which failures wake on-call?
- **C3 · Major · Part 2, Ready to go live.** “Measure live feeds without operator alerts” leaves no opportunity to observe “No net increase in handling time” in shadow mode, as the summary implies. Identify which workload evidence comes from timed rehearsals.
- **C4 · Major · Part 4, Isolation and extending the schema.** Partners “need no tenant”, yet “People belong to one tenant” and grants name “both tenants”. How does a tow operator receive access?
- **C5 · Major · Design, Review and handoff and Glossary.** “One hazard on one camera” conflicts with “overlapping cameras merges into one alert.” State whether the unit is one hazard per agency across cameras.
- **C6 · Major · Design, Rollout.** Part 3 links “rollout's safety stops” here, but the section says only that either lead “can pause a faulty camera or destination”. Readers cannot tell which conditions override the error budget.
- **C7 · Minor · Summaries and README.** Expand CAD on first use. Explain CJI as criminal justice information where the hosting question first appears. The glossary identifies it only as “the data it protects”.

Read the summaries, README, all four parts and the design in full, in order.
