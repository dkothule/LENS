# EGM Stage 6 · Comprehension Test

**Target:** `design_draft.md`, FeatureRange 1..End (DetailedRange N/A)
**GoldfishContext:** none. This stage tests whether the document stands on its own.
**Reviewer:** `egm-comprehension`, dispatched directly with no document standard

## What this proposes

LENS Detect is a hosted, multi-agency service. It analyses traffic camera feeds owned by DOTs and cities, finds hazards such as stopped vehicles, debris, pedestrians and wrong-way drivers, and puts an alert with location and playable video in front of a dispatcher within 10 seconds. The pipeline is Python camera workers with TensorRT, then Kafka keyed by camera, then a per-camera tracker that applies a 3-second dwell rule, then a Go event core that talks gRPC and Postgres and uses an outbox. From there, separate Kafka topics feed a TypeScript Console and destination connectors (CAD, Slack, email). By default a human approves every alert before notices go out. CAD stays the system of record and LENS only advises. The core is meant to be domain-neutral, so "domain packs" can later reuse it for manufacturing and construction safety. It runs on AWS GovCloud under CJIS, uses edge processing only where links are weak, and rolls out through shadow mode.

## How the existing system works, per this document

Today, dispatch centers have hundreds of cameras and too few staff to watch them. Stopped cars are reported late by 911 callers or passing units, or not at all. Agencies run their own CAD for incidents and unit assignment, their own identity provider and their own networks. The cameras and the DOT sensor portal belong to third parties. Agency CAD releases differ in what APIs they expose, so how far LENS can integrate with CAD is unknown until it is verified per agency.

The reviewer could paraphrase every section, so there are no Blockers.

## Findings

1. **Major · §15 Glossary "ORI, FIPS" against §9 "FIPS-validated encryption".** The glossary defines FIPS as jurisdiction codes, but the only place FIPS appears in the body means the FIPS 140 cryptography standard. ORI is defined but never used in the body.
2. **Major · CAD write scope is contradictory.**
   - §8 decision 1 rejects "LENS opens incidents in CAD".
   - The §7 Bidirectional mode, though, "creates a CAD alert only if the vendor prevents a second response".
   - The document never says how a "CAD alert" differs from a "CAD incident", or whether Bidirectional is in scope now or is the "revisit" case.
   - §3 says "Send approved alerts to CAD" without qualification, while §4 says LENS runs standalone or read-only until integration is verified.
   - It is unclear what the CAD connector does in Standalone mode.
3. **Major · Figure 3 "Alert lifecycle" is incomplete.**
   - `OPEN` is never defined.
   - `OPEN` has no transition to `REJECTED` and no "Material change" transition back to review.
   - `REJECTED` and `PENDING_REVIEW` have no exit.
   - "Auto notify" against "Review required" has no stated criterion ("uncertain" is undefined).
   - The "Response unknown" state that the text stresses is not shown.
4. **Major · "Verified" means different things in different places.** §1 says "puts a verified alert in front of a dispatcher". In §7 the dispatcher verifies after the alert appears. In §3, "verified stops" means ground truth confirmed independently.
5. **Major · §5 Dependencies, CAD row.** "Dispatchers act in CAD directly" makes no sense if CAD itself is down. The row seems to describe a failure of the integration, not a CAD outage. The Identity provider row doesn't say whether the Console becomes unusable during an outage.
6. **Major · Figure 1 and Figure 2 disagree.**
   - Figure 1 has `CORE <--> CON`. In Figure 2 the Console only reads `lens.alerts`, and there is no path for review decisions to reach the core.
   - The sensor portal is missing from Figure 2.
   - Ingest and inference are split in one figure and merged in the other.
   - No CAD search path is shown for read-only mode.
7. **Major · The coverage SLO can't be checked.** "Fresh" has no frame-age threshold, and "scheduled minutes" is not defined (§3, §8).
8. **Nit.** "Camera group", "coverage area" and "area" are never defined, and they appear to be different units.
9. **Nit.** §8's "'Confirmed' was read as 'help is coming'" and "Transfers added states" refer to a history the reader hasn't seen, while the header says "Proposed design".
10. **Nit.** §1 repeats "too few people to watch them". "CHP" is not expanded. It is unclear whether CHP (about 300 cameras) is the first agency (140 cameras).
11. **Nit.** In §6 the topic table sits apart from Figure 2. The domain-pack table is the main length cost and brings in undefined acronyms (EHS, OT, OSHA 1910/1926). The §2 non-goal about interlocks comes before the reader knows other domains exist.
12. **Nit · Terminology drift.**
    - "event" and "alert" are used for the same thing.
    - "tenant" and "agency" are used interchangeably.
    - "resource" is undefined.
    - §9 says the agency scopes "Kafka keys", but the topic keys are camera and event.
    - "LENS" and "LENS Detect" are never distinguished.
13. **Nit.** Some §8 cells are cryptic on a quick read: "A topic appears without a consumer" and "incident 42 … Never, for identity".
14. **Nit.** The document doesn't say how the tracker separates a hazard from congestion, how urgency is ranked, or what "risk" means in "If the lane or risk changes".
15. **Nit.** The §10 capacity numbers have no one-line derivation. "Five GPU workers … with one spare" could mean five including the spare or five plus one.
16. **Nit.** In §12, "A LangGraph report assistant" appears from nowhere. "Either lead" doesn't name the leads. The union appears only in §13.
17. **Nit.** The §14 question "Which pre-accident conditions…" sits awkwardly next to the fixed hazard list in §2. "Who dispatches on state routes?" undercuts the §4 assumption that one center monitors each road. The PTZ question isn't linked to the mechanism it serves.
18. **Nit.** A Console "map" is never introduced (§5). §11 doesn't say whether coverage pages go to agency staff or to LENS on-call.
19. **Nit.** The document points to Parts 2–4, the README and the appendix for core material. That is fine inside the full set of documents, but those references are undefined if the document is read alone.

**Overall:** the document reads well and is the right length. The Majors group around three areas: the CAD write contradiction (2), the incomplete lifecycle diagram (3) and the two architecture figures disagreeing (6). The FIPS glossary error (1) is a one-line fix but visible to an expert reader.
