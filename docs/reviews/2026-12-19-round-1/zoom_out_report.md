# EGM Stage 5 · Initial Zoom Out Review

**Target:** `design_draft.md` (full file)
**GoldfishContext:** `README.md`, `part-1.md`, `part-2.md`, `part-3.md`, `part-4.md`
**Reviewers:** `egm-zoom-out` (zoom-out-standard), `egm-inventive-catalyst` (Mode: REVIEW), dispatched directly in parallel
**Scope note:** The owner scoped this round to the six files above. `appendix/` (including `appendix/design-details.md` and `appendix/ai-review/`) and external URLs were left out of GoldfishContext, so links into `appendix/` were not checked.

---

## Part A · Zoom Out (Skeptical Architect)

**Verdict:** pass with changes. 0 Blockers, 8 Majors, 13 Nits. The context is sufficient. Every part answers its `##` questions, though Part 1's "dependencies" part is only partly answered (N1). The key numbers match across files: 248 Mb/s (100×2 + 40×1.2), 1,500 decoded frames/s, 240 inference inputs/s, a 10 s budget of 5 + 2 + 3, 99% coverage with a 403-minute error budget, 140 cameras, AWS GovCloud on EKS/MSK/RDS/S3, the three topic names and the three domains. Most problems are framing, naming and diagram consistency, not the architecture.

### Major

**M1. New build or target state for an existing system?**
- **Scope:**
  - design header: "Proposed design".
  - §8: "Kafka from day one, three topics".
  - §12: column "What gets built", whose "Now" row builds the whole pipeline.
  - part-1.md intro: "I am joining a system that already runs in production, so my first job is to learn it, not redesign it". §3 says "Preserve working camera connectors".
- **Why it matters:** the design reads as greenfield and Part 1 as joining a live system. "From day one" makes no sense for a system already in production (it also appears in part-1.md bullet 4 and §4). This is the most likely question.
- **Fix:**
  - Add a sentence to §1: target architecture inferred from the overview, to be checked against the running system and approached step by step.
  - Rename the §12 column.
  - Replace "from day one" with "as the backbone".

**M2. The GPU worker count does not survive the loss of a zone, though the design says Multi-AZ.**
- **Scope:**
  - design §10: "Five GPU workers carry that with one spare".
  - §5 GovCloud row: "Multi-AZ".
  - part-3.md "How would I size the deployment?": "Five tolerate one failure. Four per zone tolerate loss of either zone."
- **Why it matters:** 240/70 ≈ 3.4, so the load needs 4 workers. Five workers across two zones leave 2–3 after a zone loss. Part 3 offers two sizings and never picks one. The README says the capacity question was resolved, but the text does not show the outcome.
- **Fix:** choose one sizing and state it in both files.

**M3. Figure 3 contradicts the text for auto-notified (OPEN) alerts.**
- **Scope:** design §7 Figure 3. OPEN can only go to CONFIRMED or RESOLVED. The components table says dispatchers can "confirm or reject", and §7 says "the notice waits for fresh approval".
- **Why it matters:** in `selective` mode, an auto-notified false alarm can't be rejected, and a material change to it has nowhere to go. This is a consistency fix, not a new safeguard.
- **Fix:** add `OPEN --> REJECTED` and `OPEN --> PENDING_REVIEW : Material change`, or add a note that a material change applies from any non-terminal state.

**M4. Component names differ across Figure 1, Figure 2, the design table and Part 1.**
- **Scope:**
  - Figure 1 has 7 boxes, including Reports.
  - The design components table lists Camera workers, Hazard tracker, Event and evidence core, LENS Console and Connectors.
  - part-1.md bullet 2 and the §1 table claim "Five components" with different names.
  - Reports has no entry in either table.
- **Fix:** use one list of names everywhere, show Camera workers and Hazard tracker as parts of "Inference and tracking", and add Reports (or call it a downstream reader of `lens.alerts`).

**M5. The design uses both "agency ID" and "tenant ID".**
- **Scope:**
  - design §8: "Flat agency IDs".
  - §9 Isolation: "The agency ID scopes storage…".
  - §6 and part-4.md use `tenant_id`, and Part 4 registers plants and sites as tenants.
- **Why it matters:** "agency ID" contradicts the domain-neutral goal in §2.
- **Fix:** use "tenant ID" throughout, and add "(each agency, plant or site is a tenant)" where the term first appears.

