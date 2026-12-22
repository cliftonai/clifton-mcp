# `companies` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Company identities and listings, including tickers by SEC CIK and listed-market reference data.

Use [entities](entities.md) for cross-domain identity matching and [equities](equities.md) for security-level instrument IDs.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `companies` | [v1](#companies-v1) | Get company directory records with issuer identifiers, names, and tickers. |
| `listings` | [v1](#listings-v1) | Find listing records and exchange details using `tickers` or `isins`. |
| `tickers` | [v1](#tickers-v1) | Map SEC `ciks` to ticker symbols using the selected directory `source`. |
| `universe` | [v1](#universe-v1) | List securities filtered by `types` or `active` status. Returns ticker, name, security type, CIK, primary exchange and active status. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

For `companies`, send `ciks` as zero-padded ten-digit strings, for example `["0000320193"]`. For `tickers`, send `ciks` as JSON integers, for example `[320193]`. `companies` and `listings` return CIKs as strings. The ticker rows from `tickers` and `universe` return CIKs as integers.

#### `companies` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `normalized_tickers` | array of strings or null | No | 1–100 items | Match normalized listing symbols, using a hyphen for a share-class separator. |
| `ciks` | array of strings or null | No | 1–100 items | Match stored SEC CIKs as zero-padded ten-digit strings, for example `"0000320193"`. |

**Returns**

| Field | Meaning |
| --- | --- |
| `companies` | Company result rows for the selected stocks or issuers. |
| `companies[].cik` | SEC Central Index Key. |
| `companies[].is_current_ticker` | True when the issuer currently uses this trading symbol. |
| `companies[].is_primary` | True when this is the primary listing or symbol recorded for the issuer. |
| `companies[].name` | Name supplied for this record. |
| `companies[].reference` | Public citation link when available. |
| `companies[].ticker` | Trading symbol associated with the company listing. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `listings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `isins` | array of strings or null | No | 1–500 items. Each item: `^[A-Z]{2}[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |

**Returns**

| Field | Meaning |
| --- | --- |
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

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `tickers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ciks` | array of integers or null | No | 1–500 items. Each item: At most 9999999999. >0 | Match SEC CIKs as JSON integers, for example `320193`. |
| `source` | string or null | No | `sec_edgar`, `clifton_company_reference` | Only rows from this source. Required when ciks are omitted. |

**Returns**

| Field | Meaning |
| --- | --- |
| `tickers` | Trading symbols and listing attributes associated with the requested SEC registrants. |
| `tickers[].cik` | SEC Central Index Key. |
| `tickers[].company_name` | Name of the company associated with the SEC registrant. |
| `tickers[].is_current_ticker` | True when the issuer currently uses this trading symbol. |
| `tickers[].is_etf` | Whether the row identifies an exchange-traded fund. |
| `tickers[].is_primary` | True when this is the primary listing or symbol recorded for the issuer. |
| `tickers[].reference` | Public citation link when available. |
| `tickers[].ticker` | Trading symbol associated with the company listing. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `universe` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `types` | array of strings or null | No | 1–20 items. Each item: 1–16 characters | Filter on listing security-type codes returned by the universe operation. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

**Returns**

| Field | Meaning |
| --- | --- |
| `tickers` | Listed-market symbols and attributes matching the instrument type and activity filters. |
| `tickers[].active` | Whether the instrument is marked active. |
| `tickers[].cik` | SEC Central Index Key. |
| `tickers[].name` | Name supplied for this record. |
| `tickers[].primary_exchange` | Venue designated as the principal market for the listing. |
| `tickers[].reference` | Public citation link when available. |
| `tickers[].ticker` | Trading symbol associated with the company listing. |
| `tickers[].type` | Category of the quoted security associated with the trading symbol. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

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
