# Part 3 · Reliability, performance, and operational excellence

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

- I would measure three layers separately. Service SLOs (feed freshness, latency, availability) page on-call. Model quality (misses, false interruptions per staffed hour) gates releases. Outcomes (lead time over the first 911 call, time to assignment) are reviewed with the agency.
- End to end, the clock starts at the first verified stationary frame and stops when a dispatcher can see the location and play the video. The proposed target is 10 seconds for 95% of verified stops on streaming cameras.
- The failures I would prioritize are a frozen feed, a camera that was panned or zoomed out of calibration, a false-alarm flood, a lost CAD reply and an unanswered urgent alert across a shift change.
- Ownership grows from one 24/7 rotation to rotations owned by each service. An error budget on LENS-caused coverage loss decides when reliability work takes priority over features. I would host on AWS GovCloud (US) for CJIS and process at the edge only where links are too weak.

**Pilot assumptions.** The center staffs the queue and backup. The agency can align clocks, observe hazards independently and provide report and assignment times from CAD. Agree on eligible feeds, hours, sample size, deadlines and limits before testing. Targets below are proposals.

LENS detects a stop at second 4. A unit reports it at second 15. The dispatcher can play the video at second 18. Detection met its target and **we lost three seconds**.

## 1. What reliability and performance metrics would you establish to understand the health of the system?

I would set metrics in three layers, because each has a different audience. Service health pages on-call. Model quality gates releases. Outcomes are reviewed with the agency.

**Service health.** These are proposed starting targets, to tune once the pilot has a baseline.

| Metric | Page when |
| --- | --- |
| Feed freshness | A scheduled camera has no fresh analyzed frame within its agreed cadence. Counted as lost coverage. |
| Stage latency | p95 detection exceeds 5 seconds, or p95 time to playable video exceeds 10 seconds. |
| Consumer lag | `lens.detections` lag exceeds 2 seconds, or the oldest unsent delivery task passes its deadline. |
| Console | Queue refresh or review submission fails for any staffed workstation. Target 99.9% of staffed hours. |
| CAD writes | A write stays uncertain past its reconciliation window. |

**Model quality and outcomes.** Start the clock at the first independently verified stationary frame. Have an agency reviewer judge whether dispatch was warranted without seeing the LENS result.

| Measure | Proposed decision |
| --- | --- |
| Coverage | Fresh analysis at the agreed cadence and age for **99%** of each camera's scheduled minutes, or the rural target agreed before launch. Include source and network outages. Report longest gaps by road. |
| Usable evidence | For **95%** of verified live-lane stops on eligible streams, detect within **5 seconds** and display location and playable video within **10 seconds** of onset. Misses and absent playback fail. |
| Lead time | Earliest independent 911 or passing-unit report minus usable evidence time. Aim to win a majority of reported cases. Misses count as losses. |
| No prior report | Count warranted interventions before an independent report. Separate late reports from cases with none during follow-up. Measure extra operator minutes per staffed hour for unreported stops. |
| Assignment | Compare similar roads, staffing and shifts. Require a lower median from onset to CAD assignment among assigned stops. Of **all warranted stops**, improve the share assigned by deadline or sustain 100%, with no increase in the unassigned share at fixed follow-up. |
| Field outcome | Where available, measure time from onset to officer arrival and verified clearance separately. |
| Workload | Compare equivalent reported calls by CAD mode. Include opening LENS, approval and re-entry. An increase in handling time fails the launch criterion. Track false interruptions per staffed hour, review deadlines missed by priority, overdue responses, duplicate actions and incorrect links. |