**M6. The Kafka key and per-tenant quota claims are inconsistent, and the quota claim is inaccurate.**
- **Scope:**
  - part-4.md "One ID, every layer": "The tenant is part of every message key, so consumers can filter and quotas can be set per tenant."
  - The design topic table gives the keys as "Camera" and "Event".
- **Why it matters:** Kafka quotas apply per client ID or user principal, not per message key.
- **Fix:**
  - Part 4: say the tenant is carried in the tenant-scoped name used as the key and in a header, and that quotas use per-tenant client principals.
  - Design table: change the keys to "Camera (tenant-scoped name)" and "Event (tenant-scoped name)".

**M7. The domain-pack wording works against your own YAGNI stance.**
- **Scope:** design §6 "Platform and domain packs" ("tracker framework", "domain pack") against part-1.md §4: "extract an adapter interface only after the third concrete case" and "hold back … anything without a consumer yet".
- **Why it matters:**
  - It reads as a plugin abstraction built now for domains with no customer.
  - The domain table sits between Figure 2 and the topic table, which breaks the flow.
- **Fix:**
  - Add a sentence: only the traffic pack exists today, and neutrality comes from tenant-scoped names, the event `domain` field and configuration.
  - Drop "framework".
  - Put the domain table last in §6.
  - Keep all three domains.

**M8. The stated reason for Kafka does not explain why the tracker is separate from the camera worker.**
- **Scope:** design §8 Kafka row ("tracking needs a camera on one instance") and Figure 2 (worker → `lens.detections` → tracker).
- **Why it matters:** a worker already holds one camera on one instance, so the obvious question is "why a topic between worker and tracker at 240 msg/s?"
- **Fix:** give the deciding reason: stateless GPU workers that batch across cameras and fail over without losing track state, plus replay for evaluation.

### Nit

- **N1.** part-1.md §1 does not fully answer the "dependencies" part of its question. The column "Responsibility and dependency" mostly names no dependency. Rename it or link design §5.
- **N2.** part-4.md "Directory attributes" says "Inherited defaults (see D)", but there is no D.
- **N3.** The design §15 glossary entry "ORI, FIPS" covers identifiers, but §9 uses "FIPS-validated encryption" (FIPS 140), and ORI never appears in the design.
- **N4.** design §1 repeats "too few people to watch them". "Puts a verified alert" reads as human-verified, though the 10 s target comes before review.
- **N5.** design §12 "A LangGraph report assistant" is over-prescriptive. Part 1 just says "a reporting assistant".
- **N6.** The design §8 Kafka "Revisit if: A topic appears without a consumer" is a rule for adding topics, not a trigger to revisit the decision.
- **N7.** The design §8 shared-queue row says "'Confirmed' was read as 'help is coming.'", which relies on review history the reader has not seen.
- **N8.** The supervisor has three names: "shift supervisor" (design §12), "dispatch supervisor" (part-2.md summary) and "The supervisor" (Go live row).
- **N9.** The design §3 Coverage requirement is a flat 99% with no scope. Part 3 sets lower targets for rural sites and separate ones for snapshot cameras.
- **N10.** Some answers are too dense:
  - the part-2.md "Go live" cell runs to about 8 sentences;
  - the part-3.md "Assignment" row is hard to parse;
  - "K is a risk" is an odd code letter.
- **N11.** part-1.md §3's frameworks table does not answer "preserve, change, simplify". §4 names `IngestAdapter` and `DispatchAdapter` and then defers the interface to the third case.
- **N12.** Two links point to the wrong place:
  - part-2.md "Expand" links "better assignment outcomes" to design §12, but they are defined in part-3.md "What would I measure?".
  - part-4.md links "deletion policy" to design §9, which covers it in one line.
- **N13.** Five of the six rows in design §13 Risks repeat §7 and §8, and the README risk table repeats them again.

**Scope note:** load-bearing links point into `appendix/` (design §6 "detailed design", README, part-2.md "vendor safeguards", part-4.md "incident callback"). `appendix/` is untracked in git. If a reader doesn't receive it, these links will break.

---

## Part B · Inventive Catalyst (REVIEW mode)

**Verdict:** the architecture is mostly balanced, with four real contradictions where a trade-off was accepted without being examined. Six numbers were recomputed and all are right: 248 Mb/s, 1,500 frames/s, 240 inputs/s, four workers, 5+2+3 s and 403 min. The topics, GovCloud and the domains are named consistently. Every `##` question is answered. The gaps are Part 1 Q1 (no dependency list) and Q3 (the frameworks table is off-topic).

