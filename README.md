# TSJ RIVER LEVEL FLOW
Independent river measurement analytics for England. A free pilot built on the Environment Agency Flood Monitoring API, providing measured water levels, flow observations, changes and data-quality information. No account or API key required. Not a flood warning, forecast, risk or safety assessment.

## Quick start
Base URL: https://tsj-river-flow.19christof71.workers.dev

```sh
curl 'https://tsj-river-flow.19christof71.workers.dev/summary'
curl 'https://tsj-river-flow.19christof71.workers.dev/change?measure=E24823-level-stage-i-15_min-mAOD'
```

| GET endpoint | Query parameters | Purpose |
|---|---|---|
| /nearby | lat, lon, radius_km (1–30, default 10), limit (1–20, default 10) | Level stations sorted by straight-line distance |
| /latest | measure | Most recent valid observation |
| /change | measure | Changes over 1, 3, 6, 12, 24 and 72 hours |
| /history | measure, hours (integer 1–72, default 24) | Up to 400 recent readings |
| /comparison | a, b (measure IDs) | Separate changes for two measures |
| /summary | none | Two-measure pilot watchlist: Oulton Broad and King's Mill |
| /data-status | measure | Sample age, count, gaps and quality |
| /health | none | Worker and database status (not a live source check) |
| /stats | none | Aggregate report counters |

Use a full Environment Agency measure ID, not a station ID. Discover level measure IDs via /nearby. Flow-only stations are not included in that discovery endpoint; supported flow measures can be queried by known ID. Tidal level readings are identified separately; a nearby station need not be in the same catchment. Do not submit sensitive coordinates; query URLs may appear in infrastructure logs. The D1 counter database stores no coordinates.

## MCP
Remote Streamable HTTP: https://tsj-data-mcp.19christof71.workers.dev/mcp

Official registry identifier: `io.github.KrisGeekom/tsj-data-mcp` (version 1.2.0).

Tools: `river_nearby`, `river_latest`, `river_change`, `river_history`, `river_comparison`, `river_summary`, `river_data_status`. The nearby tool requires `confirm_public_location: true` only after the user approves sending non-sensitive coordinates. Other parameters match the GET API. Summary accepts empty arguments. The server also offers GILT and WETLAND tools.

## Interpreting the results
- Each report identifies the source, licence, attribution, observed time and applicable units. Source retrieval time is not observation time. `stale` flags the latest valid sample older than the greater of one hour or three expected sampling periods; it is not a safety indication.
- Changes are anchored to the latest available sample and compared against the nearest reference sample inside an explicit tolerance. A missing reference results in null. Rates use actual elapsed hours. Acceleration is a finite difference of two rates when a suitable midpoint exists and no gaps are detected. It is not a prediction.
- Sample means are arithmetic, not time-weighted. Missing or conflicting observations are not imputed. A capped sample series may not cover the requested period.
- Different station datums and units must not be treated as interchangeable (e.g. mAOD vs mASD); comparison does not subtract absolute station levels.
- Summary is a two-measure watchlist, **not an England-wide river index**. Its complete flag may be false when a station is unavailable. Results can be delayed or incomplete.
- Nearby uses a true distance filter within an upstream candidate cap of 201; the England bounding rectangle is not a national boundary check.

## Availability
200 report attempts per UTC day across all users, including source failures. 429 indicates shared quota exhaustion. 503 may indicate a source interruption; avoid aggressive retries. Cached source metadata and readings are best-effort (one hour and three minutes respectively); check returned timestamps. Availability is not guaranteed. Health and stats do not increment report counters. Successful generated report counts include operator tests and partial watchlist reports, not unique visitors or actual consumption.

## Documentation and attribution
- [OpenAPI 3.1 specification](openapi.json)
- [Agent instructions](tsj-river-flow/SKILL.md)
- [Official Environment Agency API documentation](https://environment.data.gov.uk/flood-monitoring/doc/reference)
- [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)

Environment Agency flood and river level data, real-time data API (Beta), Open Government Licence.

Independent service; no official endorsement. Retain source attribution and returned limitations. For authoritative flood warnings use the official services, not this pilot.
