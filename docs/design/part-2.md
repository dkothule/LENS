# Part 2 · Product activation

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

LENS can detect conditions that come before crashes, such as a stalled car in a live lane or a wrong-way driver, but it cannot predict a crash. Leadership should hear that before go-live.

- **Questions.** The first is what "pre-accident" means to this agency. The rest are tagged by the requirement, architecture decision (CJIS hosting, edge or cloud, CAD mode) or risk (jurisdiction on state routes, union concerns, the CAD upgrade cycle) each one informs.
- **Highest risk.** The first live shift, because it is the first time a wrong alert can move an officer. Before it, I would bring the customer into five integration sessions and three rehearsals.
- **Ready to go live.** Measured coverage, miss rate and lead time on one camera group in shadow mode, and handling time timed in rehearsal, signed off by the dispatch supervisor and the LENS release owner, with 24/7 support and a written rollback trigger.

**Working assumptions.** The regional center serves the city 24/7. Operators sign in individually to the [LENS Console](system-design.md#review-and-handoff). Agency staff assign units in on-premises computer-aided dispatch (CAD). Start with [human approval](system-design.md#review-and-handoff) and verify each integration on the installed release.

## 1. What questions would you ask the client, and why? Organize so it's clear which requirements, architectural decisions, or risk each one informs.

Each question below is tagged by the requirement, architecture decision or risk it informs. The first one sets the rest.

### First question: what counts as a "pre-accident" condition?

The agency's goal is to dispatch officers before an accident occurs. LENS can detect conditions that often come before a crash. It cannot predict one. In the first meeting with leadership and dispatch, I would start with the agency's last live-lane stop: when did the first report arrive, when was a unit assigned, and would earlier video have changed the outcome? Then I would agree on the target conditions with them, because that list drives the models, the cameras that matter and the success measure.

| Condition | Signal | Notes |
| --- | --- | --- |
| Stalled or stopped vehicle in a live lane | Camera | The strongest case. Secondary crashes behind a stopped car are common and preventable. |
| Debris or a pedestrian on the roadway | Camera | Needs a shorter review deadline. |
| Wrong-way driver | Camera, possibly radar | Highest urgency. Usually state patrol territory, so routing matters. |
| Sudden queue on a high-speed road | In-road loop and radar speed sensors, confirmed by camera | Classic back-of-queue risk. Sensors see it first. |
| Ice, flooding or low visibility | Weather feed, camera | Usually a public works or DOT response, not a police dispatch. |

The roadway sensors belong here as a corroborating signal. A speed drop on a DOT road sensor can raise an alert's priority or point an operator at a camera. Because the portal's reliability is unknown, an alert never waits on it.

### Questions by what they inform

| Who I would ask | Question | Informs | Why it matters |
| --- | --- | --- | --- |
| Leadership and dispatch | Which pre-accident conditions matter most, in what priority order, and what miss rate and interruption volume are acceptable? | Requirement, risk | Sets models, priorities, thresholds and the go-live bar. Resets expectations if leadership expects prediction. |
| Dispatch supervisors | How many of the 30 operators work each shift? Who covers each road and overdue responses? | Requirement | Sizes the queue, names a backup, sets deadlines. |
| Regional center manager | Which other agencies share the center and the CAD instance? Who dispatches on state routes? | Architecture, risk | DOT cameras often watch state routes, which may be state patrol jurisdiction. Drives tenancy, routing and the shared-CAD identity rules in Part 4. |
| Officers, operators and union | What creates busywork or surveillance concerns? | Requirement, risk | Compare equivalent tasks, allow disputes, exclude personal identification and officer scoring. |
| City attorney or council staff | Does a surveillance-technology ordinance or council approval apply? Is a public use policy required? | Risk | Can block go-live regardless of technical readiness. |
| CAD vendor and administrator | Can this release search by location and time, attach evidence, prevent duplicate responses and authenticate status updates? When is the next upgrade? | Architecture, risk | Chooses standalone, read-only or bidirectional mode. An upgrade inside the pilot means starting standalone. |
| Security and CJIS officer | Will LENS store or process CJI once alerts link to CAD incidents? | Architecture | If yes, a CJIS-ready hosting region, the CJIS Security Addendum, fingerprint checks for LENS staff with access, MFA, FIPS 140-validated encryption and audit logging. |
| City, state DOT and providers | Who permits each feed? What formats, timestamps, PTZ control and polling limits apply? | Requirement, architecture | Inventory about 140 cameras, map gaps, choose edge or cloud per site, version lane calibration. |
| Network owner and managed provider | How do fiber, cellular and microwave links perform at peak? Who can fix an outage after hours? | Architecture, risk | Process at the edge only where links are too weak. With minimal agency IT, any edge device must be remotely managed with a named owner. |
| IT and identity administrators | Which identity provider do dispatchers use? Can they play evidence on their workstations? | Requirement, architecture | SSO and MFA integration, playback, revocation, protected Slack and email links. |
| Records and each party to the sharing agreement | Which data is restricted? Who authorizes use, holds and deletion? Does the agreement allow AI analysis and recording? | Requirement, risk | Approve access and retention for clips, buffers, copies and logs. |
| Records management system (RMS) administrator and DOT | Can RMS reports verify outcomes? How reliable and how fast is the sensor portal? | Requirement | Evaluation data and the corroborating sensor signal. |

Before using real data, have security review the [FBI CJIS Security Policy, §§1.2-1.3](https://le.fbi.gov/file-repository/cjis_security_policy_v6-1_20260625.pdf#page=22) and local controls. The state is unspecified. Records staff must confirm applicable retention and sharing rules.

## 2. Identify the one phase during deployment where you see highest risk? What example situations during integration and deployment would you pursue direct customer involvement, if any?

**The first live shift carries the most risk.** Feed onboarding is the phase most likely to slip, with 140 mixed and undocumented cameras. Shadow mode contains that risk, because each camera runs detection without alerting anyone until its results hold up. The first live shift has the highest impact, because it is the first time a wrong or late alert can move an officer. That holds even before CAD integration, since dispatchers act on alerts in the Console.

During integration I would bring the customer in for five working sessions.

- Dispatchers who know the roads validate lane calibration and camera coverage on a map.
- DOT and the camera providers walk the inventory with us, camera by camera.
- The CAD vendor runs a sandbox session on the installed release.
- The network provider surveys the rural cellular and microwave sites.
- Leadership, dispatch and a union representative set alert thresholds together.

Before the first live shift I would rehearse three situations with the customer, using replay footage in a test queue.

| Rehearsal | What we stage | What must happen |
| --- | --- | --- |
| **A 911 call races a CAD write** (dispatchers and the CAD vendor) | Before sending an approved alert to CAD, LENS searches for an existing incident at that spot, finds none and starts to create a CAD alert. In those seconds a driver calls 911 about the same car, and a call-taker opens an incident. | CAD ends with one incident and one response. If CAD cannot prevent the duplicate, LENS only attaches evidence to incidents that already exist. If LENS never hears back from CAD, it checks CAD before retrying. |
| **A shift handoff** (the dispatch supervisor) | Dispatcher A confirms a hazard and goes off shift before a unit is assigned. Dispatcher B takes over. The footage then shows the car rolling from the shoulder into a live lane. | B sees the alert at the top with "Hazard confirmed · Response unknown" and the original deadline. The lane change sends the same alert back for fresh review, instead of a stale notice going out or a second alert appearing. |
| **Things break** (IT and operations) | A rural feed freezes, another camera floods the queue with false alarms, and the CAD link drops. | Lost coverage shows on the map and pages on-call. The noisy camera goes back to shadow mode. Dispatch carries on with normal 911 and radio procedures. |

## 3. How would you define "ready to go live" for this agency?

| Decision | Evidence required |
| --- | --- |
| **Run silently** (shadow mode) | Approve data use and agree on [targets](part-3.md#1-what-reliability-and-performance-metrics-would-you-establish-to-understand-the-health-of-the-system), sample size and follow-up. Measure live feeds without operator alerts. Snapshot-only cameras stay silent until they pass their own acceptance, because they refresh too slowly for the 10-second target. |
| **Rehearse** | Use approved replay footage, test credentials, a separate queue and test recipients. Verify isolation, both review modes and the CAD safeguards: a 911 call between LENS's CAD search and its alert creation, a write whose reply is lost (reconcile before retrying), and a late status for incident 42 arriving after the alert closed, which must update only the agency whose incident 42 it is. Dispatchers also work matched cases with and without LENS, timed against the pre-go-live baseline. |
| **Go live** | The supervisor and LENS release owner approve one group before live exposure. Meet coverage, miss, detection, evidence, lead-time and workload limits. No net increase in handling time on the matched rehearsal cases, measured against a baseline taken before go-live. No duplicates, wrong attachments or unauthorized disclosures. Every shift signs off on training. Two weeks of hypercare with named LENS support on every shift, 24/7 support after that, and a written rollback trigger. |
| **Expand** | Both leads confirm [better assignment outcomes](system-design.md#12-rollout) on comparable shifts, with no rise in handling time on live calls, while retaining all limits. Extend inconclusive trials. |

**Pausing and resuming.** Either the dispatch supervisor or the LENS release owner can pause a faulty camera or a faulty destination, such as the CAD connector, without stopping the rest. LENS then hides any alert that reached the wrong agency or queue, keeps reviews that were already valid, and checks CAD for any write whose result is unknown before retrying it. The camera or destination comes back only after its fix passes on replay in the test queue and both leads approve.