**F1 · Major. Multi-AZ claim against one-worker sizing.**
- **Scope:** design §10 "Five GPU workers … one spare", §5 "Multi-AZ", and part-3.md "Four per zone tolerate loss of either zone".
- **False compromise:** losing the larger zone of a 3/2 split leaves about 140 of 240 inputs/s. Part 3 never picks an option.
- **Resolution:** a pre-planned degraded mode. Keep 5 workers. On zone loss, drop sampling from 2 to about 1.2 frames/s, lowest-priority cameras first, so every camera stays covered, and scale up in the surviving zone. Say this in one sentence in §10 and in Part 3, and mark "four per zone" as the rejected option.
- **Secondary:** about 0.5 s more latency while degraded, and the coverage SLO needs a defined degraded cadence.

**F2 · Major. Per-camera freshness against the ban on IDs in telemetry.**
- **Scope:**
  - design §9: "No … IDs in logs or metric labels".
  - part-4.md: "A tenant label on metrics and logs, never camera or event IDs".
  - These conflict with per-camera frame age (§3, §11) and paging on lost coverage (Part 3).
  - §9 bans all IDs, while Part 4 allows tenant IDs.
- **Resolution:** pick one. Either compute freshness per camera in feed health and the core and send only aggregates to Prometheus, or allow opaque source IDs (never event IDs) as labels. Align §9 and Part 4.

**F3 · Major. The tenant performance isolation mechanism is technically wrong.**
- **Scope:**
  - design §2 "each isolated", §9 "Kafka keys" and the §6 topic keys.
  - part-4.md: "quotas can be set per tenant".
  - part-3.md: "isolate overloaded tenants".
- **False compromise:** Kafka quotas apply to client principals, not key contents. Shared `lens.detections` partitions let one tenant's reconnect storm delay the others. Also, `e42` is unique only within a tenant, so keys must be full canonical names.
- **Resolution:** a per-tenant (or per-edge-site) producer principal for quotas, keys that are full canonical names, and per-tenant reconnect limits in the camera workers.

**F4 · Major. Stance differs between the design and Part 1.** This is the same issue as Part A M1. The draft reads as a greenfield build plan with a fixed stack, while Part 1 says learn first and preserve. Fix it with one stance sentence under the header and by renaming the §12 column.

**F5 · Nit (real gap). The edge/cloud split is unstated.**
- **Scope:** design §5 "process at the edge", the §6 domain table (on-site edge, site trailer), Figure 2 `submitObservation · gRPC`, and part-3.md store-and-forward clips.
- **Why it matters:** if the tracker runs at the edge, synchronous gRPC over cellular couples tracking to the WAN. Two of the three domains are edge-first.
- **Resolution:** one sentence on which components run where, plus an idempotent `submitObservation` retry with a local buffer.

**F6 · Nit.** None of the three reasons in the design §8 Kafka "Why" separates Kafka from the rejected alternative. Replay for evaluation does (§6 "replay", §12 "same replay"). "Revisit if" is not a reversal condition.

**F7 · Nit.** part-1.md §4 names `IngestAdapter` and `DispatchAdapter`, then defers the interface to the third case.

**F8 · Nit (real gap).** Figure 3 has no `OPEN --> REJECTED` transition, and an auto-notified false alarm is exactly what needs a retraction. This is the same issue as Part A M3.

**F9 · Nits (clarity):**
- The design §1 duplicate phrase and "verified alert". Use "an alert ready to verify".
- design §8 and §9 say "agency ID" where §6 and Part 4 say "tenant ID" (A-M5).
- part-4.md has "(see D)", and the column "External camera ID" holds the events row. Rename it "External ID".
- **README round 3 counts don't reconcile:** "Three of the ten fixed, seven partial, eight still open" (3 + 7 = 10).
- The component grouping differs between Part 1 and design §6, Reports is missing, and the §6 shared-platform list omits delivery.
- Figure 2 has no Console → core write path (Figure 1 has `CORE <--> CON`).
- Wrong link targets: part-2.md "better assignment outcomes" goes to design §12, and part-3.md "Safety stops" goes to §12, where the term is never defined.
- "shift supervisor" and "dispatch supervisor" are used for the same role.
- The part-1.md Q3 frameworks table is off-topic.
- "LangGraph" in design §12 is over-prescriptive.

**False compromise:** detected (F1–F4).
