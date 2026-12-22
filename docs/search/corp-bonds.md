# `corp-bonds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Corporate bond instruments, reference records, and call schedules.

Use [bonds](bonds.md) for other bond cohorts and for exchange-listed notes and their documents.

## Operations

| Type | Versions |
| --- | --- |
| `call_schedule` | [v1](#call_schedule-v1) |
| `instruments` | [v1](#instruments-v1) |
| `reference` | [v1](#reference-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `call_schedule` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `isins` | array of strings | Yes | 1–100 items | Filter by ISIN identifiers. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `calls` | Contractual early redemption dates and prices. |
| `calls[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `calls[].call_price` | Redemption price specified for the call. |
| `calls[].call_type` | Contractual category of an early redemption option. |
| `calls[].instrument_id` | Clifton instrument identifier. |
| `calls[].reference` | Public citation link when available. |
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

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `corporate`. Default `corporate` | Group of securities to query. |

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
| `isins` | array of strings or null | No | 1–100 items | Filter by ISIN identifiers. |
| `cusips` | array of strings or null | No | 1–100 items | Filter by CUSIP identifiers. |
| `tickers` | array of strings or null | No | 1–100 items | Filter by ticker symbols. |
| `issuer` | string or null | No | 2–255 characters | Issuer. |
| `bond_types` | array of strings | No | At least 1 item. Each item: `corporate`. Default `["corporate"]` | Bond types. |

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
| `securities` | Corporate debt instruments with their published terms. |
| `securities[].bond_type` | Category of debt instrument. |
| `securities[].call_schedule_truncated` | Whether the available call schedule was clipped. |
| `securities[].call_type` | Contractual category of an early redemption option. |
| `securities[].callable` | Whether the issuer has an early redemption option. |
| `securities[].convertible` | Whether the bond can convert into another security. |
| `securities[].coupon` | Stated coupon for the debt security. |
| `securities[].coupon_frequency` | Frequency of scheduled coupon payments. |
| `securities[].coupon_type` | Interest-payment structure, such as fixed, floating, or zero coupon. |
| `securities[].currency` | Denomination used for bond principal and stated payment amounts. |
| `securities[].description` | Instrument terms or designation supplied in the reference record. |
| `securities[].instrument_id` | Clifton instrument identifier. |
| `securities[].issue_date` | Date on which the debt was issued. |
| `securities[].issue_minimum_denomination` | Smallest face amount in which the security was offered. |
| `securities[].issue_size` | Principal amount of the offering reported with the security terms. |
| `securities[].issuer` | Organization obligated to make payments on the debt. |
| `securities[].issuer_ratings` | Issuer credit ratings keyed by rating agency. |
| `securities[].issuer_ratings.*` | Issuer credit rating from the agency named by the key. |
| `securities[].maturity_date` | Final scheduled date for repayment of principal. |
| `securities[].next_call_date` | Earliest upcoming day on which the issuer may redeem the instrument. |
| `securities[].next_call_price` | Price payable on the next scheduled issuer redemption. |
| `securities[].offering_regulation` | Regulatory basis under which the securities were offered. |
| `securities[].original_issue_size` | Total principal initially offered at issuance. |
| `securities[].par_value` | Face amount on which principal and coupon payments are based. |
| `securities[].perpetual` | Whether the instrument has no scheduled final maturity. |
| `securities[].puttable` | Whether holders may require early repayment under the terms. |
| `securities[].rating_scope` | Identifies whether the credit assessment describes the issue or the issuer. |
| `securities[].reference` | Public citation link when available. |
| `securities[].sector` | Broad industry classification of the issuer. |
| `securities[].seniority` | Payment priority relative to the issuer’s other debt. |
| `securities[].sinking_fund` | Whether the terms require scheduled retirement of principal before maturity. |
| `securities[].status` | Lifecycle or reporting status of the record. |
| `securities[].subsector` | More specific industry grouping within the issuer’s sector. |
| `securities[].ticker` | Trading symbol or associated issuer symbol from the bond reference record. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `securities[].rating_scope` | `issuer` |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find reference data for Apple corporate bonds

```json
{"scope":"corp-bonds","version":1,"request":{"type":"reference","tickers":["AAPL"],"page_size":2}}
```

Illustrative response excerpt.

```json
{
  "securities": [
    {
      "ticker": "AAPL",
      "bond_type": "corporate",
      "currency": "USD"
    }
  ]
}
```
