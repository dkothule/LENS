# Final scope check · Stage 8

**No residual blockers.** The comprehension reviewer could not reconstruct detector replay from the stated inputs. That failure is real. Restricting the replay claim leaves the proposed live path and pilot intact, so it warrants a major correction to the rationale.

The independent reviewer read the complete design, README, zoom-out standard, initial review, comprehension report and critic report. No application source was available for reuse checks. The design text remained unchanged. This pass evaluates proposed changes and does not verify fixes.

## Scope decisions

| ID | Severity | Input findings | What belongs in the design |
| --- | --- | --- | --- |
| R1 | Major | Z1, I1, C1, D1, W1 | Separate rule replay from detector evaluation. Authorized frames or a permitted shadow run suffice. Reconsider MSK with the existing database alternative. |
| R2 | Major | Z2, I2, C2, D3, H1, W2 | Define a tenant's alert across cameras. Surface uncertain continuity after a gap. Avoid promising vehicle identification. |
| R3 | Major | Z3, D4, I3 | Omit unauthorized activity indicators, name the trusted consumers and show the checked Console API. The diagram leaves the boundary ambiguous. It does not establish an actual browser disclosure. |
| R4 | Major | C3, D2 | The design already requires renewed approval. Explain enforcement at send time, delivery outcomes and corrections. |
| R5 | Major | C4 | The example grant is coherent. Specify playback eligibility for live-only feeds before testing. |
| R6 | Major | C5, D5 | Use timed rehearsals for limited launch and observed workload for expansion. |
| R7 | Major | C6 | Preserve independent sampling. Define which failures count as detector misses. |
| R8 | Major | C7, D6, W3 | Reconcile the blanket ticket rule with the service table and Sev 1 dispatch impact. |
| R9 | Major | P2 | State how the tracker handles late observations. Avoid adding a buffering service. |
| R10 | Nit | C8 | Distinguish a routine verified camera preset return from a formal incident pause. |
| R11 | Nit | W4 | Make retention conditional on verified jurisdiction and records rules. Legal analysis is outside this review. |
| R12 | Nit | C9, C10, H2–H4, W5–W6 | Fix decision links, explain RMS, separate directory opportunities and trim unsupported or repeated claims. |

## Recommendations to narrow

- **R13 · P1.** Part 3 line 35 already states the joint launch target. Line 25 concerns paging. The numerical example is useful for explaining measurement, with no separate defect in the launch criterion.
- **R14 · I3.** Carry the existing one-center-per-road-and-direction assumption from system design line 50 into Part 4 line 83. Name the responsible center before activation. A referral workflow between agencies extends beyond the pilot.
