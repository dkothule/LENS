# LENS Detect · Design review

**Keep all three figures left to right.** The two C4 views now share colors and type labels. Figure 2 answers three questions that were previously hard to trace. The core relays the outbox, streams updates to the Console and authorizes playback. The remaining visual issue is how small the labels get when Figure 2 fits the same page as the others.

[See a tested compact version of Figure 2](critic_report.md#figure-2-at-reading-width). It keeps the same 11 nodes and 14 connections. Shorter labels, line breaks and tighter spacing reduced the render from 2,648 to 1,683 pixels wide. The source design remains unchanged.

**0 blockers · 7 major decisions · 3 minor revisions.** The highest priority is deciding which feeds qualify for the ten-second promise and when the right to play a clip ends. S links to system-design.md and P1–P4 link to the four parts.

## Changes since the last review

| Area | Assessment | Current evidence |
| --- | --- | --- |
| Console updates and outbox ownership | Resolved in the diagram. Kafka feeds the core, which serves the Console. | [S 130–148](../../design/system-design.md) |
| Isolation between delivery destinations | Separate worker pools, retries and timeouts address the stalled CAD example. Keep the failure rehearsal. | [S 156](../../design/system-design.md), [P2 71](../../design/part-2.md) |
| Evidence | The stored-clip path is clear. The example grant permits live viewing only, and revocation during playback needs a rule. | [S 136–148](../../design/system-design.md), [P4 108–111](../../design/part-4.md) |
| Rural coverage | The requirement and release policy agree on a target set before launch. The measurement table still says 99% for every camera. | [S 43](../../design/system-design.md), [P3 34](../../design/part-3.md), [P3 95](../../design/part-3.md) |
| Retention | Part 4 now treats the state rule as conditional. “Tighten” still needs a direction. A minimum constrains early deletion and a maximum constrains prolonged storage. | [P4 66](../../design/part-4.md), [P4 111](../../design/part-4.md) |

## Decisions to settle first

### 1. State what dispatch can see and for how long

[S 41–42](../../design/system-design.md) · [S 135–148](../../design/system-design.md) · [S 255–259](../../design/system-design.md) · [P3 35](../../design/part-3.md) · [P4 108–113](../../design/part-4.md)

The example grant permits analysis and live viewing. The diagram shows the path for a permitted recording. State whether live viewing alone qualifies for the ten-second target and how a dispatcher verifies a stop that has already cleared. Decide eligibility before the trial. Count late or absent playback on eligible stops as a failure.

Align [S 11](../../design/system-design.md) and [S 20](../../design/system-design.md) with [P3 35](../../design/part-3.md) by scoping the target to 95% of verified live-lane stops on eligible streams. Keep feeds without permitted, tested playback in shadow until accepted.

Test an issued clip link after the grant expires or is revoked. Define the permitted interval before playback must stop and what the audit records. If the agency permits no delay, check authorization on each media request. A hold preserves the clip without extending viewing rights.

### 2. Separate the alert decision, individual sends and agency response

[S 203–228](../../design/system-design.md) · [P3 67–68](../../design/part-3.md)

Define `OPEN` as automatic authorization. A dispatcher needs to see the separate results of delivery and agency action. Keep the current diagram direction and explain these distinctions in the caption.

**Rehearsal.** Slack succeeds, CAD times out, then the lane changes before email starts. Hold email for fresh approval, reconcile the CAD write before retrying and flag the sent notice for correction. Recheck approval, policy, grants and route status on the first delayed attempt as well as retries. If the hazard clears before the agency records a response, specify who closes the remaining task and what the next shift sees.

### 3. Define an alert across cameras and gaps

[S 174](../../design/system-design.md) · [S 226](../../design/system-design.md) · [S 309](../../design/system-design.md) · [P3 42](../../design/part-3.md)

Use one tenant’s record of a hazard episode, supported by one or more observations. A previously dismissed car could leave during an outage. If another camera proves continuity, the dismissal can stand. Otherwise show the earlier decision and return the uncertain case to review.

A camera key groups messages. If an old worker reports late, that observation must neither extend the live dwell time nor reset the freshness clock. Test a tracker restart during a stop and confirm it produces one alert.

Resolve the edge wording too. [S 64](../../design/system-design.md) says edge sites send observations. Figure 2 at [S 127–130](../../design/system-design.md) gives that job to the tracker. If edge sites host camera workers alone, say they send detections and upload authorized clips. A late upload can add evidence without restarting dwell.

### 4. Separate detector evaluation from detection replay

[S 107](../../design/system-design.md) · [S 174](../../design/system-design.md) · [S 247](../../design/system-design.md) · [P1 10](../../design/part-1.md) · [P1 93](../../design/part-1.md)

Replay stored detections to compare tracking or dwell rules. A replacement visual detector needs image inputs. Use approved, independently sampled frames with labels or a permitted live shadow run. Include windows where the old detector emitted nothing. Then judge the broker’s value against recovery and downstream replay.

### 5. Apply the sharing rules to agency activity

[S 50](../../design/system-design.md) · [P4 83](../../design/part-4.md) · [P4 103–110](../../design/part-4.md)

If the city and county both have access to the DOT camera, neither automatically gains access to the other’s queue. Omit “also seen by Pine County” without both an authorized activity grant and an event match. Carry the existing one-center-per-road-and-direction rule into the example. State which trusted services consume shared topics and where recipient access is checked.

### 6. Distinguish fresh analysis from active alerting

[S 43](../../design/system-design.md) · [S 273](../../design/system-design.md) · [P3 22–35](../../design/part-3.md) · [P3 65–71](../../design/part-3.md) · [P3 81–95](../../design/part-3.md)

A camera can deliver fresh frames while the tracker stalls or the feed is deliberately silent. Show whether the road is actively monitored and which stage last made progress. Apply the agreed rural exception consistently.

Use one paging table for immediate signals such as stale analysis, failed reviews and playback checks. Use independently verified onset times and misses for retrospective scoring. Specify that a verified return to a camera preset cannot release a supervisor’s incident hold.

### 7. Measure workload at the point it becomes observable

[P2 77–80](../../design/part-2.md) · [P3 38–40](../../design/part-3.md)

Silent testing does not measure the cost of opening LENS, reviewing an alert and entering the outcome. Use timed, matched rehearsal cases with and without LENS for the initial decision. Check real handling times during the first live group and require the assignment and workload targets for expansion. Point [P2 80](../../design/part-2.md) directly to [P3 38](../../design/part-3.md). Name the pause triggers at [S 283](../../design/system-design.md) so the safety-stop link in [P3 95](../../design/part-3.md) answers the question.

## Three smaller revisions

- **Figure 2.** Use the compact example to retain the current orientation. Clarify which components share a deployment. [S 148](../../design/system-design.md) says everything else is one service while the figure shows a distinct web app. Name the browser client, the core and its modules explicitly.
- **Retention.** Use a concrete example in [P4 66](../../design/part-4.md). For a records-approved minimum, a local rule cannot shorten the period. Keep the existing hold and access distinction.
- **Wording.** Keep the alternative domains illustrative. Remove repeated setup and label unmeasured trust, cost and timing claims as assumptions. The sizing section already identifies its estimates.

## Traceability matrix

| Priority | Action | [Architecture](zoom_out_report.md) | [Comprehension](comprehension_report.md) | [Critics](critic_report.md) | [Scope](intermediate_zoom_out_report.md) |
| --- | --- | --- | --- | --- | --- |
| 🟡 Major | 1 · Evidence | Z3, I2 | C3 | D3, W1 | R4 |
| 🟡 Major | 2 · Dispatch state | — | C6 | D4, H1, W3 | R5 |
| 🟡 Major | 3 · Identity and continuity | — | C2 | D2, D5, H3, W3 | R2, R9 |
| 🟡 Major | 4 · Evaluation inputs | Z1, I1 | C1 | D1, H2, W2 | R1 |
| 🟡 Major | 5 · Agency boundaries | Z2 | — | D6, W5 | R3 |
| 🟡 Major | 6 · Coverage and recovery | I3 | C4, C5 | D7, H4, W4 | R6, R7 |
| 🟡 Major | 7 · Pilot decisions | — | — | L2, H5 | R7 |
| 🟢 Nit | Figure 2 | — | — | L1 | R8 |
| 🟢 Nit | Retention | — | — | L3 | R8 |
| 🟢 Nit | Wording | Z4 | — | W6, W7 | R8 |

D1 blocks the proposed detector test using previous results alone. It does not block the live architecture. Several reviewers raised the same issues. The table counts each action once.

## Review scope

Seven independent reviewers completed EGM stages 5–8 on the working tree based on `65eb7d8`, including local changes to the system design and Parts 3 and 4. File checksums stayed unchanged through review. The comprehension reviewer read only the design. Architecture reviewers also checked the project overview. There is no detailed implementation plan for stage 9.

All three source diagrams rendered with Mermaid CLI. All 32 local references resolved. External references, deployed performance, vendor behavior and legal requirements were outside this review.
