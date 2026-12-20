# Part 1 · Architecture and technical strategy

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

- I would judge the architecture by one outcome. The same dispatch team covers more roads and sends help sooner, even when nobody calls 911.
- Five components carry that outcome, joined by Kafka topics. They are the camera workers, the hazard tracker, the event and evidence core, the LENS Console and the delivery connectors. The agency's CAD stays the system of record for incidents and dispatch.
- In my first 30 days I would trace real alerts end to end, with dispatchers and with on-call, before changing anything. I would keep the camera connections that already work and keep a dispatcher approving alerts. If one camera misbehaves, one switch returns just that camera to shadow mode, where it keeps detecting but alerts no one.
- Expansion stays cheap when a new agency is data, a new source is an adapter and a new hazard is a model plus policy. The pipeline is event-driven, with Kafka as the backbone so a new rule can be tested on replay.

**Working assumptions.** Dispatchers and a backup use the LENS Console to review one shared queue per coverage area. The agency's computer-aided dispatch system (CAD) owns incidents, assignments and closure. The installed interfaces, staffing, costs and failure rates need verification. Much of my picture of the current system is inferred from the public [CHP pilot demo by Captain Andrew Gregg](https://youtu.be/KrY2NVJ2eno?t=60).

I am joining a system that already runs in production, so my first job is to learn it, not redesign it. The component list below is my working model from the system overview. I read the overview's "web-based CAD interface" as LENS's own operator interface, which I call the LENS Console, separate from the agency's CAD, which owns incidents and dispatch. The technology choices I mention later describe what I would expect or propose. I would confirm them against the existing code and runbooks first.

