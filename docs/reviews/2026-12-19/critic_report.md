# EGM Stage 7 · Critic Review (single pass)

**Target:** `design_draft.md`, FeatureRange 1..End
**GoldfishContext:** `README.md`, `part-1.md` to `part-4.md` (`appendix/` out of scope)
**Reviewers (dispatched directly, in parallel):**
- `egm-design` against feature-spec-standard.
- `egm-structural` against feature-spec-standard.
- `egm-style`, with no standard.

**Verdicts:**
- Design: 0 Blockers, 7 Major, 19 Nits.
- Structural: pass with revisions, 0 Blockers, 10 Major, 20 Nits.
- Style: 0 Blockers, 13 Major, 8 Nits.

All three critics confirm that the design meets the feature-spec standard and that the numbers reconcile: 140 cameras, 248 Mb/s, 1,500 frames/s, 240 inputs/s, the 5/7/10 s budget, 99% coverage and the 403-minute budget. The names agree for GovCloud, the three topics and the three domains, and every link between the six files that the structural critic checked resolves.

Findings raised by more than one critic are merged below. Each is tagged with its source: D = design, S = structural, Y = style.

---

## Major

1. **The architecture's stance disagrees between files** (D-M1, Y-M6).
   - part-1.md: "I am joining a system that already runs in production … not redesign it".
   - design_draft.md: "Proposed design", §8 "Kafka from day one", §12 "What gets built".
   - Part 1 §4: "build on Kafka from the start".
   - **Fix:** add one framing sentence to the design ("target architecture; Part 1 covers moving the running system toward it") and relabel the §12 column.
2. **The GPU worker count doesn't support the Multi-AZ claim** (D-M2, S-N13, Y-M9).
   - design §10: "Five GPU workers carry that with one spare".
   - §5: "Multi-AZ".
   - part-3.md: "Four per zone tolerate loss of either zone".
   - **Fix:** state the plan in both files. For example, a 5-worker pilot where zone loss is an accepted, paged coverage outage and the system scales to 8 later. Or adopt 8.
3. **The telemetry ID rule contradicts per-camera monitoring** (D-M3, Y-M8).
   - design §9: "No … IDs in logs or metric labels".
   - part-4.md: "A tenant label … never camera or event IDs".
   - These conflict with per-camera frame age (§3, §11) and per-camera drift tracking (Part 3).
   - **Fix:** one rule in both files. Tenant and opaque source IDs are allowed as labels. Event IDs go only in traces and access-controlled logs. External IDs, CAD numbers, caller details and footage never appear.
4. **No component clearly owns feed freshness** (D-M4).
   - Part 1 §3 says to "separate feed health from detection". The design table puts frame-age reporting inside the detector worker.
   - `lens.detections` is silent on a quiet road and on a dead worker alike.
   - **Fix:** one sentence naming a per-camera heartbeat (the last analyzed frame time, sent even when nothing is detected) and the monitor that marks a camera as lost coverage. This is the mechanism behind the headline goal, not a new safeguard.
5. **Figure 3 lifecycle has gaps** (D-M5, S-N17, Y-N17).
   - There is no OPEN → REJECTED and no OPEN → PENDING_REVIEW on material change.
   - There is no PENDING_REVIEW → RESOLVED, and there are no terminal markers.
   - OPEN is undefined, and the edge labels don't use the mode names `selective` and `review_all`.
   - **Fix:** rename OPEN (for example AUTO_NOTIFIED), add the three transitions, and label the edges with the mode names.
6. **Component names drift across Figure 1, Figure 2, the §6 table and Part 1** (S-M3, Y-M1, D-N13).
   - Part 1 says "Five components". Figure 1 has seven boxes, and the table and Part 1 list different sets of five.
   - Reports and feed health have no rows.
   - **Fix:** use one list of names everywhere, and label Reports and the sensor portal as supporting or external.
