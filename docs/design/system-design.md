# LENS Detect · System design

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com) · Proposed design · December 2026

This is the target architecture I infer from the system overview. [Part 1](part-1.md) covers how I would check it against the running system and move toward it step by step.

## 1. Overview

Traffic management and dispatch centers have hundreds of cameras and too few people to watch them continuously. [CHP describes roughly 300 cameras](https://youtu.be/KrY2NVJ2eno?t=60) in that situation. A car stopped in a live lane is often reported late, by a 911 caller or a passing unit, or not at all.

LENS Detect watches those feeds, detects hazards and shows a dispatcher the location and playable video within ten seconds. The dispatcher decides what to do, and the agency dispatches through its own CAD system.

**Success** means the same team covers more roads and help is assigned sooner, including for hazards nobody reports.

## 2. Goals and non-goals

**Goals**

- Detect hazards such as stopped vehicles, debris, pedestrians and wrong-way drivers on approved camera feeds.
- Show the dispatcher a location and playable evidence within 10 seconds of onset.
- Make lost coverage visible, so a frozen or moved camera never looks like a quiet road.
- Serve several agencies on one platform, each isolated and in control of its own policy.
- Keep the core domain-neutral, so manufacturing and construction safety can reuse it with their own models, zones and system of record.

**Non-goals**

- LENS does not dispatch units or replace CAD. CAD stays the system of record for incidents.
- LENS does not predict crashes. It detects conditions that often come before them.
- LENS does not identify people or vehicles. No facial recognition, no license plates, no officer scoring.
- LENS does not record or train on video without explicit rights from the camera owner.
- LENS is advisory, not a safety-rated control. It never replaces an interlock, light curtain or emergency stop.

## 3. Requirements

| Area | Requirement |
| --- | --- |
| Ingest | Read streams and snapshots from mixed camera types, and track the age of the last frame analyzed per camera. |
| Detection | Detect and track hazards per camera against calibrated lanes. Merge repeated sightings into one alert. |
| Review | A shared queue per coverage area. Each agency chooses whether alerts need human approval before notices go out. |
| Delivery | Send approved alerts to Slack and email, and to CAD where the installed release supports it. A failure in one destination never blocks another. |
| Evidence | Attach a snapshot and short clip where the camera owner allows it, with retention, holds and revocation. |
| Latency | Location and playable video within **10 s** of onset for 95% of verified stops on streaming cameras. |
| Coverage | Fresh analysis for **99%** of each camera's scheduled minutes, with gaps shown by road. Rural cellular feeds get their own target, agreed before launch. |
| Security | CJIS-compliant hosting, identity federation with the agency, full audit of every review and action. |
| Scale | 140 cameras for the first agency, growing to several agencies without redesign. |

## 4. Assumptions

- Agencies authorize specific streams or snapshots. Recording, export and training rights are not assumed.
- One center monitors each road and direction. Dispatchers and a backup work from one shared queue.
- Agency staff decide whether to dispatch. CAD owns incidents, assignments and closure.
- Full CAD integration (search, alert creation, attachments, status callbacks) is verified per installed release. Until then, LENS runs standalone or read-only.
- The pilot can align clocks and observe hazards independently, so misses and lead time can be measured.
- Detector scores can be calibrated into confidence bands per camera, using footage labeled during shadow mode. Priority comes from agency policy, not from the model.
- Targets, costs and sizing here are planning estimates to replace with measured data.
- Much of the current-system picture is inferred from the public [CHP pilot demo by Captain Andrew Gregg](https://youtu.be/KrY2NVJ2eno?t=60).

## 5. Dependencies

| Dependency | Owner | LENS uses it for | If it fails |
| --- | --- | --- | --- |
| Cameras and streaming gateways | State DOT, city, third parties | Video and snapshots | Coverage loss is shown on the map and paged. Alerts on that camera show "Current conditions unknown." |
| CAD | Agency and CAD vendor | Incident search, alert creation, status | LENS keeps working. Dispatchers act in CAD directly and record the outcome in LENS. |
| Identity provider | Agency | Dispatcher sign-in | Agency fallback procedures. No local accounts. |
| Agency network (fiber, cellular, microwave) | Agency and network provider | Moving video to LENS | Weak sites process at the edge and send only detections and clips. |
| DOT sensor portal | State DOT | Corroborating speed data | Ignored. Alerts never wait on it. |
| AWS GovCloud (EKS, MSK, RDS, S3) | LENS on AWS | Hosting | Multi-AZ. Dispatch falls back to normal 911 and radio. |
| Slack and email | Agency | Notifications with links back to LENS | Retried per destination. The Console is unaffected. |

## 6. Architecture

LENS sits between cameras the agency does not own and a CAD system it must not replace. LENS owns alerts, reviews, evidence references, feed health and reports. The agency owns incidents, dispatch, identity and the network.

**Figure 1 · System context (C4 level 1).** LENS as a single system, with the people who use it, the systems it depends on and where data crosses into the agency.

```mermaid
flowchart LR
    subgraph TP["Third parties"]
        CAM["<b>DOT and city cameras</b><br/>[External system]<br/>Streams and snapshots, mixed formats"]
        SEN["<b>DOT sensor portal</b><br/>[External system]<br/>Loop and radar speed data"]
    end
    LENS["<b>LENS Detect</b><br/>[Software system]<br/>Detects road hazards on camera feeds and turns them into reviewed alerts"]
    subgraph AG["Agency · CJIS zone"]
        DSP["<b>Dispatchers</b><br/>[Person]<br/>Verify hazards and decide whether to dispatch"]
        SUP["<b>Shift supervisor</b><br/>[Person]<br/>Watches coverage and the shared queue"]
        CAD["<b>CAD</b><br/>[External system]<br/>Incidents, dispatch and closure"]
        IDP["<b>Identity provider</b><br/>[External system]<br/>Sign-in, e.g. Entra ID or Okta"]
    end
    SLK["<b>Slack and email</b><br/>[External system]<br/>Notices with links only"]
    CAM -->|Video and snapshots| LENS
    SEN -.->|Corroborating speed data| LENS
    DSP -->|Reviews alerts and evidence| LENS
    SUP -->|Monitors coverage and handoff| LENS
    LENS -->|Signs users in| IDP
    LENS <-->|Incident search, alerts, status| CAD
    LENS -->|Sends notices| SLK
    DSP -->|Dispatches units| CAD
    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef ext fill:#546270,color:#fff,stroke:#384653
    class DSP,SUP person
    class LENS system
    class CAM,SEN,CAD,IDP,SLK ext
```

Drawn in [C4](https://c4model.com/) notation. Dark blue is a person, blue is LENS, grey is an external system.

LENS is an event-driven pipeline. Kafka is there for replay and stateless GPU workers, not throughput. Every detection and alert revision can be replayed against a new calibration, tracking or dwell rule, and track state stays in the tracker. A new detector needs images, so it runs in shadow mode on live feeds instead. gRPC is used where a caller needs an answer before it continues. Video never goes on a topic.

**Figure 2 · Containers (C4 level 2).** How a camera observation reaches the dispatcher, how the Console plays a clip and where approved notices go.

```mermaid
---
config:
  flowchart:
    padding: 8
    rankSpacing: 26
    nodeSpacing: 40
---
flowchart LR
    CAM["<b>DOT and city<br/>cameras</b><br/>[External system]"]
    DSP["<b>Dispatchers</b><br/>[Person]"]
    subgraph LN["LENS Detect · GovCloud and edge"]
        CW["<b>Camera workers</b><br/>[GPU service]"]
        KAF[("<b>Kafka</b><br/>[MSK]")]
        TRK["<b>Hazard tracker</b><br/>[Service]"]
        CORE["<b>Event and<br/>evidence core</b><br/>[Service]<br/>API, relay,<br/>connectors"]
        DB[("<b>PostgreSQL</b><br/>[RDS]")]
        CON["<b>LENS Console</b><br/>[Web app]"]
        S3[("<b>S3</b><br/>[Object storage]")]
    end
    CAD["<b>CAD</b><br/>[External system]"]
    SLK["<b>Slack and email</b><br/>[External system]"]
    CAM -->|Feeds| CW
    CW -->|lens.detections| KAF
    KAF -->|lens.detections| TRK
    TRK -->|Observation| CORE
    CW -->|Clip ready| CORE
    DB <-->|Read/write| CORE
    CORE -->|Outbox<br/>relay| KAF
    KAF -->|lens.alerts<br/>lens.delivery| CORE
    CORE <-->|watchAlerts<br/>getEvidence<br/>Reviews| CON
    CW <-->|Clips<br/>Models| S3
    CON -->|Clip via<br/>short-lived link| S3
    CON <-->|Review| DSP
    CORE <-->|Search, create<br/>and status| CAD
    CORE -->|Links only| SLK
    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#1168bd,color:#fff,stroke:#0b4884
    classDef ext fill:#546270,color:#fff,stroke:#384653
    class DSP person
    class CW,TRK,CORE,CON,KAF,DB,S3 container
    class CAM,CAD,SLK ext
```

Blue boxes are what LENS deploys, cylinders are managed AWS stores, and topic names are on the arrows. Camera workers and the tracker deploy on their own because they scale differently. Camera workers scale with cameras on GPUs, and the tracker holds track state per camera. The core is one service hosting the API, outbox relay and delivery connectors. It commits each alert with its pending notices in PostgreSQL, relays them to Kafka and streams updates to the Console, which dispatchers open in a browser. For playback, the core checks the dispatcher's tenant and grants, then returns a short-lived link to the clip in S3. Video never goes on a topic.

| Component | Responsibility |
| --- | --- |
| Camera workers | Decode and sample frames with OpenCV, run the detector with TensorRT, buffer clips where allowed, report frame age. |
| Hazard tracker | Follow each camera's vehicles against calibrated lanes and decide when a stop is a hazard rather than congestion. |
| Event and evidence core | Merge observations into one alert, apply agency policy, record reviews, and write the alert and its pending notices in one transaction. |
| LENS Console | The dispatcher's queue. Verify video, confirm or reject, and see the agency's response across shifts. |
| Delivery connectors | Modules in the core service. One consumer group per destination (CAD, Slack, email), each with its own retries, worker pool and timeout, so a CAD timeout cannot stall reviews or Slack. |

Reports and evaluation run as jobs that read `lens.alerts`, outside the alert path.

The tracker, Console and connectors share one API, scoped to the caller's tenant: `submitObservation` from the tracker; `listAlerts`, `watchAlerts`, `getEvidence`, `recordReview` and `recordResponse` for the Console; and `searchIncidents`, `createAlert`, `attachEvidence` and `incidentStatus` for CAD.


**Platform and domain packs.** Traffic safety is the primary domain. Manufacturing and construction are the two domains the platform is shaped to support next. The shared platform (ingest, inference runtime, tracker framework, event core, review queue, evidence controls, naming, isolation and observability) stays the same. A domain pack supplies the rest.

| Domain pack | Traffic (primary) | Manufacturing | Construction |
| --- | --- | --- | --- |
| Hazards | Stopped vehicles, debris, pedestrians, wrong-way drivers | Forklift and pedestrian near-misses, people in robot or press zones, blocked exits | People in equipment swing radius or under suspended loads, unprotected edges |
| Geometry | Lanes and road segments | Fixed zones and aisles | Site zones that change as work moves |
| System of record | CAD | EHS incident system | Site safety management system |
| Compliance and hosting | CJIS, cloud with edge where links are weak | OSHA 1910, OT security, on-site edge | OSHA 1926, edge in a site trailer with cellular backhaul |

| Topic | Key | Why it is a topic |
| --- | --- | --- |
| `lens.detections` | Tenant + camera | Replays every detection for a new calibration, tracking or dwell rule. Camera workers stay stateless, and the key sends each camera to one tracker in capture order. |
| `lens.alerts` | Tenant + alert | Every revision of an alert, in order, for the Console, reports and replay. |
| `lens.delivery` | Tenant + alert | Each destination reads at its own pace without another poller on the alerts table. A slow CAD connector cannot delay Slack. |

Every resource has a permanent, domain-neutral name scoped to its owning tenant, described in [Part 4](part-4.md#1-design-a-namespace-schema-for-three-government-agencies-operating-at-the-state-county-and-city-levels).

## 7. Key flows

### Alert path

A car stops in a live lane. The times are deadlines from the first stationary frame.

| By | Stage | What happens |
| --- | --- | --- |
| 5 s | 1. Detect | The camera worker detects the vehicle and publishes to Kafka. The tracker confirms it has stayed stopped past the three-second dwell rule, outside normal congestion. |
| 7 s | 2. Save | The tracker sends the observation to the core over gRPC. The core opens or updates one alert and commits it. The first clip is packaged in parallel. |
| 10 s | 3. Show | The alert appears in the Console with the lane and playable video. |

Most of the first five seconds is the dwell rule, not compute. Decoding and inference take milliseconds per frame on a GPU.

### Review and handoff

Every alert appears in the shared queue at once, sorted by priority and then by time left before its review deadline. Each agency picks one of two review modes.

| Mode | Outbound notices to CAD, Slack and email |
| --- | --- |
| `review_all` (default) | Only after a dispatcher confirms. |
| `selective` | Automatic for high-confidence alerts on hazards and camera groups the agency has tested in shadow mode. Anything uncertain goes to review. |

Approval is tied to the facts the dispatcher saw. If the lane or risk changes before a notice is sent, the notice waits for fresh approval on the same alert. A clearer clip does not.

Each alert carries `tenant_id`, `event_id`, `revision`, `hazard_type`, `confidence`, `priority`, `review_deadline`, `review_version`, `policy_version` and `response_status`. Every edit advances the revision. Approval binds to the review version, which changes only on a material change. The first valid decision wins, and other reviewers see it.

**Confidence and priority are separate.** Confidence is how sure LENS is. The tracker combines the detector's score with dwell, consistency across frames and image quality, and the Console shows it as high, medium or low. Priority is how bad the hazard is. Agency policy sets it from the hazard type, the lane and the road speed, and corroborating sensor data can raise it. Each priority has a review deadline, and a critical alert is pinned with a sound and goes to the backup if nobody picks it up in time. A high-priority alert with low confidence goes to the top of the queue for a quick human check, never out automatically.

**Figure 3 · Alert lifecycle (supplementary state diagram).** When notices can go out, and what sends an alert back to review. `OPEN` means notices were released automatically. Each destination still confirms its own delivery.

```mermaid
---
config:
  state:
    nodeSpacing: 30
    rankSpacing: 30
    padding: 4
---
stateDiagram-v2
    direction LR
    [*] --> DETECTED
    DETECTED --> OPEN : Selective,<br/>tested
    DETECTED --> PENDING_REVIEW : review_all or<br/>uncertain
    OPEN --> CONFIRMED
    OPEN --> REJECTED
    OPEN --> RESOLVED
    PENDING_REVIEW --> CONFIRMED
    PENDING_REVIEW --> REJECTED
    CONFIRMED --> RESOLVED
    OPEN --> PENDING_REVIEW : Material<br/>change
    CONFIRMED --> PENDING_REVIEW : Material<br/>change
    REJECTED --> PENDING_REVIEW : Material<br/>change
```

The same stop seen in consecutive frames or overlapping cameras merges into one alert. A dismissed stop that hasn't changed never interrupts again, even after a reconnect or a new tracker ID. A different vehicle gets a new alert.

Confirming a hazard does not mean help is coming. The Console shows "Hazard confirmed · Response unknown" until CAD or a dispatcher records the agency's decision, and the alert stays visible across shift changes until then.

### CAD integration

Each agency starts with the simplest mode its CAD supports.

| Mode | How it works |
| --- | --- |
| Standalone | Dispatchers act in CAD and record the outcome in LENS. No CAD API needed. |
| Read-only | LENS shows the matching CAD incident and its status beside the alert. |
| Bidirectional | LENS attaches evidence to a matched incident, and creates a CAD alert only if the vendor prevents a second response when a 911 call arrives at the same moment. This is the revisit case in [Key decisions](#8-key-decisions). |

## 8. Key decisions

| Decision | Alternative rejected | Why | Revisit if |
| --- | --- | --- | --- |
| CAD stays the system of record. | LENS creates CAD incidents or alerts by default. | A 911 call can arrive between a CAD search and a LENS write, creating two responses to one car. | The vendor proves duplicate protection. |
| Human approval by default. | Automatic notices from the start. | Alert fatigue and false-alarm floods. Trust is earned per camera group with shadow data. | Shadow results meet the agreed limits. |
| One shared queue per area, review separate from response. | Alerts owned by an operator and transferred at shift change. | Review found that "Confirmed" can be read as "help is coming," and that transfers add states without adding safety. | A center splits coverage by desk. |
| Kafka as the backbone, three topics. gRPC where a caller needs an answer. | One application and a database, Kafka later. | Throughput isn't the reason, since PostgreSQL could carry the pilot. `lens.detections` and `lens.alerts` keep every detection and alert revision in order, so a new tracking or dwell rule runs on the same replay before it goes live. GPU workers stay stateless, so they batch across cameras and fail over without losing track state. | MSK costs more than replay is worth at pilot scale. Then I start on the PostgreSQL outbox and move detections to Kafka when replay testing begins. |
| Slack and email carry links only. | Approve from Slack. | Two approval paths conflict, and footage would leave the controlled system. | A channel matches the Console's identity and audit. |
| AWS GovCloud, edge only where links force it. | Edge everywhere. | About 248 Mb/s for 140 cameras is fine on fiber, not on cellular. The agency has minimal IT. | The state requires CJI on premises. |
| Coverage measured at the last fresh frame. | Connection up or down. | A frozen or panned camera looks healthy to a socket. | Never. |
| Flat tenant IDs, one per agency, with a directory of aliases. | A state, county, city path. | Cities span counties and two agencies on one CAD both have incident 42. | Never, for identity. |

## 9. Security and compliance

- **CJIS.** Host on AWS GovCloud under the state's CJIS Security Addendum. MFA, FIPS 140-validated encryption, screened staff with access, and audit logs for every read and action.
- **Identity.** Dispatchers sign in through the agency's identity provider, and LENS stores no passwords. The registry keeps each user under one home tenant, keyed by the provider's issuer and subject, with roles mapped from the agency's groups. Users are never shared across tenants. Provisioning by SCIM (System for Cross-domain Identity Management) removes access as soon as the agency disables someone. Every API call checks the caller's agency, role and grants.
- **Isolation.** The tenant ID scopes storage, database rows, Kafka keys, logs and notifications ([Part 4](part-4.md#sharing-how-a-city-uses-a-state-camera)).
- **Evidence.** Stored only where the camera owner permits, with retention, legal holds and revocation honored, including in backups.
- **Exposure.** Slack and email carry protected links, never footage. Metric and log labels carry the tenant and an opaque camera ID, never event IDs, CAD numbers, caller details or footage.

## 10. Reliability, capacity and cost

For 140 cameras, assume 100 streams at 2 Mb/s and 15 frames/s sampled at 2 frames/s, plus 40 snapshot cameras at a worst case of one 150 kB snapshot/s. That requires **248 Mb/s** before overhead, **1,500** decoded video frames/s and **240** inference inputs/s.

Each GPU worker handles about 100 inference inputs/s, run at no more than 70% so spikes don't add delay. Four workers carry the load and a fifth covers one failure. If an AWS zone fails during the pilot, its cameras show as lost coverage and on-call is paged while replacement workers start in the other zone. Test reconnects and peak alerts together. Compare GPU instance types on latency and cost per covered camera-hour at the same recovery target. Keep restricted or bandwidth-heavy feeds on site.

**Decode.** Decoding is often heavier than inference. 100 streams at 15 frames/s is 1,500 decoded frames/s to get 240 inference inputs/s. I would use the GPU's hardware video decoder (NVDEC), ask cameras for a second, lower-rate stream at 2 frames/s, or one with only full keyframes, where they support it, and size decoder capacity per GPU alongside inference.

**Snapshots.** Many DOT still cameras refresh every 30 seconds to 2 minutes, not every second. They cannot meet a 5-second detection target. I would tier cameras into streaming and snapshot groups with separate targets, and recompute bandwidth at the real cadence.

The failures that matter most are a frozen feed, a panned or zoomed camera, a false-alarm flood, a lost CAD reply and an unanswered urgent alert. Each has a defined response, and a faulty camera goes back to shadow mode with one switch while healthy feeds stay live. Failure modes and the error-budget policy are in [Part 3](part-3.md).

**Disaster recovery (DR).** Multi-AZ covers a zone failure. For a region failure, database snapshots and permitted evidence are copied to a second GovCloud region, and LENS is restored there. The agency agrees the recovery time objective (RTO) and recovery point objective (RPO). Detections in flight are lost, which is acceptable because LENS is advisory and dispatch falls back to 911 and radio.

Cost is tracked per covered camera-hour. Under load, reporting and evaluation pause before live coverage does.

## 11. Observability and operations

- **Tracing.** OpenTelemetry follows each alert from frame to playback, through gRPC calls and Kafka headers.
- **Metrics.** Prometheus tracks frame age, dropped frames, inference time, consumer lag and time to playable video. Grafana compares them by stage and release.
- **Paging.** The service-health measures in Part 3 page the on-call rotation: lost coverage, latency over budget, consumer lag, Console failures and uncertain CAD writes. A wrong alert reaching officers is a Sev 1 incident. Ownership grows from one rotation to tiered support as agencies are added ([Part 3](part-3.md#4-how-would-you-approach-observability-incident-response-and-operational-ownership-as-the-system-grows)).

## 12. Rollout

| Stage | Focus | Exit test |
| --- | --- | --- |
| Now · 1-2 agencies | Confirm and harden camera workers, tracker, core, connectors and Console on EKS with MSK, PostgreSQL and S3. | One camera group meets the live criteria with existing staff. |
| Next · 3-10 agencies | Ingest and CAD adapters where they differ. Automated calibration and evaluation. | Operations onboards cameras without an ML engineer. |
| Later | Rust for the frame loop if profiling shows it dominates. A LangGraph report assistant if an agency approves it. | Each change improves latency, cost or workload on the same replay. |

Each agency goes live in four steps: shadow mode on live feeds, an isolated rehearsal, one live camera group signed off by the dispatch supervisor and the LENS release owner, then expansion. Go-live criteria are in [Part 2](part-2.md#3-how-would-you-define-ready-to-go-live-for-this-agency). Either lead can pause a faulty camera or destination at any time. A model that fails its quality gate, an alert reaching the wrong agency, a duplicate CAD incident or an unauthorized disclosure stops the rollout until it is fixed.

### Engineering organization

I would grow the team around whatever starts slowing delivery. With one agency, engineers stay close to dispatchers, onboarding and production incidents. As agencies are added, onboarding becomes repeatable and service ownership becomes clearer.

| Stage | Engineering priorities | Team and ownership | Signal to change |
| --- | --- | --- | --- |
| Now · 1-2 agencies | Baselines, a hardened alert path, measured detection quality and lessons from live shifts. | One team with named owners for ingest, detection, the event core and integrations. One shared 24/7 rotation. Engineers join onboarding and incident reviews. | Onboarding or support work delays product work. |
| Next · 3-10 agencies | Repeatable onboarding: automated calibration checks, deployment, evaluation and rollback, with adapters only where integrations differ. | Dedicated owners for deployment and integrations. A network operations center takes feed and network issues first. Engineering keeps product reliability and complex incidents. | Teams queue behind the same services, or the shared rotation lacks the context to resolve incidents quickly. |
| Later · beyond 10 agencies | Platform reuse, tenant isolation, capacity and cost per covered camera-hour. | Teams own detection, the platform and agency integrations end to end, each with its own roadmap, SLOs and on-call. | Ownership is revisited as load, customer needs and delivery bottlenecks change. |

The agency counts are planning assumptions. Onboarding time, engineering hours spent on support, incident frequency, delivery lead time and cost per covered camera-hour decide when the team changes. One roadmap covers reliability, customer outcomes and delivery, and every incident or difficult onboarding ends with a decision on what to fix, automate or simplify before the next agency.

## 13. Risks

| Risk | Mitigation |
| --- | --- |
| Duplicate response when a 911 call races a CAD write | Create CAD alerts only with vendor duplicate protection. Otherwise attach to a verified match. |
| Alert fatigue or a false-alarm flood | Human approval by default, per-camera shadow mode, thresholds set with dispatch and the union. |
| A camera is moved or frozen and coverage silently drops | Coverage measured at the last fresh frame. View changes suspend detection on that camera. |
| An approval goes stale before the notice is sent | Approval tied to the facts reviewed. Material changes need fresh approval. |
| The next shift assumes help is coming | "Response unknown" shown until the agency records a decision. |
| Sharing agreements limit recording or analysis | No rights assumed. Each feed and grant is verified before use. |

## 14. Open questions

- Which pre-accident conditions does the agency care about most?
- What does the installed CAD release support, and when is its next upgrade?
- Does the state have a CJIS agreement covering AWS GovCloud?
- Which cameras expose a PTZ position API?
- Which GPU instance types does GovCloud offer in the target region?
- Who dispatches for hazards on state routes?

## 15. Glossary

| Term | Meaning |
| --- | --- |
| Alert | One hazard episode for one owning agency, supported by one or more camera observations and revised as facts change. Resource names call it an event. |
| CAD | Computer-aided dispatch, the agency's system for incidents and unit assignment |
| CJIS, CJI | FBI Criminal Justice Information Services policy, and the data it protects |
| Confidence | How sure LENS is that a hazard is real, calibrated per camera |
| DOT | Department of Transportation, which owns most highway cameras and sensors |
| Dwell rule | How long a vehicle must stay stopped before it counts as a hazard |
| FIPS | Federal Information Processing Standards. FIPS codes identify states, counties and cities. FIPS 140 validates encryption |
| Identity provider | The system that signs people in for an organization, such as Microsoft Entra ID or Okta |
| ORI | Originating Agency Identifier, the code the FBI assigns to each law-enforcement agency |
| Outbox | A table written in the same transaction as the alert, then published to Kafka |
| Priority | How urgent a hazard is, set by agency policy, with a review deadline per level |
| PTZ | Pan, tilt, zoom, a camera an operator can move |
| Shadow mode | Running detection on live feeds without alerting anyone |
