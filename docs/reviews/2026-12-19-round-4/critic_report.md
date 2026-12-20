# Critic review · Stage 7

Three reviewers independently read all five documents. The design and structural reviews used the feature specification standard. The style review tested wording against the evidence in the documents. Severities below are the individual assessments before consolidation. S means the system design and P1–P4 are the four parts.

## Design

| ID | Severity | Evidence | Finding and action |
| --- | --- | --- | --- |
| D1 | Blocker | [S 107](../../design/system-design.md), [S 174](../../design/system-design.md), [S 247](../../design/system-design.md), [P1 93](../../design/part-1.md), [P4 108](../../design/part-4.md) | A new detector cannot run on prior detections alone. Use independently labeled, authorized footage or live shadow comparison. Reassess the pilot broker against the remaining replay benefits. |
| D2 | Major | [S 127–130](../../design/system-design.md), [S 174](../../design/system-design.md), [S 226](../../design/system-design.md), [P3 103](../../design/part-3.md) | Old observations can arrive after new ones. Define freshness, source sequence and safe restart behavior. Test a tracker change during dwell and a late upload after recovery. |
| D3 | Major | [S 136](../../design/system-design.md), [S 148](../../design/system-design.md), [S 255–259](../../design/system-design.md), [P4 108–113](../../design/part-4.md) | The direct clip link can remain valid after permission changes. Define the allowed delay, audit who obtained access and test a copied URL during a hold. Check current rights on each request where immediate enforcement is required. |
| D4 | Major | [S 175–176](../../design/system-design.md), [S 203–223](../../design/system-design.md), [P3 67](../../design/part-3.md) | Check current authorization and route status before sending delayed work. Track delivery by destination and account for corrections after one recipient already received a notice. |
| D5 | Major | [S 226](../../design/system-design.md), [S 309](../../design/system-design.md), [P3 42](../../design/part-3.md) | A dismissed stop can hide a replacement vehicle after a gap. Define the episode, clearance and what happens when continuity is uncertain. |
| D6 | Major | [P4 83](../../design/part-4.md), [P4 96–110](../../design/part-4.md), [S 156](../../design/system-design.md), [S 257](../../design/system-design.md) | Restrict shared topics to trusted services. Authorize downstream reads and another agency’s activity separately. Test cross-tenant delivery restrictions. |
| D7 | Major | [P3 22–35](../../design/part-3.md), [P3 42](../../design/part-3.md), [P3 54–56](../../design/part-3.md), [P3 81](../../design/part-3.md) | Retrospective verification cannot drive immediate pages. Use live stage signals or synthetic playback checks and distinguish pilot scoring from on-call thresholds. |

## Structure

The figures share a direction. Heading levels, tables and code fences are consistent. All 32 local references resolve. Two links lead to sections that lack the named decision criteria.

| ID | Severity | Evidence | Finding and action |
| --- | --- | --- | --- |
| H1 | Major | [S 200–223](../../design/system-design.md), [P1 26](../../design/part-1.md), [P3 67](../../design/part-3.md) | Figure 3 should define `OPEN` as automatic authorization. Track completed and uncertain sends separately. |
| H2 | Major | [S 107](../../design/system-design.md), [S 126–136](../../design/system-design.md), [S 174](../../design/system-design.md), [S 247](../../design/system-design.md), [P1 93](../../design/part-1.md) | Figure 2 puts inference before Kafka. Align replay claims with that placement. |
| H3 | Major | [S 226](../../design/system-design.md), [S 309](../../design/system-design.md), [P3 42](../../design/part-3.md), [P4 83](../../design/part-4.md) | Use one tenant’s record of a hazard observed by one or more cameras throughout. |
| H4 | Major | [P3 22–28](../../design/part-3.md), [P3 81](../../design/part-3.md), [S 273](../../design/system-design.md) | Refer to the same paging table from both operations summaries. |
| H5 | Nit | [P2 80](../../design/part-2.md), [P3 38](../../design/part-3.md), [P3 95](../../design/part-3.md), [S 275–283](../../design/system-design.md) | Link assignment to Part 3 §1. Give safety stops an explicit definition at the rollout link destination. |

