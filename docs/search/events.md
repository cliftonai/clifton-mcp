# `events` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Earnings release dates and call times. Version 2 also includes issuer identifiers.

Use [company fundamentals](company-fundamentals.md) and its `events` operation for 8-K dividends, splits, and debt issuance.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `earnings` | [v1](#earnings-v1), [v2](#earnings-v2) | Find earnings release dates and call times. Use v2 for exchange and issuer CIK. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

Prefer v2 for new requests. It includes the exchange and issuer CIK (a ten-digit string when available). Use v1 for clients that depend on the original calendar response.

#### `earnings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[^\x00\s]+$` | Filter by ticker symbols. |
| `keys` | array of objects or null | No | 1–500 items | Match specific fiscal quarters by supplying a ticker, fiscal year, and quarter for each. |
| `keys[].ticker` | string | Yes | 1–32 characters. `^[^\x00\s]+$` | Trading symbol of the issuer for this exact quarter lookup. |
| `keys[].fiscal_year` | string | Yes | `^\d{4}$` | Four-digit fiscal year reported by the issuer, supplied as a string. |
| `keys[].fiscal_quarter` | string | Yes | `Q1`, `Q2`, `Q3`, `Q4` | Fiscal quarter reported by the issuer, which may differ from the calendar quarter. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `releases` | Dated earnings announcements and related call schedule details. |
| `releases[].calendar_quarter` | Calendar quarter associated with the earnings event. |
| `releases[].calendar_year` | Calendar year associated with the earnings event. |
| `releases[].call_at` | Scheduled time of the earnings call. |
| `releases[].call_date` | Day the issuer schedules its earnings discussion. |
| `releases[].call_time_raw` | Earnings call time as originally reported. |
| `releases[].confirmation_date` | Date on which the earnings schedule was confirmed. |
| `releases[].earnings_release_date` | Scheduled or reported day of the earnings announcement. |
| `releases[].fiscal_quarter` | Issuer’s fiscal quarter label for the results. |
| `releases[].fiscal_year` | Issuer’s reporting year, which can differ from the calendar year. |
| `releases[].reference` | Public citation link when available. |
| `releases[].ticker` | Trading symbol of the issuer whose earnings event is scheduled. |
| `releases[].time_of_day` | Reported timing relative to the trading session, such as before or after the market closes. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `earnings` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[^\x00\s]+$` | Filter by ticker symbols. |
| `keys` | array of objects or null | No | 1–500 items | Match specific fiscal quarters by supplying a ticker, fiscal year, and quarter for each. |
| `keys[].ticker` | string | Yes | 1–32 characters. `^[^\x00\s]+$` | Trading symbol of the issuer for this exact quarter lookup. |
| `keys[].fiscal_year` | string | Yes | `^\d{4}$` | Four-digit fiscal year reported by the issuer, supplied as a string. |
| `keys[].fiscal_quarter` | string | Yes | `Q1`, `Q2`, `Q3`, `Q4` | Fiscal quarter reported by the issuer, which may differ from the calendar quarter. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `releases` | Dated earnings announcements and related call schedule details. |
| `releases[].calendar_quarter` | Calendar quarter associated with the earnings event. |
| `releases[].calendar_year` | Calendar year associated with the earnings event. |
| `releases[].call_at` | Scheduled time of the earnings call. |
| `releases[].call_date` | Day the issuer schedules its earnings discussion. |
| `releases[].call_time_raw` | Earnings call time as originally reported. |
| `releases[].confirmation_date` | Date on which the earnings schedule was confirmed. |
| `releases[].earnings_release_date` | Scheduled or reported day of the earnings announcement. |
| `releases[].exchange` | Exchange of the security associated with the earnings schedule. |
| `releases[].fiscal_quarter` | Issuer’s fiscal quarter label for the results. |
| `releases[].fiscal_year` | Issuer’s reporting year, which can differ from the calendar year. |
| `releases[].issuer_cik` | SEC Central Index Key of the issuer. |
| `releases[].reference` | Public citation link when available. |
| `releases[].ticker` | Trading symbol of the issuer whose earnings event is scheduled. |
| `releases[].time_of_day` | Reported timing relative to the trading session, such as before or after the market closes. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

See the request tables for the enumerated filter values. No additional response vocabularies are fixed.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find upcoming and reported Apple earnings dates (v2)

```json
{"scope":"events","version":2,"request":{"type":"earnings","tickers":["AAPL"],"page_size":10}}
```

Illustrative response excerpt.

```json
{
  "releases": [
    {
      "ticker": "AAPL",
      "fiscal_year": "2026",
      "fiscal_quarter": "Q4",
      "earnings_release_date": "2026-11-02",
      "exchange": "NASDAQ",
      "issuer_cik": "0000320193"
    }
  ]
}
```

### Read earnings dates using the v1 response

```json
{"scope":"events","version":1,"request":{"type":"earnings","tickers":["AAPL"],"page_size":10}}
```

Illustrative response excerpt.

```json
{
  "releases": [
    {
      "ticker": "AAPL",
      "fiscal_year": "2026",
      "fiscal_quarter": "Q4",
      "earnings_release_date": "2026-11-02"
    }
  ]
}
```
