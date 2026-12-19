# EGM Stage 8 · Intermediate Zoom Out Review

**Target:** `design_draft.md` (full file), unchanged since Stage 5
**GoldfishContext:**
- `README.md`
- `part-1.md` to `part-4.md`
- `zoom_out_report.md`
- `comprehension_report.md`
- `critic_report.md`

**Reviewer:** `egm-zoom-out` (zoom-out-standard), dispatched directly
**Task:** audit the Stage 6 and Stage 7 recommendations for scope. For each, decide KEEP, TRIM or DROP, name the conflicts, and give the smallest set of fixes.

**Verdict:** pass with changes. The draft "reads well and is the right length" (Stage 6). Applying every recommendation would add about 25 lines (around 10%). Only about a third of them fix something a reader would notice.

## A. Findings on the recommendations

- **F1 · Major · conflict.** Adding a "Response unknown" state to Figure 3 (Stage 6 #3) reverses the §8 decision "review separate from response". **DROP** it. The text under Figure 3 already covers it.
- **F2 · Major · conflict.** "Use alert throughout" (critic M14) would rename the Event core and the `events` kind across five files. **TRIM:**
  - Add one glossary row: "Alert: one hazard on one camera, revised as facts change. Resource names call it an event."
  - Change the topic-table key "Event" to "Alert".
- **F3 · Major · conflict.** Moving the Part 4 rules to `appendix/` (critic M22) conflicts with the grant example (M8). It also risks losing text, because `appendix/` is untracked. **TRIM:**
  - Delete the regex and action-ID sentences.
  - Keep "Grants name resources explicitly; no wildcards."
- **F4 · Major · conflict.** A Layer column (critic M9) makes the densest table denser (M21). **DROP** it. Put the rows in layer order instead.
- **F5 · Major · conflict.** A new heartbeat "monitor" (critic M4) adds a component name while M6 asks for one set of names. **TRIM** to one phrase in the Camera workers row: "report frame age on every sampled frame, even with no detections, separately from detections."
- **F6 · Major.** The three GPU-sizing answers (degraded sampling, 5 workers or 8) leave the choice open. **KEEP** the cheapest form. Use one sentence in both files: "Four GPU workers carry the load and a fifth covers one failure. In the pilot, losing a zone is a paged coverage loss while capacity is replaced in the other zone." Delete "Four per zone tolerate loss of either zone."
- **F7 · Major · adds length, not clarity. DROP all of these:**
  - glossary rows for gRPC, Kafka, the AWS services, onset and material change;
  - a cost estimate (delete "costs" from §4 instead);
  - an urgent-hazard latency clause (§7 "most urgent first" and Part 3 "shorter deadlines" already cover it);
  - an NVDEC sentence in §10;
  - splitting the §10 link three ways;
  - terminal markers and PENDING_REVIEW → RESOLVED;
  - adding the sensor portal, CAD search and split ingest to Figure 2;
  - the "detections produced once per source" clause;
  - Part 2 `###` subheadings and README back-links.
- **F8 · Major.** Stage 5 items the later reports dropped still apply:
  - The reason for a topic between worker and tracker. Swap in a phrase of the same length: "stateless GPU workers batch across cameras and restart without losing track state; detections replay for evaluation".
  - "agency ID" → "tenant ID (one per agency)".
  - Delete "and quotas can be set per tenant".
  - Drop "framework" and add "only the traffic pack exists today".
- **F9 · Major · packaging.** Several DROPs above are safe only because `appendix/design-details.md` holds the detail. Commit `appendix/` with the rest, or remove the links into it.
- **F10 · Nit:**
  - FIPS: delete the "ORI, FIPS" glossary row (ORI is unused) and write "FIPS 140-validated encryption" in §9.
  - Figure 3: rename OPEN and label the DETECTED edges `selective` and `review_all`.

## B. KEEP / TRIM / DROP ledger

### Comprehension (Stage 6)

| # | Item | Verdict |
| --- | --- | --- |
| 1 | FIPS glossary | KEEP, as in F10 |
| 2 | CAD write scope | KEEP, as word edits. §3 Delivery: "to CAD where the release supports it". §8 rejected alternative: "LENS creates CAD incidents or alerts by default". Tag the Bidirectional row "(the §8 revisit case)". |
| 3 | Figure 3 | TRIM. Rename OPEN and add OPEN → REJECTED and OPEN → PENDING_REVIEW (material change). Drop the response state and the auto-notify criterion. |
| 4 | "Verified" | KEEP for §1 only |
| 5 | §5 CAD row | TRIM to "CAD integration fails". Drop the identity-provider addition. |
| 6 | Figures disagree | TRIM. Add only `CON -->|review| CORE` to Figure 2. |
| 7 | Freshness threshold | DROP the number. At most write "at the agreed frame age". |
| 8 | Camera group and area | TRIM. Define "camera group" once. |
| 9 | §8 history wording | KEEP |
| 10 | §1 duplicate phrase and CHP | KEEP the dedupe and spell out CHP |
| 11 | §6 order and acronyms | KEEP the reorder. Spell out EHS in its cell. |
| 12 | Terminology | TRIM, as in F2 and F8 |
| 13 | Cryptic §8 cells | KEEP. Rewrite the Kafka revisit trigger and the flat-ID reason. |
| 14–19 | Congestion and urgency, capacity derivation, LangGraph, open questions, map, standalone references | KEEP only the LangGraph removal. DROP the rest. |

### Critic (Stage 7)

| # | Item | Verdict |
| --- | --- | --- |
| M1 | Stance | KEEP. This is the most likely question. |
| M2 | GPU sizing | KEEP, as in F6 |
| M3 | Telemetry ID rule | KEEP, shorter: "labels carry tenant and opaque camera IDs; no event IDs, CAD numbers, caller details or footage" |
| M4 | Heartbeat | TRIM, as in F5 |
| M5 | Figure 3 | TRIM, as in F10 |
| M6 | Component names | KEEP, without adding rows. Merge Figure 1's ING and INF into "Camera workers", use the five table names in Part 1, and call them "Delivery connectors" everywhere. |
| M7 | Failure priority | KEEP. Put the five summary failures first, add "ranked by dispatch impact", and name "Lost CAD reply". |
| M8 | Grant example | TRIM to one inline example in sharing step 1 |
| M9 | Layer column | DROP |
| M10 | Subheadings | TRIM. The reorder does the work. |
| M11 | Links | TRIM to one Part 1 link in §6 |
| M12 | README counts | KEEP |
| M13, M14 | FIPS; alert vs event | TRIM, as in F10 and F2 |
| M15–M19 | Verified, history, keys, "(see D)", Part 2 link | KEEP |
| M20 | Adapter names | KEEP. Delete the two interface names. |
| M21 | Part 3 hook | KEEP: "…and the unit's report still beat our video by three seconds" |
| M22 | Go-live bullets | KEEP. For Part 4, delete the rules rather than move them. |

### Critic Nits

- **KEEP**, all cheap or shortening:
  - "System boundaries and dependencies" heading in Part 1;
  - frameworks table cut to one line;
  - repeated CHP framing removed;
  - "Shadow mode" used consistently;
  - one supervisor name;
  - "Safety stops" → "pausing a faulty camera or destination";
  - `<env>` and `<environment>` made consistent;
  - A and B replaced with role names;
  - "often does not own";
  - CJIS requirement marked "pending the state's agreement".
- **TRIM:**
  - label the latency tables "cumulative" and "per stage";
  - "K" → "Risk".
- **DROP:**
  - formatting harmonization;
  - quote styles;
  - glossary gaps;
  - softening the "Never" entries;
  - rural target;
  - cost, urgent-hazard and NVDEC additions;
  - README navigation changes.

## C. Smallest set of changes that fixes the most important problems

Additions and deletions roughly balance, so `design_draft.md` stays about the same length.

1. **Stance.**
   - One sentence under the header.
   - Relabel the §12 column.
   - Change "from day one" to "as the backbone" in the design and in Part 1.
2. **Sizing.** The same sentence in design §10 and Part 3, and delete "four per zone".
3. **Diagrams agree with the text.**
   - Figure 3: rename OPEN, add the two OPEN edges, and use the mode names on the edges.
   - Figure 2: add the Console → core review edge.
   - Figure 1: merge ING and INF into "Camera workers".
4. **CAD scope.** Word edits to §3 Delivery, the §7 Bidirectional row and §8 row 1.
5. **Telemetry.** One label rule in design §9 and the Part 4 Telemetry row. Delete the quota claim.
6. **One-phrase fixes in the design:**
   - the §1 duplicate phrase and "verified";
   - FIPS 140;
   - the §8 history wording, Kafka reason and revisit trigger, and flat-ID reason;
   - "tenant ID";
   - topic keys "tenant + camera" and "tenant + alert";
   - delete "LangGraph";
   - the frame-age clause;
   - one alert/event glossary row;
   - move the topic table up and put the domain packs last.
7. **Question coverage in the parts:**
   - rank the failures in Part 3;
   - one inline grant example in Part 4;
   - "System boundaries and dependencies" in Part 1.
8. **Cross-file one-liners:**
   - Part 4: "(see D)", the column header and `<env>`;
   - Part 2: point the Expand link at Part 3;
   - README: round-3 counts;
   - Part 1: the adapter names and the frameworks table.
9. **Packaging.** Commit `appendix/`, or remove the links into it.
