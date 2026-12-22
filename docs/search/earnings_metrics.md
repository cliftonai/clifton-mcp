# `earnings_metrics` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Issuer-reported adjusted margins from earnings disclosures.

Use [company fundamentals](company-fundamentals.md) for statement data or [events](events.md) for the earnings calendar.

## Operations

| Type | Versions |
| --- | --- |
| `adjusted_margins` | [v1](#adjusted_margins-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `adjusted_margins` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–100 items. Each item: `^[A-Z0-9][A-Z0-9.\-/]{0,31}$` | Filter by ticker symbols. |
| `metrics` | array of strings | No | 1–2 items. Each item: `gross_margin_adjusted`, `is_adj_operating_margin` | Metric keys to return. |
| `period_start` | string or null | No | YYYY-MM-DD | Period start. |
| `period_end` | string or null | No | YYYY-MM-DD | Period end. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `facts` | Adjusted figures from issuer earnings materials. |
| `facts[].basis` | Basis for the reported or calculated value. |
| `facts[].basis_key` | Normalized key for the stated reporting basis. |
| `facts[].basis_label` | Label used to describe the reporting basis. |
| `facts[].fiscal_quarter` | Issuer’s fiscal quarter label for the results. |
| `facts[].fiscal_year` | Issuer’s reporting year, which can differ from the calendar year. |
| `facts[].issuer_id` | Identifier for the reporting company. |
| `facts[].metric` | Metric key used to identify this observation. |
| `facts[].metric_label` | Display text describing the measure from the issuer’s disclosure. |
| `facts[].period_end` | End date of the reported period. |
| `facts[].period_start` | Start date of the reported period. |
| `facts[].published_at` | Publication time when known. |
| `facts[].reference` | Public citation link when available. |
| `facts[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `facts[].unit` | Unit of the reported value. |
| `facts[].value` | Value for the associated field in the reported unit. |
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
| `adjusted_margins` v1 | `facts[].metric` | `gross_margin_adjusted`, `is_adj_operating_margin` |
| `adjusted_margins` v1 | `facts[].basis` | `adjusted` |
| `adjusted_margins` v1 | `facts[].fiscal_quarter` | `Q1`, `Q2`, `Q3`, `Q4` |
| `adjusted_margins` v1 | `facts[].unit` | `ratio` |
| `adjusted_margins` v1 | `metrics` | `gross_margin_adjusted`, `is_adj_operating_margin` |

### Fact codes

| Field or metric | Meaning | Unit |
| --- | --- | --- |
| `gross_margin_adjusted` | Issuer-reported adjusted gross margin. | `ratio` |
| `is_adj_operating_margin` | Issuer-reported adjusted operating margin. | `ratio` |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find adjusted margins from Nvidia earnings

```json
{"scope":"earnings_metrics","version":1,"request":{"type":"adjusted_margins","tickers":["NVDA"],"period_start":"2026-09-01","period_end":"2026-12-01","page_size":5}}
```

Illustrative response excerpt.

```json
{
  "facts": [
    {
      "ticker": "NVDA",
      "metric": "gross_margin_adjusted",
      "period_end": "2026-10-25",
      "value": "0.74900",
      "unit": "ratio"
    }
  ]
}
```