7. **Part 3 "Which failures take priority?" shows no priority** (D-M6, S-M5).
   - The nine rows are unranked, and their order doesn't match the summary's five.
   - "Lost CAD reply" is hidden inside "Delivery failure".
   - Design §10 uses a third set of names.
   - **Fix:** rank the rows, put the five headline failures first under the summary's names, and use the same names in §10.
8. **Part 4 "How does sharing work?" never shows a grant** (D-M7).
   - The steps describe a process, but not what a grant references: grantor, grantee, resource names or a named source group (since wildcards are rejected), permissions, expiry and signers.
   - **Fix:** add one short grant example row.
9. **Part 3's three-layer framing doesn't structure its measurement section** (S-M6).
   - The summary promises service SLOs, model quality and outcomes. The table mixes them, and "Miss rate" sits apart.
   - **Fix:** add a Layer column or subheadings.
10. **§6 Architecture is hard to scan** (S-M2; also flagged in Stages 5 and 6).
    - It has two figures and four tables with no `###` subheadings.
    - The topic table is separated from Figure 2 by the domain-pack table.
    - **Fix:** add the subheadings Context, Alert pipeline and Domain packs, move the topic table up, and put the domain packs last.
11. **The design never links to Part 1, and one §10 link stands in for three targets** (S-M4).
    - **Fix:** in §10, link separately to the sizing, failure and error-budget anchors in Part 3. In §6, link to Part 1.
12. **The README round-3 counts don't add up** (S-M7, Y-M5, D-N16).
    - The row says "Three of the ten fixed, seven partial, eight still open". 3 + 7 already makes 10, so the eight are unexplained.
    - **Fix:** state where the eight come from. Y also suggests one clause explaining what the Elephant-Goldfish Model is.
13. **The glossary's FIPS definition is wrong for §9** (S-M8, D-N8).
    - **Fix:** split the entry into "FIPS codes" (jurisdictions) and "FIPS 140" (validated cryptography).
14. **"Alert" and "event" are used for the same thing without being defined** (Y-M2).
    - `lens.alerts` is keyed by "Event", the component is called the "Event core", and Part 4 uses `events/e42`.
    - "CAD alert" and "CAD incident" add a third and fourth noun.
    - **Fix:** add a glossary row and use "alert" throughout the prose.
15. **"Verified" has several meanings, one of them in the first paragraph** (Y-M3).
    - §1 says "puts a verified alert in front of a dispatcher", but the dispatcher is the one who verifies.
    - **Fix:** "shows a dispatcher the location and playable video within ten seconds".
16. **A §8 rationale is stated as observed fact** (Y-M7).
    - The text says "'Confirmed' was read as 'help is coming.'", but it came from review, not from the field.
    - **Fix:** "Review found that 'Confirmed' can be read as …".
17. **The Kafka key is described differently in different places** (S-M10, Y-M8, D-N1).
    - **Fix:** use "tenant + camera" and "tenant + event" as the keys. D adds one clause: detections are produced once per source, and the core creates one event per granted tenant.
18. **Part 4 has a dangling reference and a mislabeled table** (S-M1, Y-M10, D-N6).
    - "(see D)" points to nothing.
    - The "External camera ID" column holds an events row.
19. **Part 2's "better assignment outcomes" link goes to the wrong place** (S-M9, D-N10).
    - **Fix:** point it at `part-3.md#1-what-reliability-and-performance-metrics-would-you-establish-to-understand-the-health-of-the-system`.
20. **Part 1 §4 contradicts itself on adapters** (Y-M11, S-N5, D-N2).
    - It names `IngestAdapter` and `DispatchAdapter`, then defers interfaces until the third case.
21. **Part 3 has a confusing hook and dense measurement cells** (Y-M12, D-N15).
    - "We lost three seconds" is ambiguous.
    - The Assignment row and the Miss rate paragraph are the densest prose in the documents.
22. **Some cells are too long and over-prescriptive** (Y-M13, S-N8).
    - The Part 2 "Go live" cell holds about 8–10 criteria.
    - Part 4 includes the regex, action-ID scoping and offline-lease rules.
    - **Fix:** turn the Go live criteria into bullets, and move the implementation rules to the appendix.

