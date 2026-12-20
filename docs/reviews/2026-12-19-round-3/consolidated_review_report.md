# LENS Detect · Review of the revised design

**Start with Figure 2.** The new diagram shows where clips are stored and where review decisions go. A reader still cannot trace a stop from an alert to the first playable frame on an authorized workstation. That is the path the ten-second target measures.

Reviewed `65eb7d8` against the version from the previous round. Line numbers refer to the version reviewed. S links to [system-design.md](../../design/system-design.md) and P1–P4 link to the four parts. The comparison uses the prior report’s IDs A–J. Newly identified issues may have existed in the earlier version.

**0 blockers · 8 major revisions · 3 minor revisions.** The table at the end groups this round’s observations by decision. The counts are not directly comparable to the prior round because related issues have been regrouped.

## What to change in the new diagrams

### 1. Finish the playback path

[S 116–138](../../design/system-design.md) · [S 147–159](../../design/system-design.md) · [S 187–189](../../design/system-design.md) · [P3 50–52](../../design/part-3.md) · [P3 103](../../design/part-3.md) · [P4 108–111](../../design/part-4.md)

Figure 2 draws `lens.alerts` straight to the web app, although the text gives the Console `watchAlerts` and `getEvidence`. Show a trusted consumer inside the core, the authorized update to the Console and the evidence request. Label where the web app is served. The drawing currently leaves the boundary ambiguous. It does not establish that a browser actually has broker access.

Describe how the worker selects the relevant camera and time window, how the core knows the first segment is ready, and what dispatch sees if the buffer disappears on failover. Tracking state can survive a worker loss while recent footage disappears. For the live-only grant in Part 4, state whether the permitted live view qualifies and what happens if the hazard has cleared.

**One test worth adding.** Assume a three-second clip encoded at 2 Mb/s and a 1 Mb/s uplink. The clip contains 6 megabits. If upload starts at second five and playback waits for the full file, the earliest start is second eleven before other delays. This example tests one delivery strategy. An authorized first segment or live stream may play sooner. Set feed eligibility before sampling and count unavailable playback on eligible stops as failures.

### 2. Explain how the core keeps delivery failures contained

[S 40](../../design/system-design.md) · [S 155](../../design/system-design.md) · [S 175](../../design/system-design.md) · [S 202–216](../../design/system-design.md) · [P1 26](../../design/part-1.md) · [P3 67](../../design/part-3.md)

Separate consumer groups let Slack advance independently of CAD. The connectors now share the core service. Say what bounds CAD’s use of the shared worker pool or connections. Rehearse a CAD timeout while a dispatcher submits a review and Slack receives a notice.

Use `OPEN` for automatic authorization. Show delivery results per destination and keep the agency’s response separate. If Slack succeeds, CAD times out and the lane changes before email starts, hold email for fresh approval, reconcile the CAD attempt and identify the sent notice for correction. Check the current grant and approval on the first attempt as well as on retries.

### 3. Make Figure 2 readable at document width

[S 97–102](../../design/system-design.md) · [S 109–147](../../design/system-design.md)

All three diagrams rendered locally. Figure 2 spans about 2,490 units. At a width of 900 pixels its 16 px labels scale to roughly 6 px. Shorten node text, move library names to the component table, and darken the gray and light blue behind white labels. Keep the new context diagram’s separation of users, LENS and agency CAD.

## What changed since the previous round

