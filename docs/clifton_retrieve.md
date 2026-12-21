# `clifton_retrieve`

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

## What retrieve returns

Use `clifton_retrieve` to find ranked passages from SEC filings, including earnings press releases filed with the SEC. You can also retrieve entity cards by name or topic. Results include the text and available source details. Earnings call transcripts and news articles are outside its coverage.

**For specific figures, metrics, or structured records, use [`clifton_search`](clifton_search.md).** Search covers financials, filing lists, fund and bond data, and economic observations.

## How to call it

Pass one argument, `request_json`, containing the serialized JSON body as a string.

1. Pass `{}` as the string value to list your scopes in `error.scopes`.
2. Pick a scope and pass `{"scope":"<scope>"}`, with the returned name in place of `<scope>`, to get its `error.schemas` entry. A successful probe has `isError: false`, `http_status: 422`, and `discovery: true`.
3. Choose the matching entry in `error.schemas`. Its `entry.request` schema describes the complete root body. Put the case-sensitive `scope`, `query`, and any other fields at the root. Use the entry's `version` if you specify one.

Data success has a 2xx status and no discovery flag. See [connection and authentication](../API.md#authentication).

## Public scope catalog

Field paths are relative to the root body. `[]` marks fields in array items. A required nested field is required when its containing object is supplied.

Retrieve has no pagination. Use `top_k` for the number of candidates per query text per namespace and `max_results` for the merged response size. Narrow with `metadata` and, for EDGAR, `years`. A request that could produce more than 10,000 candidates returns 422. Narrow the years or reduce `top_k` before trying again.

### `EDGAR`

SEC filing passages, including earnings releases filed with the SEC. Filter the search with published metadata, for example by `cik` with `$eq` or by `filing_type` with `$in`. The default similarity cutoff is 0.3.

`cik` and `filing_type` are the documented EDGAR filters; other labels are not guaranteed. Use lowercase `filing_type` values such as `10-k` and `10-q`. To match either form, set `metadata` to `{"filing_type":{"$in":["10-k","10-q"]}}`.

| Type | Versions |
| --- | --- |
| `retrieve` | v1 |

#### `retrieve` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `version` | integer | No | 1. Default `1` | Request contract version. |
| `scope` | string | Yes | `EDGAR` | Index to search. |
| `query` | string | Yes | At least 1 character | Text to match against indexed passages or cards. |
| `alternate_queries` | array of strings | No | At most 4 items. Each string must be nonblank | Additional queries whose matches join the candidate pool. |
| `metadata` | object or null | No | — | Filter on indexed filing metadata such as CIK or filing type. |
| `years` | array of integers or null | No | At least 1 item. From 2000 through the current UTC year by default. Explicit selections may include next year | Search only these EDGAR year namespaces. |
| `top_k` | integer or null | No | 1–1000. Default 20 | Maximum candidates per query text per namespace. |
| `max_results` | integer or null | No | 1–1000. Default 50 | Maximum chunks returned after merging and ranking candidates. |
| `apply_score_cutoff` | boolean | No | Default `true` | Set false to retain low-scoring chunks for ranking yourself. |
| `require_label` | string or null | No | At least 1 character | Hold chunks that lack this label for review. |
| `accept` | array of objects | No | — | Held chunks to include in ranking. |
| `accept[].namespace` | string | Yes | — | Namespace from the held result. |
| `accept[].id` | string | Yes | At least 1 character | Chunk ID from the held result. |

### `entities`

Ranked identity cards with names, kinds, identifiers, and alias information. Each listed metadata label accepts a scalar for equality or an object with the operators listed under `metadata.<label>`. Combine filters with `metadata.$and` or `metadata.$or`. Each nested filter uses the same label and operator rules.

| Type | Versions |
| --- | --- |
| `retrieve` | v1 |

#### `retrieve` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `version` | integer | No | 1. Default `1` | Request contract version. |
| `scope` | string | Yes | `entities` | Index to search. |
| `query` | string | Yes | At least 1 character | Text to match against indexed passages or cards. |
| `alternate_queries` | array of strings | No | At most 4 items. Each string must be nonblank | Additional queries whose matches join the candidate pool. |
| `metadata` | object or null | No | — | Filter on the allowed entity labels shown below. |
| `metadata.entity_kind` | string or number or boolean or object | No | — | Filter by entity kind. |
| `metadata.entity_id` | string or number or boolean or object | No | — | Filter by entity id. |
| `metadata.alias_id` | string or number or boolean or object | No | — | Filter by alias id. |
| `metadata.discoverable` | string or number or boolean or object | No | — | Whether the entity is marked discoverable. |
| `metadata.entity_country` | string or number or boolean or object | No | — | Filter by entity country. |
| `metadata.alias_effective_from` | string or number or boolean or object | No | — | Start of the alias validity period. |
| `metadata.alias_effective_to` | string or number or boolean or object | No | — | End of the alias validity period. |
| `metadata.published_at` | string or number or boolean or object | No | — | Publication timestamp. |
| `metadata.published_date` | string or number or boolean or object | No | — | Publication date. |
| `metadata.ingested_at` | string or number or boolean or object | No | — | Timestamp when the card was indexed. |
| `metadata.updated_at` | string or number or boolean or object | No | — | Timestamp when the card was updated. |
| `metadata.as_of` | string or number or boolean or object | No | — | Effective date or timestamp. |
| `metadata.scraped_at` | string or number or boolean or object | No | — | Timestamp when the source was collected. |
| `metadata.scrape_time` | string or number or boolean or object | No | — | Time when the source was collected. |
| `metadata.scraped_date` | string or number or boolean or object | No | — | Date when the source was collected. |
| `metadata.event_at` | string or number or boolean or object | No | — | Timestamp for the associated event. |
| `metadata.$and` | array of objects | No | At least 1 item | All nested filters must match. |
| `metadata.$or` | array of objects | No | At least 1 item | At least one nested filter must match. |
| `years` | null | No | — | EDGAR only. Omit for entities or pass null. |
| `top_k` | integer or null | No | 1–1000. Default 90 | Maximum candidates per query text per namespace. |
| `max_results` | integer or null | No | 1–1000. Default 90 | Maximum chunks returned after merging and ranking candidates. |
| `apply_score_cutoff` | boolean | No | Default `true` | Set false to retain low-scoring chunks for ranking yourself. |
| `require_label` | string or null | No | One of the entity metadata labels listed above | Hold chunks that lack this label for review. |
| `accept` | array of objects | No | — | Held chunks to include in ranking. |
| `accept[].namespace` | string | Yes | — | Namespace from the held result. |
| `accept[].id` | string | Yes | At least 1 character | Chunk ID from the held result. |
| `metadata.<label>.$in` | array of (string or number or boolean) | No | — | Match a value in this list. |
| `metadata.<label>.$nin` | array of (string or number or boolean) | No | — | Exclude values in this list. |
| `metadata.<label>.$exists` | boolean | No | — | Test whether the label exists. |
| `metadata.<label>.$eq` | string or number or boolean | No | — | Equal to this value. |
| `metadata.<label>.$ne` | string or number or boolean | No | — | Different from this value. |
| `metadata.<label>.$gt` | string or number or boolean | No | — | Greater than this value. |
| `metadata.<label>.$gte` | string or number or boolean | No | — | Greater than or equal to this value. |
| `metadata.<label>.$lt` | string or number or boolean | No | — | Less than this value. |
| `metadata.<label>.$lte` | string or number or boolean | No | — | Less than or equal to this value. |

## Worked examples

For discovery, the following are complete tool arguments. Both are expected to return 422 with `discovery: true` and `isError: false`.

```json
{"request_json": "{}"}
```

```json
{"request_json": "{\"scope\":\"EDGAR\"}"}
```

For the data examples below, serialize each body and pass the resulting string as `request_json`.

### Find Apple guidance in filing passages

```json
{"version":1,"scope":"EDGAR","query":"Apple revenue guidance","metadata":{"cik":{"$eq":"320193"}},"years":[2025,2026],"max_results":20}
```

#### Response to the EDGAR example

This illustrative response is abridged. `chunks` is ordered by vector similarity score.

```json
{
  "version": 1,
  "scope": "EDGAR",
  "chunks": [
    {
      "text": "[Excerpt from the best-matching passage]",
      "score": 0.81,
      "labels": {"cik": "320193", "filing_type": "10-k"},
      "source_url": "https://www.sec.gov/Archives/edgar/data/320193/000032019326000101/aapl-20260926.htm"
    },
    {
      "text": "[Excerpt from the next passage]",
      "score": 0.73,
      "labels": {"cik": "320193", "filing_type": "10-k"},
      "source_url": "https://www.sec.gov/Archives/edgar/data/320193/000032019326000101/aapl-20260926.htm"
    }
  ],
  "held": []
}
```

### Find Ford company identity cards

```json
{"scope":"entities","version":1,"query":"Ford","max_results":5,"metadata":{"entity_kind":{"$in":["company"]}}}
```

## Reading results and errors

Each entry in `chunks` contains text, a similarity `score`, a chunk ID, its namespace, and published labels. Use `source_url` to cite an EDGAR passage when present. Entity cards have a null `source_url`. When using `require_label`, candidates without the label appear without text in `held`. You can pass their `namespace` and `id` in `accept` on a subsequent call to include them in ranking. Retrieve is metered at actual provider cost. Discovery counts toward the rate limit and uses the same credit eligibility check.

Use `structuredContent.http_status` and parse `structuredContent.response_json`. If your host only shows content blocks, the first contains the body and the second gives status metadata.

- **Discovery.** A successful probe has `isError: false` and reports `http_status: 422` and `discovery: true` in the tool result's `structuredContent`. In the parsed `response_json`, read `error.scopes` for scopes or choose an operation from `error.schemas` entries. Rely on those entries even when `error.operations` is absent.
- **Data.** A successful data call has a 2xx status, a complete response body, and no discovery flag. An actual validation error is still an error when it includes discovery help.

Public errors have an `error` object with `kind` and `message`, and usually a `request_id` at the root. Errors may include `error.field` or up to 50 entries in `error.errors`. If there are more, `error.errors_truncated` is true. MCP delivery errors use `error.code` and `error.message` in a content block.

| Status | Kind | What to do |
| --- | --- | --- |
| 401 | `unauthorized` | Check the credentials used to connect. |
| 403 | `not_allowed` | Check organization eligibility and operation access. For retrieve, also check available credits. |
| 413 | `invalid_input` | Reduce the request size or narrow the query to fit the service limits. |
| 415 | `invalid_input` | When calling the underlying HTTP API, use `Content-Type: application/json`. |
| 422 | `invalid_input` | For a data call, check the indicated fields and the live schema. Account-specific selectors can also cause this error. |
| 429 | `rate_limited` | Wait for `Retry-After`. MCP exposes the delay in seconds as `retry_after` when supplied. |
| 502, 503, 504 | `unavailable` | Back off before retrying a confirmed service-unavailable error. Apply the unknown-outcome rule below. |
| Other 5xx | `internal` | Keep the request ID for support. |

The limit for `request_json` is 256 KiB in UTF-8. The complete encoded MCP response, including framing and both body copies, must fit in 1 MiB. If it would exceed that limit, narrow the query (for example `years` or `metadata`) or lower `max_results` or `top_k`. Delivery ends within 45 seconds. **Never automatically retry `data_read_outcome_unknown`**, even if it carries status 504. Dispatched work may still finish and a retrieve call may have incurred a charge. Keep the request ID for support.
