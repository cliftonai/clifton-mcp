# `clifton_retrieve`

> Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

## What retrieve returns

Use `clifton_retrieve` to find ranked passages from SEC filings, including earnings press releases filed with the SEC. You can also retrieve entity cards by name or topic. Results include the text and available source details. Earnings call transcripts and news articles are outside its coverage.

**For specific figures, metrics, or structured records, use [`clifton_search`](clifton_search.md).** Search covers filing lists, fund and bond data, and economic observations.

## How to call it

Pass one argument, `request_json`, containing the serialized JSON body as a string.

1. Pass `{}` as the string value to list your scopes in `error.scopes`.
2. Pick a scope and pass `{"scope":"<scope>"}`, with the returned name in place of `<scope>`, to get its `error.schemas` entry. A successful probe has `isError: false`, `http_status: 422`, and `discovery: true`.
3. Choose the matching entry in `error.schemas`. Its `entry.request` schema describes the complete root body. Put the case-sensitive `scope`, `query`, and any other fields at the root. Use the entry's `version` if you specify one.

Data success has a 2xx status and no discovery flag. See [connection and authentication](../API.md#authentication).

## Public scope catalog

Field paths are relative to the root body. `[]` marks fields in array items. A required nested field is required when its containing object is supplied.

Retrieve has no pagination. Use `top_k` for the number of candidates per query text and per EDGAR year (or across the entity index) and `max_results` for the merged response size. Narrow with `metadata` and, for EDGAR, `years`. A request that could produce more than 10,000 candidates returns 422. Narrow the years or reduce `top_k` before trying again.

### `EDGAR`

SEC filing passages, including earnings releases filed with the SEC. The index assigns filings to the calendar year of the SEC filing date. By default, the query searches year namespaces from 2000 through the current UTC year. An explicit `years` selection can also include the next year. Filing coverage varies within that queryable range. The default similarity cutoff is 0.3.

Filter by `cik` with `$eq` or by `filing_type` with `$in`. Lowercase filing types include `10-k` (annual reports) and `8-k` (current reports). An earnings release can appear as an exhibit to an `8-k`. To select either type, set `metadata` to `{"filing_type":{"$in":["10-k","8-k"]}}`. The available values depend on the indexed filings. Check `chunks[].labels.filing_type` in your results.

To find passages in a specific filing, get its accession number and filing year from [SEC filing search](search/sec.md). Match the accession number with `metadata.accession_number` and set `years` to the calendar year of the SEC filing date.

| Type | Versions |
| --- | --- |
| `retrieve` | v1 |

#### `retrieve` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `version` | integer | No | 1. Default `1` | Request contract version. |
| `scope` | string | Yes | `EDGAR` | Index to search. |
| `query` | string or null | No | 1–2000 characters | Text to match against indexed passages or cards. |
| `alternate_queries` | array of strings | No | At most 4 items. Each item: 1–2000 characters. Each string must be nonblank | Additional queries whose matches join the candidate pool. |
| `metadata` | object or null | No | — | Filter on indexed filing metadata such as CIK or filing type. |
| `metadata.accession_number` | string or object | No | — | Filter by accession number. |
| `metadata.calendar_period` | string or object | No | — | Filter by calendar period. |
| `metadata.calendar_year` | number or string or object | No | — | Filter by calendar year. |
| `metadata.chunk_index` | number or object | No | — | Filter by chunk index. |
| `metadata.cik` | string or object | No | — | Match the issuer’s SEC Central Index Key as a digit string. |
| `metadata.company_name` | string or object | No | — | Filter by company name. |
| `metadata.content_type` | string or object | No | — | Filter by content type. |
| `metadata.document_url` | string or object | No | — | Filter by document url. |
| `metadata.earnings_release` | boolean or object | No | — | Filter by earnings release. |
| `metadata.filing_date` | string or object | No | — | Filter by filing date. |
| `metadata.filing_id` | string or object | No | — | Filter by filing id. |
| `metadata.filing_type` | string or object | No | — | Match the lowercase SEC form code stored on the filing passage. |
| `metadata.fiscal_period` | string or object | No | — | Filter by fiscal period. |
| `metadata.fiscal_year` | number or string or object | No | — | Filter by fiscal year. |
| `metadata.ingested_at` | number or object | No | — | Timestamp when the card was indexed. |
| `metadata.published_at` | number or object | No | — | Publication timestamp. |
| `metadata.published_date` | number or object | No | — | Publication date. |
| `metadata.reporting_for_date` | string or object | No | — | Filter by reporting for date. |
| `metadata.scraped_at` | number or object | No | — | Timestamp when the source was collected. |
| `metadata.series_ids` | string or object | No | — | Filter by series ids. |
| `metadata.source_type` | string or object | No | — | Filter by source type. |
| `metadata.source_url` | string or object | No | — | Filter by source url. |
| `metadata.ticker` | string or object | No | — | Filter by ticker. |
| `metadata.tickers` | string or object | No | — | Filter by ticker symbols. |
| `metadata.year` | number or object | No | — | Filter by year. |
| `metadata.$and` | array of objects | No | At least 1 item | All nested filters must match. |
| `metadata.$or` | array of objects | No | At least 1 item | At least one nested filter must match. |
| `years` | array of integers or null | No | At least 1 item. From 2000 through the current UTC year by default. Explicit selections may include next year | Limit the search to index namespaces keyed by the calendar year of the SEC filing date. |
| `top_k` | integer or null | No | 1–1000. Default 20 | Maximum candidate filing passages per query text in each searched EDGAR year. |
| `max_results` | integer or null | No | 1–1000. Default 50 | Maximum chunks returned after merging and ranking candidates. |
| `apply_score_cutoff` | boolean | No | Default `true` | Set false to retain low-scoring chunks for ranking yourself. |
| `require_label` | string or null | No | One of the filing metadata labels listed above | Hold chunks that lack this label for review. |
| `accept` | array of objects | No | — | Held chunks to include in ranking. |
| `accept[].namespace` | string | Yes | — | Namespace from the held result. |
| `accept[].id` | string | Yes | At least 1 character | Chunk ID from the held result. |
| `metadata.<label>.$in` | array of (string or number or boolean) | No | At least 1 item | Match a value in this list. Use the scalar type shown for the label. |
| `metadata.<label>.$nin` | array of (string or number or boolean) | No | At least 1 item | Exclude values in this list. Use the scalar type shown for the label. |
| `metadata.<label>.$exists` | boolean | No | — | Test whether the label exists. |
| `metadata.<label>.$eq` | string or number or boolean | No | — | Equal to this value. Use the scalar type shown for the label. |
| `metadata.<label>.$ne` | string or number or boolean | No | — | Different from this value. Use the scalar type shown for the label. |
| `metadata.<label>.$gt` | number | No | — | Greater than this value. Applies to `calendar_year`, `chunk_index`, `fiscal_year`, `ingested_at`, `published_at`, `published_date`, `scraped_at`, `year`. |
| `metadata.<label>.$gte` | number | No | — | Greater than or equal to this value. Applies to `calendar_year`, `chunk_index`, `fiscal_year`, `ingested_at`, `published_at`, `published_date`, `scraped_at`, `year`. |
| `metadata.<label>.$lt` | number | No | — | Less than this value. Applies to `calendar_year`, `chunk_index`, `fiscal_year`, `ingested_at`, `published_at`, `published_date`, `scraped_at`, `year`. |
| `metadata.<label>.$lte` | number | No | — | Less than or equal to this value. Applies to `calendar_year`, `chunk_index`, `fiscal_year`, `ingested_at`, `published_at`, `published_date`, `scraped_at`, `year`. |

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
| `query` | string or null | No | 1–2000 characters | Text to match against indexed passages or cards. |
| `alternate_queries` | array of strings | No | At most 4 items. Each item: 1–2000 characters. Each string must be nonblank | Additional queries whose matches join the candidate pool. |
| `metadata` | object or null | No | — | Filter on the allowed entity labels shown below. |
| `metadata.entity_kind` | string or number or boolean or object | No | — | Limit matches to classifications such as company, fund, or issuer. |
| `metadata.entity_id` | string or number or boolean or object | No | — | Match the Clifton UUID returned by structured entity lookup. |
| `metadata.alias_id` | string or number or boolean or object | No | — | Match the stored identifier of a particular alternate name on a card. |
| `metadata.discoverable` | string or number or boolean or object | No | — | Whether the entity is marked discoverable. |
| `metadata.entity_country` | string or number or boolean or object | No | — | Match the country code associated with the identity card. |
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
| `top_k` | integer or null | No | 1–1000. Default 90 | Maximum candidate entity cards per query text across the entity index. |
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

The discovery probes return 422 with `discovery: true` and `isError: false`.

```json
{
  "request_json": "{}"
}
```

```json
{
  "request_json": "{\"scope\":\"EDGAR\"}"
}
```

Serialize each data request as the `request_json` string for `clifton_retrieve`.

### Find Apple guidance in filing passages

```json
{"version":1,"scope":"EDGAR","query":"Apple revenue guidance","metadata":{"cik":{"$eq":"320193"}},"years":[2025,2026],"max_results":20}
```

Illustrative response excerpt.

```json
{
  "chunks": [
    {
      "id": "example",
      "namespace": "2026",
      "source_url": "https://www.sec.gov/Archives/edgar/data/320193/000032019326000101/example.htm",
      "score": 0.81,
      "text": "[Matching passage]",
      "labels": {
        "cik": "320193",
        "filing_type": "10-k"
      }
    }
  ]
}
```

### Find Ford company identity cards

```json
{"scope":"entities","version":1,"query":"Ford","max_results":5,"metadata":{"entity_kind":{"$in":["company"]}}}
```

Illustrative response excerpt.

```json
{
  "chunks": [
    {
      "id": "example-card",
      "namespace": "entities",
      "text": "[Identity card for Ford Motor Company]",
      "labels": {
        "entity_id": "b692a0bc-ee66-4d87-a80c-430b84c829ad",
        "entity_kind": "company"
      }
    }
  ]
}
```

## Returns

### EDGAR passages

Retrieve returns passages and SEC citations when available. Use `cik` and `filing_type` as filters. Additional indexing labels in `chunks` and `held` vary by document.

| Field | Meaning |
| --- | --- |
| `below_score_cutoff` | Ranked chunks dropped by the score cutoff before `max_results`. |
| `candidates` | Number of distinct candidates considered for ranking. |
| `chunks` | Matching results in rank order. |
| `chunks[].id` | Chunk ID. Use it with the namespace to identify a result. |
| `chunks[].labels` | Labels attached to the matched record. |
| `chunks[].labels.*` | Additional indexing labels. Keys and values depend on the indexed document. |
| `chunks[].labels.cik` | Issuer’s SEC Central Index Key as a digit string. |
| `chunks[].labels.filing_type` | Lowercase SEC form type. |
| `chunks[].namespace` | Index namespace keyed by the calendar year of the SEC filing date. |
| `chunks[].provenance` | Public source attribution. |
| `chunks[].provenance.ingested_at` | Ingestion timestamp, when known. |
| `chunks[].provenance.published_at` | Publication timestamp, when known. |
| `chunks[].provenance.source` | Published attribution source. |
| `chunks[].provenance.source_id` | Source record identifier. |
| `chunks[].provenance.source_url` | Public SEC source document URL when available. |
| `chunks[].provenance.updated_at` | Update timestamp, when known. |
| `chunks[].score` | Vector similarity score. |
| `chunks[].source_url` | Public SEC source document URL when available. |
| `chunks[].text` | Matched passage text. |
| `discarded_membership` | Candidates skipped because their documents are no longer available for retrieval. |
| `held` | Matches held back because the required label was missing and the match was not explicitly accepted. |
| `held[].id` | Held chunk ID for a subsequent `accept` request. |
| `held[].labels` | Labels attached to the matched record. |
| `held[].labels.*` | Additional indexing labels. Keys and values depend on the indexed document. |
| `held[].labels.cik` | Issuer’s SEC Central Index Key as a digit string. |
| `held[].labels.filing_type` | Lowercase SEC form type. |
| `held[].namespace` | Index namespace keyed by the calendar year of the SEC filing date. |
| `held[].provenance` | Public source attribution. |
| `held[].provenance.ingested_at` | Ingestion timestamp, when known. |
| `held[].provenance.published_at` | Publication timestamp, when known. |
| `held[].provenance.source` | Published attribution source. |
| `held[].provenance.source_id` | Source record identifier. |
| `held[].provenance.source_url` | Public SEC source document URL when available. |
| `held[].provenance.updated_at` | Update timestamp, when known. |
| `held[].source_url` | Public SEC source document URL when available. |
| `membership_recall_incomplete` | True when excluding unavailable documents may have left out other matches. |
| `provenance` | Public source attribution. |
| `provenance.as_of` | Time used for this retrieval. |
| `provenance.missing_provenance_count` | Number of records without attribution. |
| `provenance.sources` | Attribution grouped by source and record path. |
| `provenance.sources[].ingested_at` | Range of known ingestion timestamps for this group. |
| `provenance.sources[].ingested_at.earliest` | Earliest known timestamp in the group. |
| `provenance.sources[].ingested_at.latest` | Latest known timestamp in the group. |
| `provenance.sources[].ingested_at.unknown_count` | Number of records with no timestamp of this kind. |
| `provenance.sources[].missing_source_url_count` | Number of records with no source URL. |
| `provenance.sources[].published_at` | Range of known publication timestamps for this group. |
| `provenance.sources[].published_at.earliest` | Earliest known timestamp in the group. |
| `provenance.sources[].published_at.latest` | Latest known timestamp in the group. |
| `provenance.sources[].published_at.unknown_count` | Number of records with no timestamp of this kind. |
| `provenance.sources[].record_count` | Number of records in the attribution group. |
| `provenance.sources[].record_path` | Path of the records included in the summary. |
| `provenance.sources[].source` | Published attribution source. |
| `provenance.sources[].source_url_count` | Number of distinct URLs in the group. |
| `provenance.sources[].source_urls` | Up to three example URLs for the record group. |
| `provenance.sources[].updated_at` | Range of known update timestamps for this group. |
| `provenance.sources[].updated_at.earliest` | Earliest known timestamp in the group. |
| `provenance.sources[].updated_at.latest` | Latest known timestamp in the group. |
| `provenance.sources[].updated_at.unknown_count` | Number of records with no timestamp of this kind. |
| `ranked` | Whether the results were ranked by similarity. |
| `scope` | Index queried. |
| `version` | Response contract version. |

### Entity cards

Retrieve returns the entity card and its identity labels. Use the entity ID to look up structured records in [entity search](search/entities.md).

| Field | Meaning |
| --- | --- |
| `candidates` | Number of distinct candidates considered for ranking. |
| `chunks` | Matching results in rank order. |
| `chunks[].id` | Chunk ID. Use it with the namespace to identify a result. |
| `chunks[].labels` | Labels attached to the matched record. |
| `chunks[].labels.alias_effective_from` | Start of the alias validity period, when known. |
| `chunks[].labels.alias_effective_to` | Exclusive end of the alias validity period, when known. |
| `chunks[].labels.alias_id` | Clifton alias identifier. |
| `chunks[].labels.as_of` | Effective date or timestamp. |
| `chunks[].labels.discoverable` | Whether the indexed alias is discoverable. |
| `chunks[].labels.entity_country` | Country attached to the entity, when known. |
| `chunks[].labels.entity_id` | Clifton entity identifier. |
| `chunks[].labels.entity_kind` | Type of entity. |
| `chunks[].labels.event_at` | Timestamp for the associated event. |
| `chunks[].labels.ingested_at` | Ingestion timestamp, when known. |
| `chunks[].labels.published_at` | Publication timestamp, when known. |
| `chunks[].labels.published_date` | Publication date. |
| `chunks[].labels.scrape_time` | Time when the source was collected. |
| `chunks[].labels.scraped_at` | Timestamp when the source was collected. |
| `chunks[].labels.scraped_date` | Date when the source was collected. |
| `chunks[].labels.updated_at` | Update timestamp, when known. |
| `chunks[].namespace` | Index group that identifies the entity card collection. |
| `chunks[].score` | Vector similarity score. |
| `chunks[].source_url` | Always null for entity cards. |
| `chunks[].text` | Entity card text with alias, kinds, validity dates, display or legal name, and any published identifier examples. The text also indicates whether the examples are complete. |
| `discarded_membership` | Candidates skipped because their documents are no longer available for retrieval. |
| `held` | Matches held back because the required label was missing and the match was not explicitly accepted. |
| `held[].id` | Held chunk ID for a subsequent `accept` request. |
| `held[].labels` | Labels attached to the matched record. |
| `held[].labels.alias_effective_from` | Start of the alias validity period, when known. |
| `held[].labels.alias_effective_to` | Exclusive end of the alias validity period, when known. |
| `held[].labels.alias_id` | Clifton alias identifier. |
| `held[].labels.as_of` | Effective date or timestamp. |
| `held[].labels.discoverable` | Whether the indexed alias is discoverable. |
| `held[].labels.entity_country` | Country attached to the entity, when known. |
| `held[].labels.entity_id` | Clifton entity identifier. |
| `held[].labels.entity_kind` | Type of entity. |
| `held[].labels.event_at` | Timestamp for the associated event. |
| `held[].labels.ingested_at` | Ingestion timestamp, when known. |
| `held[].labels.published_at` | Publication timestamp, when known. |
| `held[].labels.published_date` | Publication date. |
| `held[].labels.scrape_time` | Time when the source was collected. |
| `held[].labels.scraped_at` | Timestamp when the source was collected. |
| `held[].labels.scraped_date` | Date when the source was collected. |
| `held[].labels.updated_at` | Update timestamp, when known. |
| `held[].namespace` | Index group that identifies the entity card collection. |
| `held[].source_url` | Always null for entity cards. |
| `membership_recall_incomplete` | True when excluding unavailable documents may have left out other matches. |
| `scope` | Index queried. |
| `version` | Response contract version. |

## Reading results and errors

Each entry in `chunks` contains text, a similarity `score`, a chunk ID, its namespace, and published labels. Use `source_url` to cite an EDGAR passage when present. Entity cards have a null `source_url`. When using `require_label`, candidates without the label appear without text in `held`. You can pass their `namespace` and `id` in `accept` on a subsequent call to include them in ranking. Retrieve is metered at actual provider cost. Discovery counts toward the rate limit and uses the same credit eligibility check.

Use `structuredContent.http_status` and parse `structuredContent.response_json`. If your host only shows content blocks, the first contains the body and the second gives status metadata.

- **Discovery.** A successful probe has `isError: false` and reports `http_status: 422` and `discovery: true` in the tool result's `structuredContent`. In the parsed `response_json`, read `error.scopes` for scopes or choose an operation from `error.schemas` entries. Rely on those entries even when `error.operations` is absent.
- **Data.** A successful data call has `isError: false`, a 2xx status, a complete response body, and no discovery flag. A validation error has `isError: true` and omits `discovery`, even if its body includes discovery help.

Public errors have an `error` object with `kind` and `message`, and usually a `request_id` at the root. Errors may include `error.field` or up to 50 entries in `error.errors`. If there are more, `error.errors_truncated` is true. MCP delivery errors have `isError: true`. Parse the first content block for `error.code` and `error.message`.

| Status | Service kind or MCP code | What to do |
| --- | --- | --- |
| 401 | `unauthorized` | Check the credentials used to connect. |
| 403 | `not_allowed` | Check organization eligibility and operation access. Check the payer's available credits. |
| 413 | `invalid_input` | Reduce the request size or narrow the query to fit the service limits. |
| 415 | `invalid_input` | When calling the underlying HTTP API, use `Content-Type: application/json`. |
| 422 | `invalid_input` | For a data call, check the indicated fields and the live schema. Unsupported selectors, including fields outside the current release, can cause this error. |
| 429 | `rate_limited` | Wait for `Retry-After`. When supplied, the delay in seconds appears in `structuredContent.retry_after` and in the second content block. |
| 502, 503, 504 | `unavailable` | Back off before retrying only a confirmed service error with `error.kind` set to `unavailable`. |
| 504 (MCP) | `data_read_outcome_unknown` | Never automatically retry. Keep the request ID for support. |
| Original service status (MCP) | `data_response_too_large` | Narrow the query or request a smaller page where supported. |
| Other 5xx | `internal` | Keep the request ID for support. |

The limit for `request_json` is 256 KiB in UTF-8. The complete encoded MCP response, including framing and the body in both `content` and `structuredContent`, must fit in 1 MiB. Overflow returns `data_response_too_large` in the first content block with the original `http_status` when available. Reaching the 45-second delivery deadline during data access returns `data_read_outcome_unknown` with `http_status: 504`. **Never automatically retry `data_read_outcome_unknown`**, even if it carries status 504. Dispatched work may still finish and incur a charge. Keep the request ID for support.