The revised [context view](../../design/system-design.md) now treats LENS as one system, names the supervisor and shows dispatchers acting in CAD. [Part 1](../../design/part-1.md) and [Figure 2's component table](../../design/system-design.md) agree that connectors run in the core. Parts 2–4 mainly changed headings, attribution and cross-references. All 32 local links resolve, including the renamed files.

I compared the ten items in the [previous review](../2026-12-19-round-2/consolidated_review_report.md) with the current text. **All ten still have an open question.** The previous report predates the renamed part files. The links here point to the renamed parts.

| Prior item | Current evidence | What would close it |
| --- | --- | --- |
| A · Replay | [S 107](../../design/system-design.md), [S 173](../../design/system-design.md), [S 246](../../design/system-design.md), [P1 93](../../design/part-1.md) | Test a new detector on permitted, independently sampled footage or live shadow feeds. Reassess Kafka based on tracking and rule replay alone. |
| B · Alert identity | [S 225](../../design/system-design.md), [S 308](../../design/system-design.md), [P4 83](../../design/part-4.md) | Define an alert as one tenant’s hazard episode across views. If a car may have changed during a gap, show the dismissal and request review again. |
| C · Delivery | [S 202–216](../../design/system-design.md), [P3 67](../../design/part-3.md) | Separate approval from delivery results and cover a delayed first send as well as a retry. |
| D · Sharing | [S 133](../../design/system-design.md), [S 159](../../design/system-design.md), [P4 83](../../design/part-4.md), [P4 108–110](../../design/part-4.md) | Show authorized Console reads and require explicit permission to disclose another agency’s activity. |
| E · Evaluation | [S 41–42](../../design/system-design.md), [P3 35–42](../../design/part-3.md), [P4 108](../../design/part-4.md) | Decide whether live-only playback qualifies. Distinguish an undetected stop within the observation window from late detection, missing playback and withheld notification. |
| F · Workload | [P2 77–80](../../design/part-2.md), [P3 40](../../design/part-3.md) | Time matched tasks with and without LENS in rehearsal. Validate real handling time on the first live group before expansion. |
| G · Operations | [P3 22–28](../../design/part-3.md), [P3 65](../../design/part-3.md), [P3 81–87](../../design/part-3.md), [P2 82](../../design/part-2.md) | Use one paging policy and distinguish routine recovery from a formal pause. |
| H · Ordering | [S 173](../../design/system-design.md), [P3 64–65](../../design/part-3.md) | Prevent late frames from an old worker from extending live dwell or restoring coverage. Test a restart during a dismissed stop. |
| I · Retention | [P2 53](../../design/part-2.md), [P4 66](../../design/part-4.md) | Make the example conditional on the jurisdiction. Say whether the rule sets a minimum or a maximum. |
| J · Editing | [P1 12–16](../../design/part-1.md), [P1 76](../../design/part-1.md), [P2 51](../../design/part-2.md), [P2 80](../../design/part-2.md), [P3 95](../../design/part-3.md), [S 262](../../design/system-design.md), [P4 121](../../design/part-4.md) | Trim repeated claims, expand RMS, link directly to decisions and separate directory opportunities from CAD callbacks. |

## Additional checks for the pilot

**Coverage and recovery.** [S 43](../../design/system-design.md) and [P3 34](../../design/part-3.md) say 99% for each camera. [P3 95](../../design/part-3.md) sets a lower rural target without saying which decision it changes. A rural camera at 98.5% could pass one reading and fail another. State the launch threshold by feed class before testing. Count all outages for the agency’s coverage measure, track LENS-caused losses separately for release decisions, and say how a fresh but obstructed image counts. Specify whether a return to a calibrated preset can resume automatically when no incident hold exists. Give formal pauses precedence. Align [P3 81](../../design/part-3.md) with the service table and Sev 1 incidents.

**Capacity.** At the proposed load, four surviving workers each average 25 streams, 375 decoded frames/s and 60 inference inputs/s. [P3 105–113](../../design/part-3.md) already acknowledges decode limits and lost coverage during a zone outage. Test decoding, inference, buffering and reconnects together with a worker down. The arithmetic alone cannot establish recovery performance.

**Retention.** [P4 66](../../design/part-4.md) reads as a universal rule even though [P2 53](../../design/part-2.md) leaves the state open. Make the consequence concrete. For example, if records staff confirm a minimum period, a local override cannot permit earlier deletion. Keep the distinct rule that a hold does not extend viewing rights.

## Traceability matrix

| Priority | Revision | [Architecture](zoom_out_report.md) | [Comprehension](comprehension_report.md) | [Critics and checks](critic_report.md) | [Scope](intermediate_zoom_out_report.md) |
| --- | --- | --- | --- | --- | --- |
| 🟡 Major | Authorized playback and target eligibility | Z4, I2 | — | D1, H1, W1 | R1 |
| 🟡 Major | Detector evaluation and replay | Z1, I1 | C1 | D2, H2, W2 | R2 |
| 🟡 Major | Alert identity and continuity | Z3, I3 | C2 | D3, H4, W3, L3 | R3 |
| 🟡 Major | Tenant access and shared activity | Z3, I4 | — | D5, H1 | R4 |
| 🟡 Major | Delivery authorization and isolation | — | C3 | D6, H3, L2 | R5 |
| 🟡 Major | Workload before and after launch | Z2 | — | — | R6 |
| 🟡 Major | Coverage, paging and recovery | — | C4, C5 | W6 | R6 |
| 🟡 Major | Retention override semantics | — | — | W5 | R7 |
| 🟢 Nit | Mixed-load validation | — | — | D4 | R8 |
| 🟢 Nit | Repetition, unsupported claims and decision links | — | C6 | W4, H5, W7 | R8 |
| 🟢 Nit | Figure readability | — | — | L1 | R8 |

**Review limits.** Seven fresh-context reviewers completed EGM stages 5–8. The initial and final architecture reviewers used the repository overview for alignment. The comprehension test used only the five files. I compared the current files with the earlier revision separately. All reviewers completed their assigned reads. The design has no detailed implementation plan for stage 9. This review checks internal consistency and local rendering. It does not validate external links, legal requirements, production capacity or actual camera performance. The earlier reports and design files were left unchanged.
