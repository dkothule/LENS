# LENS Detect · Real-Time Traffic Hazard Detection

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

LENS Detect monitors traffic cameras for hazards. Can the same team cover more roads and send help sooner, even when nobody calls 911?

Dispatchers use the [LENS Console](docs/design/system-design.md#review-and-handoff) to review video, verify hazards and pick up unfinished work across shifts. [Agency policy](docs/design/system-design.md#review-and-handoff) controls which notices need approval. The agency decides whether to dispatch and records the response in CAD.

| Part | Decision |
| --- | --- |
| [1 · Architecture and technical strategy](docs/design/part-1.md) | What should LENS own, preserve and reuse? |
| [2 · Product activation](docs/design/part-2.md) | When can a regional dispatch center safely enable live alerts? |
| [3 · Reliability, performance, and operational excellence](docs/design/part-3.md) | How do we measure time saved and detect lost coverage? |
| [4 · Namespace schema](docs/design/part-4.md) | How do a state, county and city identify and share resources? |

## [System Design](docs/design/system-design.md)

| Question | Where to look |
| --- | --- |
| What problem does it solve, and what is out of scope? | [Overview](docs/design/system-design.md#1-overview) and [goals and non-goals](docs/design/system-design.md#2-goals-and-non-goals) |
| What must it do, and what does it depend on? | [Requirements](docs/design/system-design.md#3-requirements), [assumptions](docs/design/system-design.md#4-assumptions) and [dependencies](docs/design/system-design.md#5-dependencies) |
| How is it built? | [Architecture](docs/design/system-design.md#6-architecture) |
| Where does the ten-second budget go? | [Alert path](docs/design/system-design.md#alert-path) |
| How do dispatchers review, hand off and reach CAD? | [Review and handoff](docs/design/system-design.md#review-and-handoff) and [CAD integration](docs/design/system-design.md#cad-integration) |
| Which decisions shaped it, and why? | [Key decisions](docs/design/system-design.md#8-key-decisions) |
| How is it secured, sized and operated? | [Security](docs/design/system-design.md#9-security-and-compliance), [capacity](docs/design/system-design.md#10-reliability-capacity-and-cost) and [operations](docs/design/system-design.md#11-observability-and-operations) |
| What gets built first, and what could go wrong? | [Rollout](docs/design/system-design.md#12-rollout), [risks](docs/design/system-design.md#13-risks) and [open questions](docs/design/system-design.md#14-open-questions) |

## AI Disclosure

**The design, the four parts and the decisions in them are mine.** I used AI assistants to research the domain, brainstorm ideas, review and edit the writing.

For review I ran the [Elephant-Goldfish Model (EGM)](https://egm.dev) by Google, a multi-agent plugin whose reviewers read the documents with no shared context. Each round ran seven reviewers through stages 5 to 8, covering zoom-out, comprehension, design, structure and style, then a scope check that cut suggestions a reader would not need. I decided which findings to accept, and kept some edge cases as open questions rather than adding them to the design. The reports are in [docs/reviews](docs/reviews/).

| Round | Reports | Result | What I changed |
| --- | --- | --- | --- |
| 1 | [2026-12-19-round-1](docs/reviews/2026-12-19-round-1/) | No blockers, 12 major | Resolved all twelve. The main changes are below. |
| 2 | [2026-12-19-round-2](docs/reviews/2026-12-19-round-2/) | No blockers, 8 major, 2 editorial | Redrew the figures in C4 and reduced the containers to the parts that deploy separately. Its replay finding is fixed in round 4. |
| 3 | [2026-12-19-round-3](docs/reviews/2026-12-19-round-3/) | No blockers, 8 major, 3 minor | Drew the playback path and Console updates through the core, isolated each delivery connector, and aligned the rural coverage target and retention rule. |
| 4 | [2026-12-19-round-4](docs/reviews/2026-12-19-round-4/) | No blockers, 7 major, 3 minor | Corrected the replay claim, so a new detector runs in shadow mode. Compacted Figures 2 and 3 and fixed edge wording and cross-agency visibility. |
| 5 | [2026-12-20-round-5](docs/reviews/2026-12-20-round-5/) | No blockers, 6 major, 9 minor | Timed handling time in rehearsal as go-live evidence, measured end-to-end latency directly with shared stage boundaries, set one paging rule with named safety stops, gave partners a tenant that owns no records, defined an alert as one hazard episode per agency, clarified that the second region holds only backups, and added an engineering organization plan to the rollout. |

Round 1 findings and my changes.

| Finding | My change |
| --- | --- |
| GPU sizing did not say what happens when a zone is lost | Four workers carry the load and a fifth covers one failure. Losing a zone in the pilot is a paged coverage loss. |
| An automatically notified alert could not be rejected or sent back to review | Both transitions are in the alert lifecycle. |
| Components had different names in each figure and in Part 1 | One set of five names everywhere, and the Console's review path is drawn. |
| Banning IDs from telemetry blocked per-camera coverage metrics | Labels carry the tenant and an opaque camera ID, never event IDs, CAD numbers or caller details. |
| Kafka keys were described two ways, and quotas were tied to message keys | Keys are tenant plus camera or alert. The quota claim is gone. |
| LENS seemed to write to CAD while rejecting CAD writes | LENS creates CAD alerts only where the installed release prevents a second response, and otherwise attaches evidence to a matched incident. |
| Part 3 listed failures without a priority | The table is ranked by dispatch impact, with the five headline failures first. |
| Part 4 never showed what a grant names | One grant example, with tenants, resource, permissions and expiry. |
| Small wording problems in the design | Fixed a repeated phrase, "verified alert", the FIPS glossary entry, a past-tense claim and "agency ID" vs "tenant ID". |
