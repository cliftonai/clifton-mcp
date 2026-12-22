# `equities` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Equity instruments and reference data, including listing identifiers.

Use [companies](companies.md) for issuer-to-ticker mappings or [stocks](stocks.md) for company screening.

## Operations

| Type | Versions |
| --- | --- |
| `instruments` | [v1](#instruments-v1) |
| `reference` | [v1](#reference-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `us_equities`. Default `us_equities` | Group of securities to query. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `eligible_count` | Listings available in the requested cohort before page limits are applied. |
| `instruments` | Securities or listings eligible for the selected asset cohort. |
| `instruments[].cohort` | Instrument group selected by the query. |
| `instruments[].currency` | Trading or denomination currency recorded for the instrument. |
| `instruments[].instrument_id` | Clifton instrument identifier. |
| `instruments[].intraday_supported` | Whether the listed instrument is marked as supporting intraday pricing. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].published_at` | Publication time when known. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |
| `instruments[].symbol_as_of` | Date for which the symbol-to-instrument relation was resolved. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
| `unsupported_count` | Listings in the cohort outside the service’s supported coverage. |

#### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Symbols. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `instruments` | Securities or listings eligible for the selected asset cohort. |
| `instruments[].active` | Whether the instrument is marked active. |
| `instruments[].cik` | SEC Central Index Key. |
| `instruments[].currency` | Trading or denomination currency recorded for the instrument. |
| `instruments[].identity_status` | Condition of the mapping between the listed symbol and security identity. |
| `instruments[].instrument_id` | Clifton instrument identifier. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].primary_exchange` | Venue designated as the principal market for the listing. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].security_type` | Instrument classification associated with the listing or price. |
| `instruments[].share_class_figi` | Financial Instrument Global Identifier for the underlying share class. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `instruments[].identity_status` | `stable_figi`, `legacy_symbol_only` |

## Lists that depend on current records

Observe security types and exchanges in `reference` records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### List US equity instruments

```json
{"scope":"equities","version":1,"request":{"type":"instruments","cohort":"us_equities","page_size":3}}
```

Illustrative response excerpt.

```json
{
  "instruments": [
    {
      "symbol": "SAMPLE",
      "cohort": "us_equities"
    }
  ]
}
```