## Style and claim precision

| ID | Severity | Evidence | Action |
| --- | --- | --- | --- |
| W1 | Major | [S 11](../../design/system-design.md), [S 20](../../design/system-design.md), [S 42](../../design/system-design.md), [S 184–192](../../design/system-design.md), [P3 35](../../design/part-3.md), [P3 107](../../design/part-3.md) | CALIBRATE the overview to 95% of eligible verified live-lane stops. Label the timeline a proposed budget and qualify unmeasured GPU timing. |
| W2 | Major | [S 107](../../design/system-design.md), [S 174](../../design/system-design.md), [S 247](../../design/system-design.md), [P1 10](../../design/part-1.md), [P1 93](../../design/part-1.md) | CALIBRATE claims about new detector tests to the footage available. |
| W3 | Major | [S 203–217](../../design/system-design.md), [S 226](../../design/system-design.md), [S 309](../../design/system-design.md), [P4 83](../../design/part-4.md) | CALIBRATE both the single-camera definition and the meaning of `OPEN`. |
| W4 | Major | [P3 22–28](../../design/part-3.md), [P3 81](../../design/part-3.md) | CALIBRATE the blanket ticket rule using the service table. |
| W5 | Major | [P4 8](../../design/part-4.md), [P4 14](../../design/part-4.md), [P4 66](../../design/part-4.md), [P4 83](../../design/part-4.md), [P4 96–103](../../design/part-4.md), [P4 110](../../design/part-4.md) | CALIBRATE claims about isolation. Distinguish the resource owner, local roles and cross-agency grants. |
| W6 | Major | [P1 10](../../design/part-1.md), [P1 76](../../design/part-1.md), [P1 91](../../design/part-1.md), [S 246](../../design/system-design.md), [S 249](../../design/system-design.md), [S 263](../../design/system-design.md), [P2 26–30](../../design/part-2.md) | CALIBRATE unverified claims about trust, expansion costs, routing, network capacity and throughput. State how operators or measurements would verify the assumptions. |
| W7 | Nit | [P1 7–16](../../design/part-1.md), [P1 44](../../design/part-1.md), [P2 8](../../design/part-2.md), [P2 18](../../design/part-2.md), [P2 34–36](../../design/part-2.md), [P3 7](../../design/part-3.md), [P3 18](../../design/part-3.md), [P3 60](../../design/part-3.md), [P4 70–75](../../design/part-4.md) | DROP repeated introductions where the next table or example already explains the point. |

## Additional checks

**L2 · Major · [P2 77–80](../../design/part-2.md), [P3 40](../../design/part-3.md).** Silent feeds supply no workload data from operators using LENS. Time comparable cases with and without LENS in rehearsal. Recheck real handling time during limited rollout before expanding.

**L3 · Nit · [P4 66](../../design/part-4.md), [P4 111](../../design/part-4.md).** The new conditional example avoids assuming a statewide rule. Name a minimum or a maximum so that a permitted override has a clear meaning.

## Figure 2 at reading width

**L1 · Nit · [S 109–148](../../design/system-design.md).** Keep the left-to-right direction. In the local Mermaid render, Figure 1 was 1,371 px wide, Figure 2 was 2,648 px and Figure 3 was 1,283 px. In a 900 px column, Figure 2’s 16 px labels shrink to about 5.4 px. The colors and type labels already agree across the two C4 views.

The example below keeps all 11 nodes and 14 connections. It moves descriptions to the existing component table, wraps long names, reduces spacing and adds `getEvidence` to the existing Console connection. It rendered at 1,683 × 710 px, about 36% narrower. The same 900 px column gives about 8.6 px labels. Keep access to a full-size view for small screens.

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

**Suggested caption.** Camera workers and the tracker scale independently of the core. The core hosts the API, delivery connectors and outbox relay. Dispatchers use the Console in a browser. The core checks each request for evidence before issuing a short-lived link to a permitted clip. The cylinders represent managed AWS services.