[CHP Captain Andrew Gregg](https://youtu.be/KrY2NVJ2eno?t=60) describes having roughly 300 cameras and too few people to watch them continuously. I would judge LENS by whether the same team can cover more roads and send help sooner, even when nobody calls.

## 1. What are the most important architectural components, dependencies, and system boundaries?

| Component | Responsibility and dependency |
| --- | --- |
| 1. Camera workers | Connect approved streams or snapshots on site or in the cloud. A Python worker prepares frames with OpenCV and runs the detector with TensorRT. Track the last fresh frame analyzed, because a connected camera can still be frozen. Compare TensorRT with the PyTorch baseline on eligible GPUs. |
| 2. [Hazard tracker](system-design.md#alert-path) | Reads detections from Kafka, keyed by tenant and camera. It follows each camera's vehicles against calibrated lanes and decides when a stop is a hazard. Track state lives here, so GPU workers stay stateless. |
| 3. [Event and evidence core](system-design.md#6-architecture) | The core accepts observations from the tracker over gRPC, combines them into one alert and publishes versioned updates. Check permissions and the current version before saving a decision. |
| 4. [LENS Console](system-design.md#review-and-handoff) | Dispatchers see the highest-priority alerts first, with a confidence band, check the location and video, then confirm, reject or reclassify the hazard. Unfinished reviews and pending responses stay visible across shifts. |
| 5. [Delivery connectors](system-design.md#6-architecture) | Modules in the core service. Connectors read approved deliveries from Kafka, one consumer group per destination, each with its own retries. CAD can receive alerts or attachments. Slack and email link to the alert in the console. |

Start with [human approval](system-design.md#review-and-handoff), then earn autonomy. When shadow data shows a hazard type and camera group meeting the agreed limits, the agency can switch it to `selective`. LENS then sends notices without waiting for review, including a CAD alert where the vendor prevents duplicates, as long as confidence is high, evidence is fresh and the location is reliable. Anything uncertain still goes to a dispatcher. Only agency staff dispatch units.

### System boundaries

| Boundary | Owned by | What crosses it | What I would verify |
| --- | --- | --- | --- |
| Camera to ingest | DOT, city or a third-party streaming gateway | Video streams or snapshots, capture time | Who grants access, stream format and cadence, whether recording is permitted |
| Agency network to LENS | Agency IT and network provider | Video or extracted detections, operator sessions | Private connectivity, bandwidth per site, who fixes an outage at 3 AM |
| LENS to CAD | CAD vendor and agency | Incident search, alert creation, attachments, status callbacks | Which calls the installed release supports, duplicate protection, authentication |
| LENS to people | Agency identity provider | Sign-in, alerts in the Console, protected links in Slack and email | SSO and MFA, who provisions and revokes access |
| CJIS zone | Agency, under CJIS Security Policy | Anything linked to a CAD incident | Whether LENS data becomes CJI, which sets hosting, staff screening and audit |

LENS owns alerts, reviews, evidence references, feed health and reports. The agency owns incidents, dispatch, identity and the network. Third parties own the cameras and the DOT sensor portal.

### Frameworks and standards

The frameworks and standards I would lean on:

| Framework | How I would use it |
| --- | --- |
| [C4 model](https://c4model.com/) | Context and container views ([design Figures 1-2](system-design.md#6-architecture)) to agree on boundaries with the team and the agency. |
| Architecture decision records | One page per decision, with the alternative rejected, so the next engineer knows why. |
| [Google SRE](https://sre.google/workbook/implementing-slos/) SLOs and error budgets | Decide when reliability work outranks features (Part 3). |
| STRIDE threat modeling | Walk each trust boundary above for spoofing, tampering and disclosure. |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook) | Govern model evaluation, release and rollback. |
| [CJIS Security Policy](https://le.fbi.gov/file-repository/cjis_security_policy_v6-1_20260625.pdf) | The compliance baseline for anything linked to a CAD incident. |

## 2. Where would you focus your initial investigation, and what assumptions would you want to validate?

I would sit with dispatchers through a shift change and trace a useful alert, a dismissal and a missed stop.

| Assumption | How I would test it |
| --- | --- |
| No alerts means no hazards. | Compare the minutes each camera should have been analyzed with the minutes it was. Then review footage from randomly chosen roads and times, not only alerted ones, to find stops LENS missed. |
| LENS buys time. | Compare playable evidence with the first independent report. Measure assignment from hazard onset and [extra work](part-3.md#1-what-reliability-and-performance-metrics-would-you-establish-to-understand-the-health-of-the-system) when nobody reports it. |
| One alert survives a handoff. | A confirms and signs out before assigning help. B should see "Response unknown" and the original deadline. |
| CAD saves work. | Insert a 911 call between lookup and creation. Require one response and no added handling time on equivalent calls. Disable creation if the vendor cannot prevent duplicates. |
| More cameras are affordable. | Test reconnects and slow providers. Measure queue delay, cost per covered camera-hour and impact on other agencies. |
| The team knows where alerts are lost. | Read the last six months of incident postmortems and pager history. Rank failure classes by count and by dispatch impact. |
| Detection quality is known per camera. | Pull precision and misses by camera, time of day and weather. Find the cameras that produce most false alerts. |
| Releases are safe to roll back. | Review deploy frequency, rollback history and how a model, calibration or config change reaches production. |
| Tenants are isolated today. | Trace one agency's data through storage, logs and notifications. Check a reconnect storm at one agency against another's latency. |
| The cost per camera is understood. | Break compute, storage, network and support down per covered camera-hour. |

I would also sit with on-call for a week, the same way I would sit with dispatch.

## 3. What aspects of the current architecture would you preserve, change, or simplify?

- **Preserve** working camera connectors, human approval before outbound notices, and CAD as the system of record. These already earn trust with dispatchers and the vendor, and replacing them buys nothing in the first year.
- **Change** two things. First, make the event core the single source of truth, with versioned alert updates that the Console, delivery and reports all read. A review decision then always refers to the exact facts the dispatcher saw. Second, separate feed health from detection so a frozen camera shows as lost coverage, not as a quiet road.
- **Simplify** recovery and configuration. A faulty camera goes back to shadow mode with one switch while healthy feeds stay live. Agency review policy and thresholds become configuration, not a deployment.

## 4. How would you design for future expansion to additional agencies, data sources, and safety use cases without overengineering the platform prematurely?

| Request | What changes | What stays shared |
| --- | --- | --- |
| Another agency | Credentials, [permissions](part-4.md#how-does-sharing-work), coverage, retention and [CAD integration](system-design.md#cad-integration). | Console, queue, evidence controls, audit and delivery. |
| Road sensors | A connector supplies readings, location, time and uncertainty. | Source health, event identity and evidence references. |
| Another safety use case | A pedestrian or wrong-way driver needs different detection rules and a shorter review deadline. | Inference runtime, review history and notifications. |
| Another safety domain: manufacturing or construction | A domain pack with its own models, zone geometry, hazard rules and system of record (an EHS or site safety system instead of CAD). Plants and sites usually keep video on site. | The whole platform, including ingest, inference runtime, event core, review queue, evidence controls, naming and delivery. |

LENS stays advisory in every domain. A certified safety system handles anything that must stop a machine in milliseconds.

The mechanism that keeps this cheap is that onboarding an agency is data in the registry, a new source is an `IngestAdapter`, a new CAD is a `DispatchAdapter`, and a new hazard is a model plus policy. I would extract an adapter interface only after the third concrete case.

I would use Kafka as the backbone for replay, not throughput, since PostgreSQL could carry the pilot. The topics keep every detection and alert revision in order, so a new calibration, tracking or dwell rule runs on the same replay before it goes live, and replay is hard to add later. A new detector needs images, so it runs in shadow mode on live feeds. The topic in front of the tracker also lets GPU workers batch across cameras and fail over without losing track state. If MSK cost outweighs that at pilot scale, I would start on the PostgreSQL outbox and move detections to Kafka when replay testing begins. What I would hold back is anything without a consumer yet. One Kafka cluster, three topics, one region. Rust, a reporting assistant or a second region each needs a measured reason.