**Miss rate (model quality).** Sample road and time windows independently of alerts. Verify onset with surrounding footage or live observers. Count each stop starting in a window once across cameras. Divide misses by all verified stops under each [configured policy](system-design.md#review-and-handoff), including those without alerts. Report uncertainty by shift, weather and model. Extend the trial if unseen hazards could reverse a decision.

## 2. How would you measure end-to-end performance, from camera feed ingestion through detection, alert delivery, and operator visibility?

Use OpenTelemetry to trace the [vision pipeline](system-design.md#alert-path) through the [LENS Console](system-design.md#review-and-handoff). Link asynchronous work by trace context, carried in Kafka message headers. Exclude footage and caller details.

| Illustrative stop budget | What to trace |
| --- | --- |
| 5 seconds | First stationary frame → receipt → sampling → detection. Track frame age, dropped frames, dwell and inference wait. |
| 2 seconds | Detection → event saved and first evidence ready. Show the queue row immediately. Append later footage asynchronously. |
| 3 seconds | Console update → location visible and first frame playable on a staffed workstation. Measure human review and assignment separately. |

Use [Prometheus and Grafana](system-design.md#11-observability-and-operations) to compare p50, p95 and p99 by stage. Count missing measurements separately. If detection finishes at second 4 and the clip is ready at second 6, investigate the 12 seconds before playback at second 18. Check console updates, media transfer and browser startup. Measure approval and delivery to each channel separately.

Without aligned clocks, report receipt-to-playback only. Set separate targets for snapshots and shorter deadlines for urgent hazards.

## 3. What failure modes or operational risks would you prioritize, and how would you mitigate them?

Ranked by dispatch impact. The first five are the ones I would prioritize.

| Risk | Immediate response | Lead |
| --- | --- | --- |
| Frozen feed | Page on lost coverage. Display last verified capture and discard stale frames. | Ingest and feed owner |
| Camera panned, tilted or zoomed | Detect the view change through the PTZ position API or by comparing against a reference frame. Suspend detection on that camera, show "calibration invalid" as lost coverage and resume automatically at the calibrated preset. | Ingest and feed owner |
| False-alarm flood | Return the faulty source to shadow mode. Show reduced coverage, retain open reviews and roll back a bad model or calibration. | Dispatch and detection |
| Lost CAD reply or failed delivery | Pause only the faulty route. Restrict misrouted rows, reconcile uncertain writes and recheck approval before retrying. | Integration and dispatch |
| Unanswered urgent alert | Keep the original deadline across confirmation and shift change. Flag the same item for the backup until the agency records its decision. | Dispatch |
| Stale or unavailable console | Warn dispatch, use agency fallback procedures and verify queue refresh, playback and review submission after recovery. | Platform |
| Saturation or site loss | Pause reports, isolate overloaded tenants and move live work to healthy workers. Test restore against agency limits. | Platform |
| Night, glare, rain or an obstructed lens | Track quality by camera and condition. Lower confidence visibly and count the time as reduced coverage rather than a quiet road. | Detection |
| Model drift | Compare each camera's weekly alert rate and confidence against its baseline. Alert on a step change and replay before retraining. | Detection |

## 4. How would you approach observability, incident response, and operational ownership as the system grows?

**Observability.**

- **Traces.** OpenTelemetry follows each alert from frame to playback, as described in [section 2](#2-how-would-you-measure-end-to-end-performance-from-camera-feed-ingestion-through-detection-alert-delivery-and-operator-visibility).
- **Metrics.** Prometheus collects frame age, dropped frames, batch wait, inference duration, consumer lag per topic, the oldest unsent task and time to playable evidence. Labels carry the tenant and an opaque camera ID, never event IDs.
- **Dashboards.** Grafana compares stage latency and coverage by release, so a regression shows up against the release that caused it.
- **Paging.** Lost coverage, stale queues and uncertain CAD writes page. Everything else is a ticket.

**Incident response.** Start with one 24/7 rotation. The incident lead alerts dispatch, involves security for suspected exposure and tracks detection, notification and recovery times. Maintain 911 and radio procedures. Require isolated replay and [joint approval](part-2.md#3-how-would-you-define-ready-to-go-live-for-this-agency) before resuming. Assign follow-up work with deadlines.

| Stage | Ownership |
| --- | --- |
| 1–2 agencies | One 24/7 rotation. Severity tied to dispatch impact. Sev 1 is lost coverage on an active road or a wrong alert reaching officers. |
| 3–10 agencies | Tiered support. A managed provider or NOC handles feed and network outages first, and the platform rotation takes the rest. Runbooks per failure mode and blameless postmortems with owners and dates. |
| Beyond 10 | Rotations owned by each service (ingest, detection, core, delivery). An SLO review in every planning cycle and 20–30% of capacity reserved for reliability work. |

## 5. Explain how you would balance reliability improvements with the need to continue shipping product capabilities.

I would use three mechanisms. An error budget decides when reliability outranks features. Releases are staged. A fixed share of capacity goes to reliability work, 20–30% at scale.

Release to one group first. Coverage loss has two causes, and only one should gate releases. LENS-caused loss (ingest, inference, platform) draws down the error budget. At 99% a continuously scheduled camera has a [28-day error budget](https://sre.google/workbook/error-budget-policy/) of about **403 minutes**. Pause rollout on rapid consumption, and once it is exhausted limit that path to recovery and security fixes. Source-caused loss (camera, DOT network, cellular link) is reported and escalated to the owner, but freezing releases would not bring a DOT camera back. Rural cellular sites get their own, lower target, agreed per feed class before launch. Unrelated features can ship. [Safety stops](system-design.md#12-rollout) take precedence.

The platform decisions make the same trade. Managed services (EKS, MSK, RDS) keep the team on product work instead of running clusters. Edge processing goes only where links force it, because every edge site adds operations work. Capacity is one spare GPU worker in one region, not a second region, until a measured need appears.

### Where does it run?

**Cloud.** I would host the core on AWS GovCloud (US). AWS signs CJIS Security Addendum agreements state by state, so the first check is whether this agency's state has one in place. Services run on EKS with Amazon MSK for Kafka and RDS for PostgreSQL in Multi-AZ. Evidence sits in S3 with Object Lock for legal holds and KMS keys per tenant, and dispatcher sign-in federates from the agency's identity provider. GPU workers run on G-family instances, and I would confirm the instance types available in GovCloud before sizing. I would revisit the choice if the state requires CJI to stay on premises, or if LENS already runs on another provider.

**Network.** Fiber sites send streams straight to the cloud over private connectivity (AWS Site-to-Site VPN, or Direct Connect where the agency has it). Rural cellular and microwave sites pull a lower-bitrate substream for inference, keep full-quality video in a local buffer for evidence, and upload clips store-and-forward. Each site gets a bandwidth budget, and the edge device is managed remotely through AWS Systems Manager, because the agency has minimal IT support.

**Decode.** Decoding is often heavier than inference. 100 streams at 15 frames/s is 1,500 decoded frames/s to get 240 inference inputs/s. I would use hardware decode on the GPU (NVDEC), ask cameras for a 2 frames/s or keyframe-only substream where they support it, and size decoder sessions per GPU alongside inference.

**Snapshots.** Many DOT still cameras refresh every 30 seconds to 2 minutes, not every second. They cannot meet a 5-second detection target. I would tier cameras into streaming and snapshot groups with separate targets, and recompute bandwidth at the real cadence.

### How would I size the deployment?

Assume 100 streams at 2 Mb/s and 15 frames/s sampled at 2 frames/s, plus 40 snapshot cameras at a worst case of one 150 kB snapshot/s. That requires **248 Mb/s** before overhead, **1,500** decoded video frames/s and **240** inference inputs/s.

At 100 inputs/s per worker capped at 70%, four GPU workers carry the load and a fifth covers one failure. In the pilot, losing a zone is a paged coverage loss while capacity is replaced in the other zone. Test reconnects and peak alerts together. Compare GPU instance types on latency and cost per covered camera-hour at the same recovery target. Keep restricted or bandwidth-heavy feeds on site.
