# Part 3 · Reliability, performance, and operational excellence

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

- **Metrics** come in three layers. Service health pages on-call, model quality gates releases, and outcomes are reviewed with the agency.
- **End to end**, a dispatcher sees the location and plays the video within 10 seconds for 95% of verified stops.
- **The failures I would prioritize** are a frozen feed, a moved camera, a false-alarm flood, a lost CAD reply and an unanswered urgent alert.
- **Ownership** grows from one 24/7 rotation to one rotation per service.
- **An error budget** on coverage loss that LENS causes decides when reliability work comes before features.

**Pilot assumptions.** The dispatch center staffs the LENS queue with a dispatcher and a backup. The agency can synchronize camera clocks, check hazards independently of LENS, and share CAD times for the first report and unit assignment. Before testing, we agree on eligible cameras, hours, sample size, deadlines and limits. Targets below are proposals.

**Why end to end.** Here is a failure that a detection metric alone would call a success.

- **Second 4.** LENS detects a stopped car, inside its 5-second target.
- **Second 15.** A passing unit reports the same car.
- **Second 18.** The dispatcher can finally play the video.

Detection passed, yet the dispatcher saw the video three seconds after the human report. Only an end-to-end measure catches that.

## 1. What reliability and performance metrics would you establish to understand the health of the system?

I would set metrics in three layers, because each has a different audience. Targets are proposed starting points, to tune once the pilot has a baseline.

**1. Service health.** These page on-call the moment something breaks, and each also has a target judged over the whole pilot.

