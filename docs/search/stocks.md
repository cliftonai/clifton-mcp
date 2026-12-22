# `stocks` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

US-listed stock instruments and reference data, plus screening by the latest close and other available fields. Metrics, fields, and periods depend on your account.

Call `scan_fields` for available fields and their capabilities. Use `scan_field_values` with a classification name field to list its observed labels, then use `scan` to match companies. Read the `filter_by` grammar from the `scan` entry in live discovery.

Use [companies](companies.md) for company directory rows, [entities](entities.md) for identifier matching, or [equities](equities.md) for instrument reference data.

## Operations

| Type | Versions |
| --- | --- |
| `instruments` | [v1](#instruments-v1) |
| `reference` | [v1](#reference-v1) |
| `scan` | [v1](#scan-v1) |
| `scan_field_values` | [v1](#scan_field_values-v1) |
| `scan_fields` | [v1](#scan_fields-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The public release policy limits scan output and selectors. It also limits the catalog and listing operations to the field capabilities below.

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

#### `scan` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `universe` | object | No | — | Group of stocks to scan. |
| `universe.kind` | string | No | `us_listed_companies`. Default `us_listed_companies` | Stock universe to screen. |
| `tickers` | array of strings or null | No | 1–100 items | Filter by ticker symbols. |
| `filter_by` | object or null | No | — | Filter expression on fields available to your account. |
| `sort_by` | string | No | Use a sortable field from `scan_fields`. Default `entity_id` | Field used to order results. |
| `descending` | boolean | No | Default `false` | Sort from highest to lowest when true. |
| `data_fields` | array of strings | No | 1–20 items | Account-available data fields to return or filter by. |
| `session_date` | string or null | No | YYYY-MM-DD | Trading session to screen. Defaults to the last completed NYSE session. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `companies` | Company result rows for the selected stocks or issuers. |
| `companies[].entity_id` | Clifton identifier for the entity. |
| `companies[].instrument_ids` | Clifton instrument identifiers for the matching listings. |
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
| `coverage.unresolved_listing_count` | Listings or requested tickers that could not be resolved to a candidate company. |
| `input_fingerprint` | Fingerprint of the calculation inputs used for this result. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `registry_version` | Version of the field definitions used by the scan. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
| `session_date` | Completed trading session used for the scan. |
| `strategy` | Data families used to evaluate the requested fields, filters, and sort order. |
| `universe` | Selection of US-listed companies considered for the screen. |
| `universe.kind` | Key selecting the public US-listed company universe. |

#### `scan_field_values` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `field` | string | Yes | Use a classification field from `scan_fields` | Classification field from `scan_fields` whose values you want to list. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `field` | Field key selected by the request or represented by the record. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `observed_only` | True indicates the labels come from classifications observed on covered companies. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
| `values` | Observed labels for the requested classification field. |
| `values[].label` | Display label of the recorded classification or fact. |
| `values[].reference` | Public citation link when available. |
| `values[].scheme` | Identifier for the classification scheme used for this label. |

#### `scan_fields` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `fields` | Definitions and capabilities of the released scan fields. |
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
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `registry_version` | Version of the field definitions used by the scan. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `instruments[].identity_status` | `stable_figi`, `legacy_symbol_only` |
| `scan` v1 | `universe.kind` | `us_listed_companies` |
| `scan` v1 | `coverage.source_coverage` | `unknown` |
| `scan_field_values` v1 | `observed_only` | `true` |

### Released scan fields

Capabilities as of 2026-12-21. The released set and window can change. Call `scan_fields` for your account’s current field list and capabilities.

| Field | Meaning | Unit | Output | Filter operators | Sort |
| --- | --- | --- | --- | --- | --- |
| `close` | Price per share at the end of the trading session | `USD` | Yes | `$eq`, `$in`, `$gt`, `$gte`, `$lt`, `$lte` | Yes |
| `entity_id` | Company identifier usable in entity lookup | — | Yes | `$eq`, `$in` | Yes |
| `industry_group_name` | Group of related industries within the sector | — | Yes | `$eq`, `$in` | Yes |
| `industry_name` | Industry classification within the group | — | Yes | `$eq`, `$in` | Yes |
| `market_cap` | Market value of the company’s outstanding shares | `USD` | Date-limited. Unavailable in new scans on 2026-12-21 | — | No |
| `name` | Company display name | — | Yes | `$eq`, `$in` | Yes |
| `pb_ratio` | Market capitalization divided by parent stockholders’ equity | `pure` | Date-limited. Unavailable in new scans on 2026-12-21 | — | No |
| `primary_ticker` | Symbol of the company’s principal listing | — | Yes | `$eq`, `$in` | Yes |
| `sector_name` | Broadest industry classification assigned to the company | — | Yes | `$eq`, `$in` | Yes |

Use `$and` and `$or` with arrays of predicates. Comparisons name a field and give its operator and operand. A filter supports up to 20 comparisons, 4 levels of nesting, and 100 values per `$in` list.

For example, `"filter_by":{"close":{"$gte":100}}` screens for closing prices of at least $100. A company’s `close` can be null even for the latest completed session when valuation inputs are unavailable. If the cell is returned, its `null_reason` can be `missing_valuation_inputs`. When a missing close leaves the filter undecidable, the company is counted under `close` in `coverage.missing_fields` and in `coverage.unknown_filter_count`. Only definite matches can appear in the results.

A new scan uses only the latest completed NYSE session. To request either date-limited output, explicitly set `session_date` to that session, and it must fall within 2025-12-15 through 2026-12-14 inclusive. The request returns 422 if the date is omitted, outside the window, or differs from the latest completed session. As of 2026-12-21 no new scan can request those two outputs. A scan for other released fields can still run without a date.

## Lists that depend on current records

Call `scan_field_values` with a released classification name field to list observed labels.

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
      "key": "close",
      "definition": "Price per share at the end of the trading session.",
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
