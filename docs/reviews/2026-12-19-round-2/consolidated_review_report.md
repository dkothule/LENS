# LENS Detect · Follow-up design review

**Fix the replay claim first.** The proposal gives a new detector the previous detector’s results. The most revealing test is a stopped car that produced no detection. That car is absent from the replay. The rest of the architecture can stand while this claim changes.

Reviewed [system design](../../design/system-design.md) and [Parts 1](../../design/part-1.md), [2](../../design/part-2.md), [3](../../design/part-3.md) and [4](../../design/part-4.md) after the first round's fixes. S marks the system design and E1–E4 mark Parts 1–4, with line numbers from the version reviewed. The recommendations below are for this design. They do not establish production readiness.

**No blockers · 8 major revisions · 2 editorial items.** The first four changes affect the core architecture and dispatcher decisions. The next four explain how to test and operate the pilot.

## 🟡 Major revisions

### A · Separate detector evaluation from rule replay

[S 109](../../design/system-design.md) · [S 159](../../design/system-design.md) · [S 232](../../design/system-design.md) · [E1 10](../../design/part-1.md) · [E1 93](../../design/part-1.md) · [E4 108](../../design/part-4.md)

Describe what each replay can prove. An existing sequence of detections can test a new dwell rule. A new visual detector needs independently sampled, authorized frames with reference labels or permission to run alongside the existing model on live feeds. Sampling only saved alert clips would hide misses. Keep the pilot decision about MSK tied to the value of downstream replay, recovery and the cost relative to the proposed database fallback.

### B · Define what survives a blind interval

[S 211](../../design/system-design.md) · [S 296](../../design/system-design.md) · [E3 42](../../design/part-3.md) · [E4 83](../../design/part-4.md)

Define an alert as one agency’s record of a hazard episode, supported by observations from one or more cameras. Count one physical stop for evaluation. Each monitoring tenant can own a separate event.

**Try this case.** A dispatcher dismisses a stop, the camera freezes, and a car appears in the same lane after reconnect. If a second view proves continuity, keep the dismissal. Otherwise show the previous decision and ask for review. An indefinite suppression promise risks hiding a new stop.

### C · Separate approval, delivery and agency response

[S 140–142](../../design/system-design.md) · [S 188–208](../../design/system-design.md) · [E3 67](../../design/part-3.md)

An automatic decision can authorize notices while individual destinations remain pending. Define `OPEN` in terms of that decision and display destination status separately from the agency’s response. Before each send, including a delayed first attempt, check the current review, policy and permissions.

**Try this case.** Slack accepts the notice, CAD times out, and the lane changes before email starts. Hold email for fresh approval, reconcile CAD before any retry, and flag the earlier Slack notice for correction under agency policy. A rejection cannot recall an already delivered notice.

### D · State who can see and act on a shared camera

[S 50](../../design/system-design.md) · [S 124–129](../../design/system-design.md) · [S 146](../../design/system-design.md) · [E4 83](../../design/part-4.md) · [E4 103–111](../../design/part-4.md)

The sample DOT grant covers analysis and live viewing. It gives the city no stated right to learn that Pine County has an event. Omit that indicator unless separately authorized. Identify which center can initiate a response for the road and direction. Carry the existing one-center assumption into the two-agency example.

Show a trusted backend between shared topics and people. The tenant key routes records. The authorized `watchAlerts` stream and delivery checks enforce what each recipient can see. Two agencies sharing a camera should still see only their own work by default.

### E · Make the ten-second test reproducible

[S 41–43](../../design/system-design.md) · [E3 25](../../design/part-3.md) · [E3 34–42](../../design/part-3.md) · [E4 108](../../design/part-4.md)

Agree on eligible feeds before sampling. For a live-only grant, specify whether the live view qualifies and how a cleared hazard is scored. Report excluded feeds and keep absent playback on eligible stops as failures. Distinguish a detector miss within the agreed observation window from a late detection, suppressed notice or failed playback.

Part 3 already specifies a joint launch target. To make the calculation explicit, compute the share of independently verified eligible stops that meet **both** deadlines. In a 100-stop example, five late detections and five different late playbacks leave just 90 joint passes even when each stage passes 95 times. Keep the percentiles for troubleshooting. The [critic report](critic_report.md) gives the numbers.

### F · Give each launch decision evidence it can use