| Metric | Page when | Pilot target |
| --- | --- | --- |
| Feed freshness (coverage) | A camera that should be watched has no newly analyzed frame within its agreed interval (seconds for a stream, a minute or two for a snapshot camera). The gap counts as lost coverage. | **99%** of each camera's scheduled minutes, or the rural target agreed before launch. Camera and network outages count too. Report the longest gaps by road. |
| Latency | p95 for [stage 1, detect](#2-how-would-you-measure-end-to-end-performance-from-camera-feed-ingestion-through-detection-alert-delivery-and-operator-visibility) exceeds 5 seconds, or the end-to-end p95 to playable video exceeds 10 seconds. | For **95%** of verified live-lane stops on eligible streams, location and playable video within the [10-second end-to-end budget](#2-how-would-you-measure-end-to-end-performance-from-camera-feed-ingestion-through-detection-alert-delivery-and-operator-visibility). A missed stop, or an alert whose video won't play, counts as a failure. |
| Consumer lag | The tracker falls more than 2 seconds behind the newest detections in Kafka, or a notice waiting to go to CAD, Slack or email passes its deadline. | Paging only. |
| Console | Queue refresh or review submission fails for any staffed workstation. | **99.9%** of staffed hours. |
| CAD writes | LENS sent something to CAD, got no reply, and still cannot confirm it by checking CAD within the agreed window. | Paging only. |

**2. Model quality.** These gate releases. Both measures use stops verified independently of LENS. The clock starts at the first stationary frame, found by a reviewer checking the footage rather than taken from LENS. An agency reviewer decides whether each stop needed a response without seeing what LENS said, so the alert can't bias the judgment.

| Measure | How it is measured |
| --- | --- |
| Miss rate | To find what LENS missed, pick roads and time windows at random rather than from alerts. Reviewers check the footage, or observers watch live, and log every stop and when it began. A stop seen by two cameras counts once. Miss rate is missed stops divided by all verified stops, under each [review policy](system-design.md#review-and-handoff). Report it with its uncertainty by shift, weather and model, and extend the trial if the sample is too small to be sure. |
| False alarms | Alerts a dispatcher had to look at that were not real hazards, per staffed hour, broken down by camera and condition. |

**3. Outcomes.** These are reviewed with the agency.

| Measure | Proposed target |
| --- | --- |
| Lead time | How much sooner the dispatcher had usable video than the first 911 call or officer report. Aim to be first in most reported cases. A stop LENS missed counts as a loss. |
| No prior report | Stops nobody had reported when LENS let the agency act. This is where LENS adds the most. Keep stops reported late separate from stops never reported at all, and measure the extra dispatcher minutes per staffed hour they add. |
| Assignment | On comparable roads, staffing and shifts, the median time from onset to a unit assigned in CAD goes down. Across **all stops that needed a response**, the share assigned within the deadline goes up, or stays at 100%, and no more stops go unassigned. |
| Field outcome | Where the agency records it, time from onset to officer arrival and to the road being clear, measured separately. |
| Workload | Compare handling time on similar reported calls with and without LENS, in each CAD mode, counting the time to open LENS, approve and retype details into CAD. Any increase fails the launch criterion. Also track review deadlines missed by priority, overdue responses, duplicate actions and wrong links. |

## 2. How would you measure end-to-end performance, from camera feed ingestion through detection, alert delivery, and operator visibility?

Use OpenTelemetry to trace each alert from the [vision pipeline](system-design.md#alert-path) to the [LENS Console](system-design.md#review-and-handoff). The trace ID travels in Kafka message headers, so one trace follows a frame through the tracker, the core and the Console even though they don't call each other directly. Traces never contain footage or caller details.

The path from camera to dispatcher has three stages, each timed on its own.

| Stage and budget | What to trace |
| --- | --- |
| **1. Detect**, 5 s | From the first stationary frame to detection, as the frame arrives, is sampled and goes through the detector and the dwell rule. Track frame age, dropped frames, dwell and inference wait. |
| **2. Save**, 2 s | From detection to the alert being saved and the first clip ready. The alert appears in the queue as soon as it is saved, and more footage is added as it arrives. |
| **3. Show**, 3 s | From the alert being saved and the first clip ready to the location on screen and the first frame playing on a dispatcher's workstation. This includes the update reaching the Console and the clip downloading. Human review and assignment are measured separately. |
| **End to end**, 10 s | Measured directly from the first stationary frame to the video playing, not added up from the stages, so no gap or overlap between stages goes uncounted. The 95% target applies to this total. |

Use [Prometheus and Grafana](system-design.md#11-observability-and-operations) to compare the median, p95 and p99 of each stage. Alerts with a missing timestamp are counted, not dropped, so gaps can't flatter the numbers. In the opening example, detection finished at second 4 and the clip was ready at second 6, so the 12 seconds before playback at second 18 are what to investigate: the alert reaching the Console, the clip downloading to the browser and the player starting. Human reaction time is not in those 12 seconds, because the clock stops when the dispatcher can play the video. Approval and delivery are measured separately, from the dispatcher's approval to each destination acknowledging the notice.

Camera clocks often drift. Where they can't be synchronized, measure from when LENS received the frame, not from the camera's timestamp. Snapshot cameras get their own targets, and urgent hazards get shorter deadlines.

## 3. What failure modes or operational risks would you prioritize, and how would you mitigate them?

Ranked by dispatch impact. The first five are the ones I would prioritize.

| Risk | Immediate response | Lead |
| --- | --- | --- |
| Frozen feed | Page on lost coverage. Show the time of the last good frame, and drop stale frames rather than analyze them. | Ingest and feed owner |
| Camera panned, tilted or zoomed | Detect the view change through the PTZ position API or by comparing against a reference frame. Suspend detection on that camera, show "calibration invalid" as lost coverage and resume automatically at the calibrated preset, unless a lead has paused it. | Ingest and feed owner |
| False-alarm flood | Return the faulty source to shadow mode. Show reduced coverage, retain open reviews and roll back a bad model or calibration. | Dispatch and detection |
| Lost CAD reply or failed delivery | Pause only that destination. Hide anything sent to the wrong agency, check CAD for any write that got no reply, and confirm the approval still holds before retrying. | Integration and dispatch |
| Unanswered urgent alert | Keep the original deadline across confirmation and shift change. Flag the same item for the backup until the agency records its decision. | Dispatch |
| Stale or unavailable console | Warn dispatch, use agency fallback procedures and verify queue refresh, playback and review submission after recovery. | Platform |
| Saturation or site loss | Pause reports, isolate the agency causing the load and move live work to healthy workers. Rehearse restoring from backup within the recovery time the agency accepts. | Platform |
| Night, glare, rain or an obstructed lens | Track quality by camera and condition. Lower confidence visibly and count the time as reduced coverage rather than a quiet road. | Detection |
| Model drift | Compare each camera's weekly alert rate and confidence against its baseline. Alert on a sudden shift, and test any fix on replay before retraining. | Detection |

## 4. How would you approach observability, incident response, and operational ownership as the system grows?

**Observability.**

- **Traces.** OpenTelemetry follows each alert from frame to playback, as described in [section 2](#2-how-would-you-measure-end-to-end-performance-from-camera-feed-ingestion-through-detection-alert-delivery-and-operator-visibility).
- **Metrics.** Prometheus collects frame age, dropped frames, batch wait, inference duration, consumer lag per topic, the oldest unsent task and time to playable evidence. Labels carry the tenant and an opaque camera ID, never event IDs, which would multiply the number of metric series and could leak case details.
- **Dashboards.** Grafana compares stage latency and coverage by release, so a regression shows up against the release that caused it.
- **Paging.** The [service-health measures](#1-what-reliability-and-performance-metrics-would-you-establish-to-understand-the-health-of-the-system) page: lost coverage, latency over budget, consumer lag, Console failures and uncertain CAD writes. A wrong alert reaching officers is a Sev 1 incident. Everything else is a ticket.

**Incident response.** Start with one 24/7 rotation. The incident lead alerts dispatch, involves security for suspected exposure and tracks how long it took to detect, notify and recover. Dispatch keeps working on normal 911 and radio procedures meanwhile. Require isolated replay and [joint approval](part-2.md#3-how-would-you-define-ready-to-go-live-for-this-agency) before resuming. Assign follow-up work with deadlines.

| Stage | Ownership |
| --- | --- |
| 1-2 agencies | One 24/7 rotation. Severity tied to dispatch impact. Sev 1 is lost coverage on an active road or a wrong alert reaching officers. |
| 3-10 agencies | Tiered support. A managed provider or network operations center (NOC) handles feed and network outages first, and the platform rotation takes the rest. Runbooks per failure mode and blameless postmortems with owners and dates. |
| Beyond 10 | Rotations owned by each service (ingest, detection, core, delivery). An SLO review in every planning cycle and 20-30% of capacity reserved for reliability work. |

## 5. Explain how you would balance reliability improvements with the need to continue shipping product capabilities.

I would use three mechanisms. An error budget decides when reliability outranks features. Releases are staged, going to one camera group first. A fixed share of capacity goes to reliability work, 20-30% at scale.

Coverage loss has two causes, and only one should gate releases.

- **LENS-caused loss** (ingest, inference, platform) draws down the error budget. I would hold LENS to a tighter internal target, 99.5%, than the 99% coverage promised to the agency, so camera and network outages still fit inside that promise. At 99.5%, a camera scheduled around the clock has a [28-day error budget](https://sre.google/workbook/error-budget-policy/) of about **200 minutes**, which is 0.5% of 28 days, or about 7 minutes a day on average. The other 0.5% is left for camera and network outages. If a release burns the budget fast, pause its rollout. Once the budget is gone, only recovery and security fixes ship on that part of the system.
- **Source-caused loss** (camera, DOT network, cellular link) is reported and escalated to the owner, but freezing releases would not bring a DOT camera back. Rural cellular sites get their own, lower target, agreed per feed class before launch.

Features elsewhere keep shipping, but safety stops always win. A model that fails its quality gate, an alert reaching the wrong agency, a duplicate CAD incident or an unauthorized disclosure halts that [rollout](system-design.md#12-rollout) until it is fixed.

The platform decisions make the same trade. Managed services (EKS, MSK, RDS) keep the team on product work instead of running clusters. Edge processing goes only where links force it, because every edge site adds operations work. Capacity is one spare GPU worker in one active region. A second region holds only backup copies for disaster recovery, until a measured need justifies running there.

### Where does it run?

**Cloud.** I would host the core on AWS GovCloud (US). AWS signs CJIS Security Addendum agreements state by state, so the first check is whether this agency's state has one in place. Services run on EKS with Amazon MSK for Kafka and RDS for PostgreSQL in Multi-AZ. Evidence sits in S3 with Object Lock for legal holds and KMS keys per tenant, and dispatcher sign-in federates from the agency's identity provider. GPU workers run on G-family instances, and I would confirm the instance types available in GovCloud before sizing. I would revisit the choice if the state requires CJI to stay on premises, or if LENS already runs on another provider.

**Network.** Fiber sites send streams straight to the cloud over private connectivity (AWS Site-to-Site VPN, or Direct Connect where the agency has it). Rural cellular and microwave sites pull a lower-bitrate substream for inference, keep full-quality video in a local buffer for evidence, and upload clips store-and-forward. Each site gets a bandwidth budget, and the edge device is managed remotely through AWS Systems Manager, because the agency has minimal IT support.

Sizing, video decoding and snapshot cameras are covered in the [system design](system-design.md#10-reliability-capacity-and-cost).
