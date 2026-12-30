# `stocks` search scope

> Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

US-listed stock instruments and reference records, plus screens by market cap, company identifiers and tickers, and sector and industry classifications.

Call [`scan_fields`](#scan_fields-v1) for field definitions and capabilities. The list can include date-restricted fields whose outputs are unavailable for the latest completed session. Use `scan_field_values` with a classification `field` to list its observed labels. See [Released scan fields](#released-scan-fields) for the available outputs and the `filter_by` grammar.

Use [companies](companies.md) for company directory rows or [entities](entities.md) for identifier matching. [`equities`](equities.md) lists the broader US equity cohort. The `stocks` versions of `instruments` and `reference` limit listings to stocks.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `instruments` | [v1](#instruments-v1) | List tracked instruments in a `cohort` with their instrument IDs. |
| `reference` | [v1](#reference-v1) | Look up listing attributes using trading `symbols`, composite FIGIs in `instrument_ids`, or the listing name. |
| `scan` | [v1](#scan-v1) | Screen US-listed companies with `filter_by` or return `data_fields` for specified `tickers`. |
| `scan_field_values` | [v1](#scan_field_values-v1) | List observed labels for a released classification `field`. |
| `scan_fields` | [v1](#scan_fields-v1) | List scan field definitions with their output, filter, and sort capabilities. Some listed definitions can be unavailable for the latest session; the stocks reference lists the fields you can use. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

For these listings, `instrument_id` is the composite Financial Instrument Global Identifier (FIGI). The ID may be null in `reference` when the listing has no composite FIGI.

### `instruments` (v1)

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
| `instruments[].instrument_id` | Composite FIGI of the listing. |
| `instruments[].intraday_supported` | Whether the listed instrument is marked as supporting intraday pricing. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].published_at` | Publication time when known. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |
| `instruments[].symbol_as_of` | Date for which the symbol-to-instrument relation was resolved. |
| `unsupported_count` | Listings in the cohort outside the service’s supported coverage. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Exact trading symbols of the stock listings to match. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

**Returns**

| Field | Meaning |
| --- | --- |
| `instruments` | Listing reference records that match the requested selectors. |
| `instruments[].active` | Whether the instrument is marked active. |
| `instruments[].cik` | SEC Central Index Key. |
| `instruments[].currency` | Trading or denomination currency recorded for the instrument. |
| `instruments[].identity_status` | Condition of the mapping between the listed symbol and security identity. |
| `instruments[].instrument_id` | Composite FIGI of the listing. May be null when the listing has no composite FIGI. |
| `instruments[].name` | Name supplied for this record. |
| `instruments[].primary_exchange` | Venue designated as the principal market for the listing. |
| `instruments[].reference` | Public citation link when available. |
| `instruments[].security_type` | Security classification of the listing. |
| `instruments[].share_class_figi` | Financial Instrument Global Identifier for the underlying share class. |
| `instruments[].symbol` | Trading symbol assigned to this instrument listing. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `scan` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `universe` | object | No | — | Group of stocks to scan. |
| `universe.kind` | string | No | `us_listed_companies`. Default `us_listed_companies` | Stock universe to screen. |
| `universe.index_id` | string or null | No | `sp500` | Restrict the scan to companies in the selected index. |
| `tickers` | array of strings or null | No | 1–100 items | Filter by ticker symbols. |
| `filter_by` | object or null | No | — | Filter companies with the operators in [Released scan fields](#released-scan-fields). Check `scan_fields` for current capabilities. |
| `sort_by` | string | No | Use a sortable field from `scan_fields`. Default `entity_id` | Field used to order results. |
| `descending` | boolean | No | Default `false` | Sort from highest to lowest when true. |
| `data_fields` | array of strings | No | 1–20 items | Output fields to return. Defaults to `name` and `primary_ticker`. Use `filter_by` to select matches. |
| `session_date` | string or null | No | YYYY-MM-DD | Trading session for a new scan. Defaults to the latest completed NYSE session. Any other date returns 422. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `companies` | Company result rows for the selected stocks or issuers. |
| `companies[].entity_id` | Clifton identifier for the entity. |
| `companies[].instrument_ids` | Composite FIGIs of the corresponding stock listings. |
| `companies[].matched_tickers` | Requested tickers that matched this company. |
| `companies[].reference` | Public citation link when available. |
| `companies[].values` | Result cells keyed by the requested output fields and fields used to evaluate the scan. |
| `companies[].values.*` | Entry keyed by the corresponding field or dimension name. |
| `companies[].values.*.formula_version` | Version of the formula used for the field or measure. |
| `companies[].values.*.null_reason` | Machine-readable reason why a value is null. |
| `companies[].values.*.period_end` | End date of the reported period. |
| `companies[].values.*.price_date` | Trading or valuation day of the underlying quote. |
| `companies[].values.*.unit` | Unit of the reported value. |
| `companies[].values.*.value` | Value for the associated field in the reported unit. |
| `coverage` | Reported coverage of the requested selection. |
| `coverage.evaluation_complete` | True when every candidate can be evaluated. False when unresolved listings, indeterminate filters, or missing sort inputs prevent complete evaluation. |
| `coverage.excluded_count` | Candidate companies whose inputs show they fail the requested filters. |
| `coverage.missing_fields` | Counts of records missing a field requested for the scan selection. |
| `coverage.missing_fields.*` | Entry keyed by the corresponding field or dimension name. |
| `coverage.missing_instrument_listing_count` | Listings in the candidate companies that lack a usable instrument binding. |
| `coverage.rankable_count` | Companies that pass the filters and can be placed in the requested order. |
| `coverage.source_coverage` | Always unknown. The scan cannot establish coverage of all eligible listings in its underlying sources. |
| `coverage.universe_count` | Companies resolved into candidates before applying filters. |
| `coverage.unknown_filter_count` | Companies whose filters could not be resolved from the available inputs. |
| `coverage.unrankable_count` | Matching companies excluded because their sort value is unavailable. |
| `coverage.unrepresented_index_member_count` | Index members absent from the declared stock universe. Zero when no index is selected. |
| `coverage.unresolved_listing_count` | Listings or requested tickers that could not be resolved to a candidate company. |
| `index_as_of` | Date of the index membership snapshot. Null when no index is selected. |
| `input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `registry_version` | Version of the scan’s field definitions and available operations. |
| `session_date` | Completed trading session used for the scan. |
| `strategy` | Data families used to evaluate the requested fields, filters, and sort order. |
| `universe` | Selection of US-listed companies considered for the screen. |
| `universe.index_id` | Index used to restrict the scan. Null for a scan across the broader universe. |
| `universe.kind` | Key selecting the public US-listed company universe. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `scan_field_values` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `field` | string | Yes | Use a classification field from `scan_fields` | Classification field from `scan_fields` whose values you want to list. |

**Returns**

| Field | Meaning |
| --- | --- |
| `field` | Field key selected by the request or represented by the record. |
| `observed_only` | True indicates the labels come from classifications observed on covered companies. |
| `values` | Observed labels for the requested classification field. |
| `values[].label` | Display label of the recorded classification or fact. |
| `values[].reference` | Public citation link when available. |
| `values[].scheme` | Identifier for the classification scheme used for this label. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `scan_fields` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |

**Returns**

| Field | Meaning |
| --- | --- |
| `fields` | Definitions and capabilities of the released scan fields. |
| `fields[].canonical_field` | Company fundamentals field that this scan field reports for the period shown, or null when the scan field does not come from company fundamentals. |
| `fields[].definition` | Definition of the scan field. |
| `fields[].dependencies` | Other published field keys used to calculate this field. |
| `fields[].formula_version` | Version of the formula used for the field or measure. |
| `fields[].key` | Stable selector for the catalog entry. |
| `fields[].operators` | Comparison operators available for filtering on this field. |
| `fields[].period` | Time basis for the scan cell, such as a trading session or current classification. |
| `fields[].reference` | Public citation link when available. |
| `fields[].sortable` | Whether this field can be used to order scan results. |
| `fields[].source_family` | Data family that supplies the scan field. |
| `fields[].type` | Data type used for the field’s value and comparisons. |
| `fields[].unit` | Unit of the reported value. |
| `fields[].values_available` | Whether the operation can list observed labels for this field. |
| `registry_version` | Version of the scan’s field definitions and available operations. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `instruments[].identity_status` | `stable_figi`, `legacy_symbol_only` |
| `scan` v1 | `universe.kind` | `us_listed_companies` |
| `scan` v1 | `universe.index_id` | `sp500` |
| `scan` v1 | `coverage.source_coverage` | `unknown` |
| `scan_field_values` v1 | `observed_only` | `true` |

### Released scan fields

Stock scans use the latest completed NYSE session. Date-restricted fields are usable only when that session falls within the release window. To request one, explicitly set `session_date` to that session. See [Release in effect](#release-in-effect) for the dates.

| Field | Meaning | Unit | Output | Filter operators | Sort | Values listable |
| --- | --- | --- | --- | --- | --- | --- |
| `entity_id` | Company identifier usable in entity lookup | — | Yes | `$eq`, `$in` | Yes | No |
| `industry_group_name` | Group of related industries within the sector | — | Yes | `$eq`, `$in` | Yes | Yes |
| `industry_name` | Industry classification within the group | — | Yes | `$eq`, `$in` | Yes | Yes |
| `market_cap` | Market value of the company’s outstanding shares | `USD` | Yes | `$eq`, `$in`, `$gt`, `$gte`, `$lt`, `$lte` | Yes | No |
| `name` | Company display name | — | Yes | `$eq`, `$in` | Yes | No |
| `net_income_ttm` | Net income attributable to parent | `USD` | Within release window | — | No | No |
| `pb_ratio` | Market capitalization divided by parent stockholders’ equity | `pure` | Within release window | — | No | No |
| `primary_ticker` | Symbol of the company’s principal listing | — | Yes | `$eq`, `$in` | Yes | No |
| `revenue_ttm` | Reported total or the reconciled customer and operating licensing lines in the same statement | `USD` | Within release window | — | No | No |
| `sector_name` | Broadest industry classification assigned to the company | — | Yes | `$eq`, `$in` | Yes | Yes |

Use `$and` and `$or` with arrays of predicates. Comparisons name a field and give its operator and operand. A filter supports up to 20 comparisons, 4 levels of nesting, and 100 values per `$in` list.

For example, `"filter_by":{"market_cap":{"$gte":1000000000}}` screens for market caps of at least $1 billion. A company’s `market_cap` can be null when valuation inputs are unavailable. If the cell is returned, its `null_reason` can be `missing_valuation_inputs`. When a missing market cap leaves the filter undecidable, the company is counted under `market_cap` in `coverage.missing_fields` and in `coverage.unknown_filter_count`. Only definite matches can appear in the results.

## Release in effect

The release covers fiscal period ends and price observation dates from 2025-12-15 through 2026-12-14, inclusive. Fields marked `current` are classifications for stock scans and use the scan session.

| Field | Meaning | Released periods | Unit | Operations |
| --- | --- | --- | --- | --- |
| `net_income` | See scan field definitions | `TTM` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1) |
| `revenue` | See scan field definitions | `TTM` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1) |
| `market_cap` | Market value of the company’s outstanding shares | `snapshot` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1) |
| `pb_ratio` | Market capitalization divided by parent stockholders’ equity | `snapshot` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1) |
| `sector_name` | Broadest industry classification assigned to the company | `current` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1), [`stocks/scan_field_values`](stocks.md#scan_field_values-v1) |
| `industry_group_name` | Group of related industries within the sector | `current` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1), [`stocks/scan_field_values`](stocks.md#scan_field_values-v1) |
| `industry_name` | Industry classification within the group | `current` | — | [`stocks/scan`](stocks.md#scan-v1), [`stocks/scan_fields`](stocks.md#scan_fields-v1), [`stocks/scan_field_values`](stocks.md#scan_field_values-v1) |

## Lists that depend on current records

Call [`scan_field_values`](#scan_field_values-v1) to list observed labels for `industry_group_name`, `industry_name`, `sector_name`.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Discover stock scan fields available to your account

```json
{"scope":"stocks","version":1,"request":{"type":"scan_fields","page_size":10}}
```

Illustrative response excerpt.

```json
{
  "fields": [
    {
      "key": "market_cap",
      "definition": "Market value of the company’s outstanding shares.",
      "sortable": true
    }
  ]
}
```

### List public sector names

```json
{"scope":"stocks","version":1,"request":{"type":"scan_field_values","field":"sector_name"}}
```

Illustrative response excerpt.

```json
{
  "values": [
    {
      "label": "Information Technology"
    }
  ]
}
```

### Get company names, primary tickers, and sectors for Apple and Microsoft

```json
{"scope":"stocks","version":1,"request":{"type":"scan","tickers":["AAPL","MSFT"],"data_fields":["name","primary_ticker","sector_name"]}}
```

Illustrative response excerpt.

```json
{
  "companies": [
    {
      "values": {
        "name": {
          "value": "Apple Inc."
        },
        "primary_ticker": {
          "value": "AAPL"
        },
        "sector_name": {
          "value": "Information Technology"
        }
      }
    }
  ]
}
```

### Screen for stocks in the Information Technology sector

```json
{"scope":"stocks","version":1,"request":{"type":"scan","tickers":["AAPL","MSFT","XOM"],"filter_by":{"sector_name":{"$eq":"Information Technology"}},"data_fields":["name","primary_ticker","sector_name"]}}
```

Illustrative response excerpt.

```json
{
  "companies": [
    {
      "values": {
        "name": {
          "value": "Apple Inc."
        },
        "primary_ticker": {
          "value": "AAPL"
        },
        "sector_name": {
          "value": "Information Technology"
        }
      }
    },
    {
      "values": {
        "name": {
          "value": "Microsoft Corporation"
        },
        "primary_ticker": {
          "value": "MSFT"
        },
        "sector_name": {
          "value": "Information Technology"
        }
      }
    }
  ],
  "coverage": {
    "excluded_count": 1,
    "evaluation_complete": true
  }
}
```

### Screen S&P 500 companies by market cap

```json
{"scope":"stocks","version":1,"request":{"type":"scan","universe":{"index_id":"sp500"},"data_fields":["name","market_cap"],"sort_by":"market_cap","descending":true,"max_results":5}}
```

Illustrative response excerpt.

```json
{
  "universe": {
    "index_id": "sp500"
  },
  "index_as_of": "2026-12-11",
  "coverage": {
    "unrepresented_index_member_count": 1
  },
  "companies": [
    {
      "values": {
        "name": {
          "value": "Example Company"
        },
        "market_cap": {
          "value": "10000000000"
        }
      }
    }
  ]
}
```
