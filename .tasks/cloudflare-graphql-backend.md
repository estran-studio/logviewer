# Task: Cloudflare GraphQL Analytics Backend

## Goal
Add a `cloudflare` client type that queries the Cloudflare GraphQL Analytics API,
giving access to HTTP request logs, firewall events, and Workers analytics for
any zone — covering traffic to Pages sites, Workers, and regular zones.

## Why GraphQL Analytics (not Logpull)
- Logpull requires Enterprise plan — GraphQL is available on all plans
- GraphQL returns structured data that maps directly to logviewer's field/filter model
- Supports time-range queries natively, consistent with other backends

## Config example (target UX)
```yaml
clients:
  cf:
    type: cloudflare
    options:
      token: ${CF_API_TOKEN}        # Cloudflare API token (Zone:Read + Analytics:Read)
      accountId: abc123             # Account ID (for Workers analytics)

contexts:
  cf-zone-traffic:
    client: cf
    description: "HTTP traffic for estran.dev"
    search:
      options:
        dataset: httpRequests1mGroups   # or httpRequests1hGroups, firewallEventsAdaptive, workersAnalyticsEngineAdaptiveGroups
        zoneTag: <zone-id>
```

## Cloudflare GraphQL API
- Endpoint: `https://api.cloudflare.com/client/v4/graphql`
- Auth: `Authorization: Bearer <token>` header
- Key datasets:
  - `httpRequests1mGroups` — per-minute HTTP request aggregates (clientIP, status, method, path, bytes, etc.)
  - `httpRequests1hGroups` — same but hourly
  - `firewallEventsAdaptive` — WAF/firewall rule matches
  - `workersAnalyticsEngineAdaptiveGroups` — custom analytics from Workers (if used)
  - `healthCheckEvents` — health check results
- Time range filter: `datetimeRange: { start: "...", end: "..." }` on every dataset
- Filtering: `filter: { clientRequestHTTPMethodName: "GET", edgeResponseStatus: 200 }` etc.
- Pagination: `limit` + `offset` or cursor depending on dataset

## Implementation plan

### 1. Package `pkg/log/impl/cloudflare`
Files to create:
- `client.go` — `LogClient` implementing `client.LogBackend`
- `search.go` — `LogSearchResult` implementing `client.LogSearchResult`
- `graphql.go` — GraphQL query builder + HTTP transport
- `datasets.go` — dataset definitions (field names, time filter key per dataset)
- `client_test.go` — unit tests with HTTP mock

### 2. `client.go` — `LogClient`
```go
type LogClient struct {
    token     string
    accountID string
    httpClient *http.Client
}

func (c *LogClient) Get(ctx context.Context, search *client.LogSearch) (client.LogSearchResult, error)
func (c *LogClient) GetFieldValues(ctx context.Context, search *client.LogSearch, fields []string) (map[string][]string, error)
func GetLogClient(options ty.MI) (client.LogBackend, error)
```

Options read from config:
- `token` (required) — CF API token
- `accountId` (optional) — needed for account-scoped datasets
- `zoneTag` (optional, can also live in search.Options) — zone ID

### 3. `graphql.go` — query builder
Build a GraphQL query from `LogSearch`:
- Dataset from `search.Options["dataset"]`
- `zoneTag` from `search.Options["zoneTag"]` or client-level option
- Time range from `search.Range` → `datetimeRange`
- Field filters from `search.Fields` → `filter: { ... }`
- Limit from `search.Size`

Example generated query:
```graphql
{
  viewer {
    zones(filter: { zoneTag: "abc123" }) {
      httpRequests1mGroups(
        limit: 100
        filter: { datetimeMinute_geq: "2026-05-09T19:00:00Z", datetimeMinute_leq: "2026-05-09T20:00:00Z" }
        orderBy: [datetimeMinute_DESC]
      ) {
        dimensions { datetimeMinute clientIP clientRequestHTTPMethodName clientRequestPath edgeResponseStatus }
        sum { requests bytes }
      }
    }
  }
}
```

### 4. `datasets.go` — dataset registry
Each dataset needs:
- Time dimension field name (e.g. `datetimeMinute`, `datetime`)
- Time filter operator suffix (`_geq`/`_leq` vs `_gt`/`_lt`)
- Default fields to request
- Whether it is zone-scoped or account-scoped

### 5. `search.go` — `LogSearchResult`
Maps GraphQL response rows to `client.LogEntry`:
- `Timestamp` ← time dimension field
- `Message` ← formatted from dimensions (e.g. `"GET /path → 200"`)
- `Fields` ← all dimension/sum fields as key-value pairs (enables `-f status=404` filtering)

### 6. Register in factory
`pkg/log/factory/client.go`:
```go
case "cloudflare":
    vv, err := cloudflare.GetLogClient(v.Options)
```

### 7. Tests
- Mock HTTP server returning canned GraphQL JSON
- Query builder unit tests for time range translation, filter mapping
- Field values extraction

## Scope boundaries
- **In scope:** `httpRequests1mGroups`, `firewallEventsAdaptive`, basic Workers analytics
- **Out of scope (v1):** Logpush integration, real-time tail, AI Gateway logs, R2 log retrieval
- **Follow option:** Not supported — Cloudflare GraphQL is poll-only (no streaming)

## Open questions
1. Which datasets matter most for your use case? HTTP traffic, firewall, or Workers?
2. Do you query by zone or by account? (determines which datasets are reachable)
3. Should `dataset` live in the client config or in the context `search.options`? (context seems right — one client, many datasets)
