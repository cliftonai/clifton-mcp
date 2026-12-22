# `sec` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

SEC filing metadata such as accession numbers, filing dates, and primary documents.

Use [company fundamentals](company-fundamentals.md) for extracted figures and [retrieve](../clifton_retrieve.md#edgar) for passages from a filing.

## Operations

| Type | Versions |
| --- | --- |
| `filings` | [v1](#filings-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `filings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `filing_ids` | array of strings or null | No | 1–500 items. Each item: 1–256 characters | Filing ids. |
| `accession_numbers` | array of strings or null | No | 1–100 items. Each item: `^[0-9]{10}-[0-9]{2}-[0-9]{6}$` | SEC filing accession numbers to match. |
| `ciks` | array of integers or null | No | 1–1000 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `tickers` | array of strings or null | No | 1–100 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `form_types` | array of strings or null | No | 1–50 items. Each item: 1–40 characters | SEC form types to include. |
| `filed_since` | string or null | No | YYYY-MM-DD | Earliest filing date. |
| `filed_until` | string or null | No | YYYY-MM-DD | Latest filing date. |
| `sort` | string | No | `accession`, `newest`. Default `accession` | `accession` (default) orders by accession number. `newest` orders by filing date, latest first, and requires at least one of `filing_ids`, `accession_numbers`, `ciks`, or `tickers`. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `filings` | SEC filing index entries matching the requested issuers, forms, and dates. |
| `filings[].accession_number` | SEC accession number for the filing. |
| `filings[].cik` | SEC Central Index Key. |
| `filings[].company_name` | Name of the company associated with the SEC registrant. |
| `filings[].filing_date` | Day the disclosure was submitted to the SEC. |
| `filings[].filing_id` | Clifton’s identifier for the filing index record. |
| `filings[].form_type` | SEC form type as reported by the filing. |
| `filings[].main_document` | Filename of the primary filing document. |
| `filings[].reference` | Public citation link when available. |
| `filings[].report_date` | Period end or event date covered by the SEC filing. |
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

No fixed response vocabularies.

## Lists that depend on current records

Form types are observed in `filings`. Use the forms relevant to your issuer and filing period.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find Apple 10-K filings

```json
{"scope":"sec","version":1,"request":{"type":"filings","ciks":[320193],"form_types":["10-K"],"filed_since":"2024-01-01","page_size":50}}
```

Illustrative response excerpt.

```json
{
  "filings": [
    {
      "cik": 320193,
      "form_type": "10-k",
      "filing_date": "2024-11-01",
      "reference": "https://www.sec.gov/Archives/edgar/data/320193/000032019324000123/0000320193-24-000123-index.htm"
    }
  ],
  "reference": [
    "https://www.sec.gov/Archives/edgar/data/320193/000032019324000123/0000320193-24-000123-index.htm"
  ]
}
```
