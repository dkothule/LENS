# EGM Consolidated Review Report · LENS Detect design

**Date:** 2026-12-19
**File names:** the design was reviewed as `design_draft.md`, which is now [`docs/design/system-design.md`](../../design/system-design.md). Paths such as `appendix/ai-review/` also predate the move to this folder. These reports keep the names as reviewed.
**Mode:** Consolidated (uninterrupted), Stages 5 → 6 → 7 → 8
**Stage 9:** not run. `design_draft.md` has no Implementation Plan section, so DetailedRange is N/A.
**TargetFile:** `design_draft.md`
**GoldfishContext:** `README.md`, `part-1.md`, `part-2.md`, `part-3.md`, `part-4.md`
**Out of scope (owner's instruction):**
- `appendix/`, including earlier review rounds;
- external URLs;
- no target files were edited.

**Brief given to every reviewer:**
1. Does each part answer every question in its `##` headings?
2. Is the design clear, quick to read and consistent with the parts (numbers, names, GovCloud, the three topics, the three domains)?
3. What is confusing, contradictory, over-prescriptive or too long?
4. Propose no new edge-case safeguards unless a real gap exists.

**Stage reports:**
- [`zoom_out_report.md`](zoom_out_report.md) (Stage 5: zoom-out and inventive catalyst)
- [`comprehension_report.md`](comprehension_report.md) (Stage 6)
- [`critic_report.md`](critic_report.md) (Stage 7: design, structural and style)
- [`intermediate_zoom_out_report.md`](intermediate_zoom_out_report.md) (Stage 8: scope audit of the Stage 6 and 7 recommendations)

**Failed reviewers:** none. All 7 reviewers ran.

**Citations:** the main context checked every Blocker and Major below against the target with grep before writing it in.

---

## Summary

**No Blockers.** Every reviewer found the documents sound and, in Stage 6's words, "the right length". They agree on the following:
- **Numbers reconcile across all files:** 140 cameras (100 streaming, 40 snapshot), 248 Mb/s, 1,500 decoded frames/s, 240 inference inputs/s, the 5 / 7 / 10 s budget, 99% coverage, and an error budget of about 403 minutes per 28 days.
- **Names are consistent:** AWS GovCloud (EKS, MSK, RDS, S3), the three topics `lens.detections`, `lens.alerts` and `lens.delivery`, and the three domains traffic, manufacturing and construction.
- **Question coverage:** each `##` question has a direct answer. Two answers are partial: Part 3's "Which failures take priority?" and Part 4's "How does sharing work?".

What remains is a set of contradictions between files and in the diagrams that a careful reader will find. Stage 8 filtered the long lists from Stages 6 and 7 down to the fixes a reader would actually notice. Applying them leaves `design_draft.md` about the same length.

---

## 🟡 Major (fix first, in priority order)

1. **Stance: new build or target for a running system?**
   - **Where:**
     - `design_draft.md` header: "Proposed design".
     - §8: "Kafka from day one".
     - §12 column: "What gets built".
     - `part-1.md` intro: "I am joining a system that already runs in production, so my first job is to learn it, not redesign it".
     - `part-1.md` §4: "I would build on Kafka from the start".
   - **Fix:**
     - Add one sentence under the design header: the target architecture inferred from the overview, which Part 1 approaches step by step after checking it against the running system.
     - Relabel the §12 column.
     - Replace "from day one" and "from the start" with "as the backbone".
   - Raised by all four critics who saw both files. It is the most likely question.

2. **GPU sizing doesn't support the Multi-AZ claim.**
   - **Where:**
     - `design_draft.md` §10: "Five GPU workers carry that with one spare".
     - §5: "Multi-AZ".
     - `part-3.md` "How would I size the deployment?": "Four per zone tolerate loss of either zone."
   - **Problem:** two sizings are on offer, and neither is chosen. Five workers split across two zones cannot carry the load after a zone is lost. The README says capacity was "resolved", but the documents don't show the decision.
   - **Fix:** use one sentence in both files: "Four GPU workers carry the load and a fifth covers one failure. In the pilot, losing a zone is a paged coverage loss while capacity is replaced in the other zone." Delete "four per zone".

3. **Figure 3 lifecycle doesn't match the text.**
   - **Where:** `design_draft.md` §7 Figure 3. OPEN leads only to CONFIRMED or RESOLVED.
   - **Problem:** in `selective` mode, an auto-notified false alarm can't be rejected. A material change to it also has no path back to review. Yet the text says "If the lane or risk changes before a notice is sent, the notice waits for fresh approval."
   - **Fix:**
     - Rename OPEN (for example to AUTO_NOTIFIED).
     - Add OPEN → REJECTED and OPEN → PENDING_REVIEW (Material change).
     - Label the DETECTED edges `selective` and `review_all`.
     - Don't add a "Response unknown" state. That would undo the §8 decision to keep review separate from response.

4. **The figures and component names drift.**
   - **Where:**
     - Figure 1 has 7 boxes.
     - The §6 table lists 5 components.
     - `part-1.md` "Five components" lists a different 5.
     - Figure 2 has no path from the Console back to the core, while Figure 1 has `CORE <--> CON`.
   - **Fix:**
     - Merge Figure 1's Ingest and Inference boxes into "Camera workers".
     - Use the §6 table's five names in Part 1.
     - Say "Delivery connectors" everywhere.
     - Add `CON -->|review| CORE` to Figure 2.

5. **Telemetry ID rule against per-camera monitoring.**
   - **Where:**
     - `design_draft.md` §9: "No footage, caller details or IDs in logs or metric labels".
     - `part-4.md` Telemetry row: "A tenant label on metrics and logs, never camera or event IDs".
     - These conflict with per-camera frame age (§3, §11) and per-camera drift tracking (Part 3).
   - **Problem:** as written, the headline coverage metric can't be emitted. §9 also bans the tenant label that Part 4 requires.
   - **Fix:** one rule in both files: "labels carry tenant and opaque camera IDs; no event IDs, CAD numbers, caller details or footage."

6. **The Kafka key and quota claims are inconsistent and partly inaccurate.**
   - **Where:**
     - `design_draft.md` §6 topic keys: "Camera" and "Event".
     - §9: "The agency ID scopes … Kafka keys".
     - `part-4.md`: "The tenant is part of every message key, so consumers can filter and quotas can be set per tenant".
   - **Problem:** Kafka quotas apply per client principal or client ID, not per message key.
   - **Fix:**
     - Change the keys to "tenant + camera" and "tenant + alert".
     - Delete "and quotas can be set per tenant".

7. **The scope of CAD writes reads as contradictory.**
   - **Where:**
     - §8 row 1 rejects "LENS opens incidents in CAD".
     - §7 Bidirectional "creates a CAD alert only if the vendor prevents a second response".
     - §3 Delivery "Send approved alerts to CAD" is unqualified.
   - **Fix:** word edits only.
     - §3: "to CAD where the installed release supports it".
     - §8 rejected alternative: "LENS creates CAD incidents or alerts by default".
     - Tag the Bidirectional row as the §8 revisit case.

8. **Part 3's "Which failures take priority?" has no priority order (question coverage).**
   - **Where:** `part-3.md` "Which failures take priority?". The nine rows are unranked, and their order doesn't match the five failures in "My answer". "Lost CAD reply" is hidden in "Delivery failure". Design §10 uses a third set of names.
   - **Fix:**
     - List the five headline failures first and add "ranked by dispatch impact".
     - Name a "Lost CAD reply" row.
     - Use the same names in §10.

9. **Part 4's "How does sharing work?" never shows a grant (question coverage).**
   - **Where:** `part-4.md` "How does sharing work?", steps 1–4. It describes the process but not what a grant names.
   - **Fix:** add one inline example in step 1: grantor `t104`, grantee `t306`, source `lens/prod/v1/tenants/t104/sources/s8f3k`, permissions analyze and view-live, and an expiry. Don't add a new table.

10. **Design wording a reader will trip on.**
    - **Where:** all are in `design_draft.md`.
      - §1 repeats "too few people to watch them" in consecutive sentences.
      - §1 says "puts a verified alert in front of a dispatcher". The dispatcher is the one who verifies.
      - §15 glossary "ORI, FIPS" defines jurisdiction codes, but §9 uses "FIPS-validated encryption", which is FIPS 140. ORI is never used.
      - §8 states "'Confirmed' was read as 'help is coming.'" as an observed fact.
      - §8 and §9 say "agency ID" while §6 and Part 4 say tenant ID.
    - **Fix:**
      - Remove the duplicate phrase.
      - Say "shows a dispatcher the location and playable video".
      - Delete the glossary row and write "FIPS 140-validated encryption".
      - Write "Review found that 'Confirmed' can be read as …".
      - Write "tenant ID (one per agency)".

11. **README round-3 counts don't add up.**
    - **Where:** `README.md` "How I used AI review", round 3: "Three of the ten fixed, seven partial, eight still open".
    - **Problem:** 3 + 7 = 10, so "eight still open" is unexplained. This is on the first page a reader sees.
    - **Fix:** say where the eight come from, for example seven partial plus one new finding.

12. **Packaging: `appendix/` is untracked.**
    - **Where:** links in the design §6 "detailed design", the README, `part-2.md` "vendor safeguards" and `part-4.md` "incident callback". git shows `appendix/` as untracked.
    - **Status:** the main context confirmed the anchors `#accepted-safeguards` and `#api-contracts` exist.
    - **Problem:** several recommended cuts are safe only because the appendix holds that detail.
    - **Fix:** commit `appendix/` with the rest, or remove the links into it.

## 🟢 Nit (cheap or shortening, recommended)

**`design_draft.md`**
- **§8 "Kafka from day one" row.** The "Why" doesn't explain why a topic sits between worker and tracker, and "Revisit if: A topic appears without a consumer" is not a revisit trigger. Use: "stateless GPU workers batch across cameras and restart without losing track state; detections replay for evaluation". Give it a real reversal condition.
- **§8 "Flat agency IDs" row.** The reason given (incident 42) is a CAD-mapping issue. Use Part 4's reasons: cities span counties, agencies merge and split, and a hierarchy implies access.
- **§6.** Move the topic table next to Figure 2 and put the domain-pack table last. Drop "framework" from "tracker framework" and add "only the traffic pack exists today". Spell out EHS. Write "cameras the agency often does not own".
- **§6 Camera workers row.** Add "report frame age on every sampled frame, even with no detections". This states the freshness mechanism. It is not a new safeguard.
- **Glossary.** Add one row: "Alert: one hazard on one camera, revised as facts change. Resource names call it an event."
- **§12.** Delete "LangGraph".
- **§3 Security.** Write "CJIS hosting pending the state's agreement (§14)".
- **§5 CAD row.** Write "CAD integration fails". As written, it reads as a CAD outage.
- **Camera group.** Define it once.
- **Latency tables.** Label the design table "cumulative" and the Part 3 table "per stage".

**`part-1.md`**
- Rename "System boundaries" to "System boundaries and dependencies". Dependencies are otherwise only in a column header.
- Cut the frameworks table to one line. It does not answer "preserve, change, simplify".
- Delete `IngestAdapter` and `DispatchAdapter`, which contradict "extract … after the third case".
- Remove the second CHP / "same team" paragraph.

**`part-2.md`**
- Point "better assignment outcomes" at `part-3.md#1-what-reliability-and-performance-metrics-would-you-establish-to-understand-the-health-of-the-system`.
- Turn the Go live cell into bullets.
- Replace "K" with "Risk".
- Use "Shadow mode", not "Run silently".
- Use one supervisor name; "shift" and "dispatch" are both used now.
- Replace A and B with role names.

**`part-3.md`**
- Rewrite the hook: "…and the unit's report still beat our video by three seconds".
- Rewrite the Assignment row in two plain sentences.
- Change "Safety stops" to "pausing a faulty camera or destination".

**`part-4.md`**
- Fix "(see D)".
- Rename the column "External camera ID" to "External ID".
- Make `<env>` and `<environment>` consistent.
- Delete the regex and action-ID sentences rather than moving them, and keep "no wildcards".
- Replace A and B with role names.

## Dropped by Stage 8 (not recommended for this scope)

- A "Response unknown" lifecycle state (it conflicts with §8), terminal markers and PENDING_REVIEW → RESOLVED.
- Renaming "event" to "alert" across five files.
- A Layer column in Part 3.
- A separate heartbeat monitor component.
- A degraded-sampling mode, or 8 GPU workers.
- Cost estimate, urgent-hazard latency clause, NVDEC sentence.
- Glossary rows for gRPC, Kafka, the AWS services, onset and material change.
- Adding the sensor portal and CAD search paths to Figure 2.
- Part 2 subheadings and README back-links.
- Formatting and quote-style harmonization.
- Softening the "Never" entries.
- Moving Part 4 rules into the appendix.

---

## Traceability Matrix

| Consolidated item | Stage 5 (zoom-out / catalyst) | Stage 6 (comprehension) | Stage 7 (critic) | Stage 8 verdict |
| --- | --- | --- | --- | --- |
| Major 1 Stance | A-M1, B-F4 | 9 (history implies a pilot) | M1 (D-M1, Y-M6) | KEEP |
| Major 2 GPU sizing | A-M2, B-F1 | 15 | M2 (D-M2, S-N13, Y-M9) | KEEP, cheapest form (F6) |
| Major 3 Figure 3 | B-F8 | 3 | M5 (D-M5, S-N17, Y-N17) | TRIM (F1, F10) |
| Major 4 Figures and names | A-M4, B-F9 | 6 | M6 (S-M3, Y-M1, D-N13) | KEEP without new rows |
| Major 5 Telemetry IDs | B-F2 | n/a | M3 (D-M3, Y-M8) | KEEP, shorter |
| Major 6 Kafka key and quota | A-M6, B-F3 | 12 | M17 (S-M10, Y-M8, D-N1) | KEEP, plus F8 quota deletion |
| Major 7 CAD write scope | n/a | 2, 5 | n/a | KEEP, as word edits |
| Major 8 Failure priority | n/a | n/a | M7 (D-M6, S-M5) | KEEP |
| Major 9 Grant example | n/a | n/a | M8 (D-M7) | TRIM to inline |
| Major 10 Design wording | A-M5, A-N3, A-N4, A-N7, B-F9 | 1, 4, 9, 10, 12 | M13, M15, M16 (S-M8, Y-M3, Y-M4, Y-M7) | KEEP |
| Major 11 README counts | B-F9 | n/a | M12 (S-M7, Y-M5, D-N16) | KEEP |
| Major 12 Appendix packaging | A scope note | 19 | "Not verified" section | KEEP (F9) |
| Nit: Kafka rationale and revisit trigger | A-M8, A-N6, B-F6 | 13 | Y-N18, D-N5 | KEEP (F8) |
| Nit: flat-ID reason | n/a | 13 | D-N4 | KEEP |
| Nit: §6 order and "framework" | A-M7 | 11 | M10 (S-M2) | TRIM (F8) |
| Nit: frame-age clause | n/a | 7 | M4 (D-M4) | TRIM (F5) |
| Nit: alert/event glossary row | n/a | 12 | M14 (Y-M2) | TRIM (F2) |
| Nit: LangGraph | A-N5, B-F9 | 16 | n/a | KEEP |
| Nit: CJIS calibration | n/a | n/a | Y-N19 | KEEP |
| Nit: Part 1 dependencies, frameworks table, adapters, CHP repeat | A-N1, A-N11, B-F7 | n/a | M20, D-N3, S-N3, S-N6, S-N2, Y-N21 | KEEP |
| Nit: Part 2 link, Go live bullets, "K", naming, A/B | A-N8, A-N10, A-N12 | n/a | M19, M22, S-N9, S-N10, Y-N14, Y-N16 | KEEP / TRIM |
| Nit: Part 3 hook, Assignment row, "Safety stops" | n/a | n/a | M21, S-N12, Y-M12 | KEEP |
| Nit: Part 4 "(see D)", column, placeholders, rules | A-N2 | n/a | M18, M22, S-N16 | KEEP (delete the rules, don't move them) |
| Dropped items | B-F1 (degraded mode) | 3 (response state), 14, 15, 17, 18 | M9, D-N12, D-N18, D-N19, S-N19, S-N20, S-N18 | DROP (F1, F4, F7) |

Stage ID key:
- **A-** Stage 5 zoom-out.
- **B-** Stage 5 inventive catalyst.
- **Stage 6 numbers** refer to `comprehension_report.md`.
- **M#** is the merged number in `critic_report.md`.
- **D, S, Y** are the original design, structural and style finding IDs.
- **F#** is a Stage 8 finding.
