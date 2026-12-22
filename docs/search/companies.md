# `companies` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Company identities and listings, including tickers by SEC CIK and listed-market reference data.

Use [entities](entities.md) for cross-domain identity matching and [equities](equities.md) for security-level instrument IDs.

## Operations

| Type | Versions |
| --- | --- |
| `companies` | [v1](#companies-v1) |
| `listings` | [v1](#listings-v1) |
| `tickers` | [v1](#tickers-v1) |
| `universe` | [v1](#universe-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `companies` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `normalized_tickers` | array of strings or null | No | 1–100 items | Normalized tickers. |
| `ciks` | array of strings or null | No | 1–100 items | SEC Central Index Keys (CIKs). |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `companies` | Company result rows for the selected stocks or issuers. |
| `companies[].cik` | SEC Central Index Key. |
| `companies[].is_current_ticker` | True when the issuer currently uses this trading symbol. |
| `companies[].is_primary` | True when this is the primary listing or symbol recorded for the issuer. |
| `companies[].name` | Name supplied for this record. |
| `companies[].reference` | Public citation link when available. |
| `companies[].ticker` | Trading symbol associated with the company listing. |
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

#### `listings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `isins` | array of strings or null | No | 1–500 items. Each item: `^[A-Z]{2}[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `listings` | Trading venues and symbols associated with the public company. |
| `listings[].cik` | SEC Central Index Key. |
| `listings[].country` | Country in which the listing’s exchange operates. |
| `listings[].exchange` | Venue on which the security or fund class is listed. |
| `listings[].name` | Name supplied for this record. |
| `listings[].note` | Additional qualification supplied with the listing. |
| `listings[].published_at` | Publication time when known. |
| `listings[].reference` | Public citation link when available. |
| `listings[].ticker` | Trading symbol associated with the company listing. |
| `listings[].ticker_key` | Normalized lookup key for the trading symbol. |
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

#### `tickers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ciks` | array of integers or null | No | 1–500 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `source` | string or null | No | `sec_edgar`, `clifton_company_reference` | Only rows from this source. Required when ciks are omitted. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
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
| `tickers` | Trading symbols and listing attributes associated with the requested SEC registrants. |
| `tickers[].cik` | SEC Central Index Key. |
| `tickers[].company_name` | Name of the company associated with the SEC registrant. |
| `tickers[].is_current_ticker` | True when the issuer currently uses this trading symbol. |
| `tickers[].is_etf` | Whether the row identifies an exchange-traded fund. |
| `tickers[].is_primary` | True when this is the primary listing or symbol recorded for the issuer. |
| `tickers[].reference` | Public citation link when available. |
| `tickers[].ticker` | Trading symbol associated with the company listing. |

#### `universe` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `types` | array of strings or null | No | 1–20 items. Each item: 1–16 characters | Types. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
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
| `tickers` | Listed-market symbols and attributes matching the instrument type and activity filters. |
| `tickers[].active` | Whether the instrument is marked active. |
| `tickers[].cik` | SEC Central Index Key. |
| `tickers[].name` | Name supplied for this record. |
| `tickers[].primary_exchange` | Venue designated as the principal market for the listing. |
| `tickers[].reference` | Public citation link when available. |
| `tickers[].ticker` | Trading symbol associated with the company listing. |
| `tickers[].type` | Category of the quoted security associated with the trading symbol. |

## Vocabularies

No fixed response vocabularies.

## Lists that depend on current records

Listing types and exchanges depend on the records returned by `universe` and `listings`.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find tickers by CIK

```json
{"scope":"companies","version":1,"request":{"type":"tickers","ciks":[320193]}}
```

Illustrative response excerpt.

```json
{
  "tickers": [
    {
      "cik": 320193,
      "ticker": "AAPL",
      "is_etf": false
    }
  ]
}
```
