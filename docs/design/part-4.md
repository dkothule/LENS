# Part 4 · Namespace schema

© 2026 Deepak Kothule · [www.kothule.com](https://www.kothule.com)

**My answer**

- **Schema.** Every resource gets a permanent, opaque name owned by one tenant, `lens/<env>/v1/tenants/<tenant_id>/<kind>/<id>`. State, county and city live in a directory of readable aliases instead, because real jurisdictions don't nest cleanly and a hierarchy would imply access. Nothing in the name is specific to traffic or government, so the platform can take on manufacturing or construction without a new format.
- **Extending it** means adding data, not changing the format. New agencies, sensors, domains and partners all fit the same name.
- **Beyond naming,** the same tenant ID isolates storage, database rows, access policy and telemetry, and agencies share only through explicit, expiring grants.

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
| City of Lakeview Police | `gov/us/xy/city/lakeview/police` | None (uses the state camera) | `lens/prod/v1/tenants/t306/events/e42` |

The city owns no camera in this example. Its resource is the alert `e42` it raises from the state camera.

External camera IDs use the same `(tenant_id, source_instance, kind, external_id)` mapping as CAD records.

The registry assigns immutable IDs and unique aliases in each environment.

| Segment | Rule |
| --- | --- |
| `environment` | Separate `test` and `prod` credentials, storage and message routing. Reject references across environments. |
| `v1` | Version of the naming format. An event schema upgrade or review revision leaves the name unchanged. |
| `tenant_id` | Identifies the resource owner. The registry never reassigns a retired ID. |
| `kind` and `resource_id` | Register allowed kinds such as `sources`, `zones`, `events` and `evidence`. A camera, radar or lidar is a source type, not a new kind. Allocate an opaque ID unique within the owning tenant and kind. Never reuse it. |

Nothing in the canonical name is specific to traffic or government. The sector lives at the root of the directory alias (`gov/` for agencies, `org/` for companies) and the domain lives on each event (`domain: traffic`). A new domain needs no new naming format.

Enforce uniqueness in the database. Require `[a-z0-9]+` for variable segments. Reject encoded separators, empty values and wildcards. Exclude personal details, license plates and vendor keys.

APIs, evidence, reviews and retries always use the full name, never a bare ID. Action IDs, such as an approval, are scoped to their event, so a retried action returns the earlier result instead of acting twice.

### Directory attributes

Each directory entry carries identifiers agencies already use, so aliases can be checked rather than invented.

| Attribute | Example | Purpose |
| --- | --- | --- |
| ORI (Originating Agency Identifier) | A 9-character code the FBI assigns to each law-enforcement agency for its national crime records | Matches CJIS records and CAD configuration. A DOT usually has none. |
| FIPS (Federal Information Processing Standards) codes | Numeric state, county and city codes, maintained by the Census Bureau | Places a jurisdiction on the map and links it to road and census data. |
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
| Federal or non-government partners (tow, utilities, transit) | They sign in under a partner tenant that owns no records and holds only the scoped, expiring grants it receives for specific alerts. |
| Expansion to another state or data residency rules | Region is a placement attribute stored in the registry, not part of the name. Moving data does not rename it. |

The registry starts as tables in the [event core](system-design.md#6-architecture), not as a separate service.

## 3. Identify any additional considerations or opportunities you believe are relevant to your proposed schema.

Three considerations go beyond naming: isolation, sharing and CAD records. Opportunities follow.

### Isolation: one ID in every layer

The tenant ID in the name is the same key that isolates data everywhere else, so naming and isolation stay one design. People belong to one tenant and reach another agency's resources only through that agency's grant to their tenant.

| Layer | How the tenant ID is used |
| --- | --- |
| Evidence storage | S3 prefix `evidence/t306/...` with a KMS key per tenant |
| Database | Row-level security on `tenant_id` in PostgreSQL |
| Access policy | IAM and API checks compare the caller's tenant and grants with the resource name |
| Kafka | The tenant is part of every message key, so consumers can filter by tenant |
| Telemetry | Tenant and opaque camera ID labels on metrics and logs. Never event IDs, CAD numbers, caller details or footage |

### Sharing: how a city uses a state camera

1. **Grant the camera.** Authorized signers at both agencies agree a grant that names both tenants, the exact resources, the permissions and an expiry. For example, the DOT (`t104`) gives the city (`t306`) `analyze` and `view_live` on `lens/prod/v1/tenants/t104/sources/s8f3k` until 2027-06-30. Grants name resources explicitly, never by wildcard. Recording, export and training each need their own approval.
2. **Monitor.** Alerts from that camera land in the city's queue under the city's [review policy](system-design.md#review-and-handoff), within what the DOT grant allows. The city's event `e42` keeps the DOT camera's full name as its source, even after corrections, so the record always shows whose camera saw it. If a stop may belong to another jurisdiction, staff are flagged rather than LENS reassigning it.
3. **Review.** If the shift changes mid-review, the incoming dispatcher picks the alert up in the [LENS Console](system-design.md#review-and-handoff). A link forwarded by Slack or email grants no access on its own. The API checks the user's role and the city's grant on every read and action, and the audit log records who acted, for which agency, when, and what they decided.
4. **Keep evidence.** An approved clip the city keeps becomes the city's own record, `lens/prod/v1/tenants/t306/evidence/e7`, with its chain of custody, expiry and who may place a legal hold. A hold stops deletion but does not extend anyone's access. Taking a copy offline requires a time-limited lease and an approved [deletion policy](system-design.md#9-security-and-compliance).

**What to test:** the same camera number at two agencies, a forwarded link opened by someone without a grant, a CAD callback that arrives after the alert closed, rehearsal notices that must never leave `test`, and a grant that expires or is revoked while evidence is offline or on hold.

### CAD records: how updates reach the right incident

Within each environment, map external records by `(tenant_id, source_instance, kind, external_id)`. City incident 42 and county incident 42 are distinct even on a shared CAD installation.

When CAD calls back with a status change ([`incidentStatus`](system-design.md#6-architecture)), no dispatcher is signed in, so LENS can't take the agency from a user session. It works out the tenant and CAD instance from the caller's verified credentials or the vendor's own fields, and rejects the callback if that is ambiguous. Duplicates are ignored. If a callback's sequence number is missing, conflicts or arrives out of order, LENS discards it and reads the current status from CAD instead. If CAD can't be reached, the last verified status is shown as stale.

### Opportunities

The directory makes several things cheap to add later:
- a regional coverage map across agencies;
- a shared catalog of cameras that agencies can request access to;
- warnings before a sharing agreement expires;
- cross-agency reporting, on aggregated, de-identified data only.
