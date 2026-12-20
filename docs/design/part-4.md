# Part 4 · Namespace schema

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

- Every resource gets a permanent, opaque name scoped to its owning tenant, `lens/<env>/v1/tenants/<tenant_id>/<kind>/<id>`. Nothing in it is specific to traffic or government, so another domain can join without a new format.
- Government level (state, county, city) lives in a directory of readable aliases. It carries ORI and FIPS codes and default policies, but it never grants access. Access comes only from explicit, expiring grants between agencies.
- I chose this over a hierarchical path because cities span counties, agencies merge and split, a regional dispatch center belongs to no single level, and a hierarchy invites the state to read city evidence by default.
- The same tenant ID projects into storage prefixes, database row-level security, IAM conditions and telemetry labels, so the naming and the isolation stay one design.

**Assumptions.** Each agency owns a tenant. An agreement authorizes specific regional operators, queues and evidence. Test and production are isolated. Agency names, IDs and permissions below are illustrative.

Both the state DOT and the county sheriff call one of their cameras "17". LENS stores that number as an external ID and mints its own opaque ID, so the two cameras can never be confused. The city uses the state camera to verify a stop. Its alert, the source camera and the official CAD incident need separate identities.

## 1. Design a namespace schema for three government agencies operating at the state, county, and city levels.

Government agencies look hierarchical, so the obvious design is a path like `us/xy/county/pine/city/lakeview/police`. I considered three options.

| Option | Example | Why it falls short or works |
| --- | --- | --- |
| Hierarchical path | `us/xy/county/pine/city/lakeview/cameras/17` | Breaks when a city spans two counties, when agencies merge or split, and for a regional dispatch center that belongs to no single level. A path also tempts implicit access, where the state reads city evidence because it sits "above" it. |
| Flat tenant ID | `tenants/t306/sources/s8f3k` | Stable for the life of a record and safe to share, but unreadable on its own. |
| **Flat ID plus a directory (chosen)** | `lens/prod/v1/tenants/t306/...` with the alias `gov/us/xy/city/lakeview/police` | Identity never changes and grants nothing. People and reports still navigate by state, county and city through the directory. |

The chosen format gives each resource a permanent name.

```text
lens/<environment>/v1/tenants/<tenant_id>/<kind>/<resource_id>
```

| Agency | Directory alias | External camera ID | Canonical resource name |
| --- | --- | --- | --- |
| State DOT | `gov/us/xy/state/dot` | 17 | `lens/prod/v1/tenants/t104/sources/s8f3k` |
| Pine County Sheriff | `gov/us/xy/county/pine/sheriff` | 17 | `lens/prod/v1/tenants/t205/sources/s2m9q` |
| City of Lakeview Police | `gov/us/xy/city/lakeview/police` | None | `lens/prod/v1/tenants/t306/events/e42` |

External camera IDs use the same `(tenant_id, source_instance, kind, external_id)` mapping as CAD records.

The registry assigns immutable IDs and unique aliases per environment. A city can span counties. Government level and service area belong in the directory and confer no access.

| Segment | Rule |
| --- | --- |
| `environment` | Separate `test` and `prod` credentials, storage and message routing. Reject references across environments. |
| `v1` | Version of the naming format. An event schema upgrade or review revision leaves the name unchanged. |
| `tenant_id` | Identifies the resource owner. The registry never reassigns a retired ID. |
| `kind` and `resource_id` | Register allowed kinds such as `sources`, `zones`, `events` and `evidence`. A camera, radar or lidar is a source type, not a new kind. Allocate an opaque ID unique within the owning tenant and kind. Never reuse it. |

Nothing in the canonical name is specific to traffic or government. The sector lives at the root of the directory alias (`gov/` for agencies, `org/` for companies) and the domain lives on each event (`domain: traffic`). A new domain needs no new naming format.

Enforce uniqueness in the database. Require `[a-z0-9]+` for variable segments. Reject encoded separators, empty values and wildcards. Exclude personal details, license plates and vendor keys.

Use full names for API references, evidence, reviews and retries. Scope action IDs to the event so retries return the prior result.

### Directory attributes

Each directory entry carries identifiers agencies already use, so aliases can be checked rather than invented.

| Attribute | Example | Purpose |
| --- | --- | --- |
| ORI (NCIC Originating Agency Identifier) | Assigned to each law-enforcement agency | Matches CJIS records and CAD configuration. A DOT usually has none. |
| FIPS codes | State, county and place codes | Places a jurisdiction on the map and links it to road and census data. |
| Level and service area | `city`, a boundary polygon | Navigation, reporting and coverage maps. |
| Default policies | Retention period, evidence rules | Inherited defaults (see below). |