[E2 77–82](../../design/part-2.md) · [E3 38–40](../../design/part-3.md)

| Decision | Evidence available then |
| --- | --- |
| Leave silent testing | Independently sampled misses, coverage and lead time. Use a test workstation for evidence timing. |
| Authorize one live group | Time comparable scenarios with and without LENS, using trained operators and the same CAD mode in rehearsal. Apply the agreed workload limit and check the fallback procedure. |
| Expand or pause | Confirm handling time on real comparable calls, include the extra work from unreported stops, and apply the assignment test across all warranted stops. Extend the trial when results are inconclusive. |

### G · Reconcile paging and recovery

[E3 22–28](../../design/part-3.md) · [E3 65](../../design/part-3.md) · [E3 81–87](../../design/part-3.md) · [E2 82](../../design/part-2.md)

Use one paging table. Explicitly include wrong alerts reaching officers and resolve whether a latency breach or failed review submission pages. Distinguish a routine return to a verified camera preset from an incident pause. An automatic recovery should never undo an explicit hold by either lead.

### H · Bound the ordering claim

[S 159](../../design/system-design.md) · [E3 64–65](../../design/part-3.md)

A delayed observation from an old worker can arrive after a newer frame. State how the tracker recognizes stale input and keeps it from extending dwell or restoring coverage. A single ordering rule is enough for the design.

## 🟢 Editorial items

### I · Qualify retention defaults

[E2 53](../../design/part-2.md) · [E4 64–66](../../design/part-4.md) · [E4 111](../../design/part-4.md)

The jurisdiction is still open. Describe a directory default as an example subject to records review. Specify whether the example sets a minimum retention period or a deletion deadline. “Tighten” can mean opposite actions under those two rules. Preserve the existing distinction between holding evidence and granting access.

### J · Shorten the opening and repair navigation

- Cite the demo once in [E1 7–16](../../design/part-1.md) and remove the unsupported prediction about first-year value in [E1 76](../../design/part-1.md). Keep the production assumption and the investigation plan.
- [E2 51](../../design/part-2.md) should expand RMS and identify which outcome those records help verify.
- Direct [E2 80](../../design/part-2.md) to [E3 38](../../design/part-3.md) for assignment. Direct [E3 95](../../design/part-3.md) to the agreed stop conditions and pause authority in [E2 79–82](../../design/part-2.md) once those triggers are named. Split the three destinations promised by [S 250](../../design/system-design.md).
- Give directory opportunities at [E4 121](../../design/part-4.md) their own heading.

## Traceability matrix

The IDs map each of the 34 initial observations to a revision and the independent scope decision. The reviewers raised overlapping issues. Each revision counts once.

| Revision | [Architecture](zoom_out_report.md) | [Comprehension](comprehension_report.md) | [Critics and checks](critic_report.md) | [Scope decision](intermediate_zoom_out_report.md) |
| --- | --- | --- | --- | --- |
| A · Replay | Z1, I1 | C1 | D1, W1 | R1 · Major. C1 blocks the stated evaluation method. The live pilot can still run. |
| B · Alert identity | Z2, I2 | C2 | D3, H1, W2 | R2 |
| C · Delivery | — | C3 | D2 | R4 |
| D · Sharing | Z3, I3 | — | D4 | R3, R14 · Retain one responsible center. |
| E · Evaluation | — | C4, C6 | P1 | R5, R7, R13 · P1 is illustrative only. |
| F · Workload | — | C5 | D5 | R6 |
| G · Operations | — | C7, C8 | D6, W3 | R8, R10 · Routine recovery is a minor clarification. |
| H · Ordering | — | — | P2 | R9 |
| I · Retention | — | — | W4 | R11 |
| J · Editing | — | C9, C10 | H2, H3, H4, W5, W6 | R12 |

## Review boundaries

Seven fresh-context reviewers completed EGM stages 5–8. The comprehension test used only the five design documents. Other reviewers also read the linked README. Stage 8 checked the new reports. There is no detailed implementation plan for stage 9. No reviewer failed.

All 32 local links in the design resolve to existing files and headings. The review checked internal consistency and sizing arithmetic. It did not validate the external CHP demo, C4, SRE, NIST or CJIS references, benchmark a deployed system or assess legal compliance. The source documents and the earlier reports remain unchanged.
