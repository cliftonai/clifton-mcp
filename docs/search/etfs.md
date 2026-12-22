# `etfs` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

ETF instrument identifiers and reference data.

Use [ETF funds](etf_funds.md) for fund profiles, holdings, expenses, and distributions.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `instruments` | [v1](#instruments-v1) | List tracked instruments in a `cohort` with their instrument IDs. |
| `reference` | [v1](#reference-v1) | Look up listing attributes using trading `symbols`, composite FIGIs in `instrument_ids`, or the listing name. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

For these listings, `instrument_id` is the composite Financial Instrument Global Identifier (FIGI). The ID may be null in `reference` when the listing has no composite FIGI. For the same listing, this is the ID used by [ETF market facts](etf_funds.md#market_facts-v1). Use `reference` with `symbols` set to `["SPY"]` to look up the SPY listing.

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `us_equities`. Default `us_equities` | Group of securities to query. |

**Returns**

| Field | Meaning |
| --- | --- |
| `eligible_count` | Listings available in the requested cohort before page limits are applied. |
| `instruments` | Securities or listings eligible for the selected asset cohort. |
| `instruments[].cohort` | Instrument group selected by the query. |
| `instruments[].currency` | Trading or denomination currency recorded for the instrument. |
| `instruments[].instrument_id` | Composite FIGI of the listing. May be null in reference records. |
| `instruments[].intraday_supported` | Whether the listed instrument is marked as supporting intraday pricing. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].published_at` | Publication time when known. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |
| `instruments[].symbol_as_of` | Date for which the symbol-to-instrument relation was resolved. |
| `unsupported_count` | Listings in the cohort outside the service’s supported coverage. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Exact trading symbols of the ETF listings to match. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

**Returns**

| Field | Meaning |
| --- | --- |
| `instruments` | Securities or listings eligible for the selected asset cohort. |
| `instruments[].active` | Whether the instrument is marked active. |
| `instruments[].cik` | SEC Central Index Key. |
| `instruments[].currency` | Trading or denomination currency recorded for the instrument. |
| `instruments[].identity_status` | Condition of the mapping between the listed symbol and security identity. |
| `instruments[].instrument_id` | Composite FIGI of the listing. May be null in reference records. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].primary_exchange` | Venue designated as the principal market for the listing. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].security_type` | Instrument classification associated with the listing or price. |
| `instruments[].share_class_figi` | Financial Instrument Global Identifier for the underlying share class. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `instruments[].identity_status` | `stable_figi`, `legacy_symbol_only` |

## Lists that depend on current records

Observe security types and exchanges in `reference` records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### List ETF instruments

```json
{"scope":"etfs","version":1,"request":{"type":"instruments","cohort":"us_equities","page_size":3}}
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