Hierarchy is useful for defaults, not access. Where state records law sets a minimum retention period, the directory supplies it as a default that a county or city can extend but not shorten. Access still comes only from explicit grants between tenants.

## 2. How would you approach extending your proposed schema beyond the initial requirements?

I would extend through data, not format. Each change below adds a tenant, source type, alias or grant, and the canonical name stays the same. Four considerations shape that approach.

- **Identity outlives organizations.** Agencies rename, merge and split, so IDs never change and aliases absorb the churn.
- **Access stays explicit.** More partners means more grants, never wider inheritance from the directory.
- **One format across domains.** A new sector or hazard is a directory root or an event type, not a new naming scheme.
- **Placement is separate from identity.** Region and residency live in the registry, so moving data never renames it.

| Change | Design response |
| --- | --- |
| New agency or joint authority | Register a tenant if it owns records. Otherwise delegate scoped access. Add regional or tribal classifications in the directory. |
| New feed or hazard | A radar or lidar registers as a new source type. A new hazard is a new event type in its domain. Distinct hazards can share a track while keeping separate event IDs and deadlines. |
| Rename, merger or split | Update aliases on rename. Preserve historical IDs and approve transfers and new grants explicitly. |
| Naming format change | Resolve both formats to one identity. Write one canonical form and track use of old names before retiring them. |
| Two agencies watch the same camera | Each creates its own event, so each keeps its own queue and review. Both events reference the same source, so each queue can show "also seen by Pine County" where a grant allows it, without sharing ownership. |
| Manufacturing or construction | A plant or contractor registers as a tenant, such as `org/acme/plants/fresno` or `org/buildco/sites/bayview`. Zones, sources and events use the same canonical format, storage layout and isolation. Events carry `domain: manufacturing` or `domain: construction`. |
| Federal or non-government partners (tow, utilities, transit) | Grant-only principals with scoped, expiring access to specific alerts. They own no records, so they need no tenant. |
| Expansion to another state or data residency rules | Region is a placement attribute stored in the registry, not part of the name. Moving data does not rename it. |

Start with registry tables in the [event core](system-design.md#6-architecture).

## 3. Identify any additional considerations or opportunities you believe are relevant to your proposed schema.

Three considerations shape the schema beyond naming: isolation, sharing and CAD records.

### One ID, every layer

The tenant ID in the name is the same key that isolates data everywhere else, so naming and isolation stay one design.

| Layer | How the tenant ID is used |
| --- | --- |
| Evidence storage | S3 prefix `evidence/t306/...` with a KMS key per tenant |
| Database | Row-level security on `tenant_id` in PostgreSQL |
| Access policy | IAM and API checks compare the caller's tenant and grants with the resource name |
| Kafka | The tenant is part of every message key, so consumers can filter by tenant |
| Telemetry | Tenant and opaque camera ID labels on metrics and logs. Never event IDs, CAD numbers, caller details or footage |

### How does sharing work?

1. **Camera.** The DOT permits city analysis and live viewing until expiry. Identify authorized signers for both parties. Recording, export and training each require approval. The grant names both tenants, the resources and the permissions. For example, grantor `t104` gives grantee `t306` `analyze` and `view_live` on `lens/prod/v1/tenants/t104/sources/s8f3k` until 2027-06-30. Grants name resources explicitly, never by wildcard.
2. **Monitoring.** The city's queue and [review policy](system-design.md#review-and-handoff) apply within the DOT grant. Keep `e42` and the full DOT source name through corrections. Flag jurisdiction questions for staff.
3. **Review.** B resumes A's alert in the [LENS Console](system-design.md#review-and-handoff). A Slack or email link grants no access. The API checks role and source grant on each read and action. Audit actor, agency, time and decision.
4. **Evidence.** An approved city clip can use `lens/prod/v1/tenants/t306/evidence/e7`. Record custody, expiry and hold authority. A hold suspends deletion without extending access. Offline use requires a bounded lease and an approved [deletion policy](system-design.md#9-security-and-compliance).

Test repeated IDs across tenants, a forwarded link and a late callback after closure. Verify rehearsal notices stay in test. Check offline revocation and expiry during a hold.

### How do CAD updates reach the right incident?

Within each environment, map external records by `(tenant_id, source_instance, kind, external_id)`. City incident 42 and county incident 42 are distinct even on a shared CAD installation.

An incident callback ([`incidentStatus`](system-design.md#6-architecture)) has no operator session. Resolve the tenant and instance from verified credentials or vendor fields. Reject ambiguous scope and ignore duplicates. For missing, conflicting or out-of-order sequences, discard the incoming status and read CAD. If unavailable, mark the last verified status stale.

**Opportunities.** The directory also enables a regional coverage map, a shared catalog of cameras agencies can request access to, warnings when a sharing agreement is about to expire, and cross-agency reporting on aggregated, de-identified data only.