## Nits (deduplicated)

- **Part 1 §1 "dependencies" is only partly answered.** The column "Responsibility and dependency" lists few dependencies. Rename it or link design §5. (D-N3, S-N3)
- **Part 1 §3 frameworks table** is off-topic. Cut it to one line. (S-N6)
- **Part 1 repeats the CHP / "same team" framing** twice in its first lines, and design §1 repeats "too few people to watch them". (S-N1, S-N2, Y-M4, Y-N21, D-N7)
- **Inconsistent formatting across parts:** heading numbering, bolding, row links, and assumption labels ("Working", "Pilot", plain). (S-N4)
- **Part 2 hides two sub-parts** under "Where is deployment risk highest?". Add `###` subheadings for the customer sessions and the rehearsals. (S-N7)
- **Two names for one role and one step.** "Run silently" vs "shadow mode", and "dispatch", "shift" or plain "supervisor". (S-N9, Y-N14, D-N9)
- **Part 2's "K" for risk** is cryptic. Spell out the column values. (S-N10)
- **The two latency tables use different styles.** The design table is cumulative, Part 3's is incremental. Use one or label them. (S-N11)
- **"Safety stops" is undefined.** The link points to §12, which uses "pause". (S-N12, Y-N20, D-N10)
- **Forward reference in Part 4** to the CAD mapping. The placeholders also drift (`<env>` vs `<environment>`). (S-N14, S-N16)
- **A and B are undefined** in Part 2 and Part 4. Write "the next-shift dispatcher". (S-N15, Y-N16)
- **README navigation.** No Glossary row, the heading is itself a link, the risk table repeats design §13, and there is no "back to index" link. (S-N18)
- **Glossary gaps.** Missing EHS, gRPC, Kafka, the AWS service names, tenant, onset, camera group and material change. (S-N19, Y-N20)
- **Mixed curly and straight quotes.** (S-N20)
- **Role and false-alert vocabulary varies.** "dispatcher" vs "operator", "false alarm" vs "false interruption", and "Console" vs "console". The "30 operators" figure has no source. (Y-N15)
- **§8 "Revisit if" cells.** The Kafka trigger is a governance rule, and the two "Never" entries read as dogmatic. (Y-N18, D-N5)
- **§3 "CJIS-compliant hosting"** is uncalibrated while §14 still asks about the agreement. (Y-N19)
- **§8 flat-ID rationale is a non-sequitur.** Incident 42 is a CAD-mapping issue. Use Part 4's actual reasons. (D-N4)
- **The 99% coverage scope is unclear.** It doesn't separate LENS-caused from source-caused loss, or set the rural target. (D-N11)
- **Costs are named but never estimated.** Add one order-of-magnitude line or drop "costs". (D-N12)
- **§6 says "cameras the agency does not own"**, but cities and sheriffs own cameras too. Write "often does not own". (D-N17)
- **No urgent-hazard latency clause in §3.** A reader will ask about wrong-way drivers. (D-N18)
- **Worker count sized from inference only**, though Part 3 says decode is often heavier. Add one sentence on NVDEC. (D-N19)

## Question coverage (design critic, heading by heading)

- **Part 1:** all four parts answered. Dependencies are weak (N), and §4 has the stance issue (Major 1).
- **Part 2:** all four parts answered. The Go live cell is dense.
- **Part 3:** five of six answered. "Which failures take priority?" is partial (Major 7), and the sizing conclusion is ambiguous (Major 2).
- **Part 4:** two of three fully answered. "How does sharing work?" is partial (Major 8).

## Not verified

The reviewers did not check links into `appendix/`. Afterward, the main context confirmed that the anchors `#accepted-safeguards` and `#api-contracts` exist in `appendix/design-details.md`, and that `appendix/ai-review/README.md` exists. `appendix/` is untracked in git, so these links break unless it is committed with the rest.
