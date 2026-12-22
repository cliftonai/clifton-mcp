# `bankruptcy` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

US business Chapter 11 and Chapter 7 cases, docket entries, available documents, case events, court filing listings, and links across cases and to SEC filers. For `cases`, give at least one of `docket_ids`, `filed_from`, `name`, or `ciks`.

For SEC filing dates and accessions, use [SEC filings](sec.md).

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `case_events` | [v1](#case_events-v1) | Find selected milestones in bankruptcy cases. |
| `case_links` | [v1](#case_links-v1) | Look up relationships between bankruptcy cases. |
| `cases` | [v1](#cases-v1) | Find bankruptcy cases by `docket_ids`, debtor name, or SEC filer `ciks`. Use `court_ids`, `filed_from`, and `filed_to` to search by court and filing date. |
| `court_filings` | [v1](#court_filings-v1) | List court filing records and document availability for the supplied `docket_ids`. |
| `docket_entries` | [v1](#docket_entries-v1) | Read the docket descriptions and dates of filings in a case. |
| `documents` | [v1](#documents-v1) | Locate documents and available PDFs for bankruptcy dockets. |
| `issuer_links` | [v1](#issuer_links-v1) | Connect bankruptcy cases to SEC issuers. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

#### `case_events` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `events` | array of strings or null | No | At least 1 item. Each item: `petition_filed`, `dip_motion_filed`, `jointly_administered`, `sale_motion_filed`, `sale_approved`, `plan_filed`, `plan_confirmed`, `converted`, `dismissed` | Match the selected milestones in a bankruptcy case. |

**Returns**

| Field | Meaning |
| --- | --- |
| `case_events` | Procedural milestones identified in bankruptcy dockets. |
| `case_events[].date_filed` | Date the court docket records for the filing or entry. |
| `case_events[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `case_events[].entry_id` | Key identifying the specific entry within the court docket. |
| `case_events[].event` | Milestone in the bankruptcy proceeding identified from the court record. |
| `case_events[].evidence` | Court text or record information supporting the identified milestone. |
| `case_events[].reference` | Public citation link when available. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `case_links` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |

**Returns**

| Field | Meaning |
| --- | --- |
| `case_links` | Associations between bankruptcy proceedings identified from court records. |
| `case_links[].chapter` | Chapter of the US Bankruptcy Code under which the case was filed. |
| `case_links[].cik` | SEC Central Index Key. |
| `case_links[].date_filed` | Date the court docket records for the filing or entry. |
| `case_links[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `case_links[].matched_name` | Name or identifier that accounted for the identity match. |
| `case_links[].method` | Evidence used to establish the connection between the two proceedings. |
| `case_links[].reference` | Public citation link when available. |
| `case_links[].related_chapter` | Bankruptcy Code chapter of the linked proceeding. |
| `case_links[].related_date_filed` | Date the court opened the linked proceeding. |
| `case_links[].related_docket_id` | Identifier of the other proceeding, usable in bankruptcy requests. |
| `case_links[].relation` | Nature of the link between the named proceedings, such as joint administration. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `cases` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `name` | string or null | No | At most 200 characters | Case name or substring. Give at least three characters, excluding spaces and punctuation used to separate words. |
| `ciks` | array of strings or null | No | 1–500 items. Each item: `^[0-9]{10}$` | SEC Central Index Keys (CIKs). |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |
| `court_ids` | array of strings or null | No | 1–100 items. Each item: `^[a-z0-9]{2,20}$` | Court codes to match. |
| `chapters` | array of strings or null | No | At least 1 item. Each item: `7`, `9`, `11`, `12`, `13`, `15` | Bankruptcy chapters to match. |

**Returns**

| Field | Meaning |
| --- | --- |
| `cases` | Bankruptcy dockets for the selected courts and debtors. |
| `cases[].assigned_to` | Judge assigned to the proceeding, as recorded by the court. |
| `cases[].case_name` | Caption used by the court to identify the proceeding. |
| `cases[].chapter` | Chapter of the US Bankruptcy Code under which the case was filed. |
| `cases[].court` | Federal bankruptcy court hearing the case. |
| `cases[].court_id` | Court code for selecting a bankruptcy jurisdiction. |
| `cases[].date_filed` | Date the court docket records for the filing or entry. |
| `cases[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `cases[].docket_number` | Court docket number for the case. |
| `cases[].pacer_case_id` | Case key assigned by the federal courts’ public records system. |
| `cases[].reference` | Public citation link when available. |
| `cases[].trustee` | Court-appointed trustee recorded for the proceeding. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `court_filings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |

**Returns**

| Field | Meaning |
| --- | --- |
| `court_filings` | Court case records with filing and document availability details. |
| `court_filings[].case_number` | Case number displayed on the court’s docket. |
| `court_filings[].court_id` | Court code for selecting a bankruptcy jurisdiction. |
| `court_filings[].doc_type` | Category assigned to the source document. |
| `court_filings[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `court_filings[].entry_number` | Document entry number on the court docket. |
| `court_filings[].has_document` | Whether a document is associated with the court filing record. |
| `court_filings[].label` | Display label of the recorded classification or fact. |
| `court_filings[].pacer_case_id` | Case key assigned by the federal courts’ public records system. |
| `court_filings[].reference` | Public citation link when available. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `docket_entries` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `doc_types` | array of strings or null | No | At least 1 item. Each item: `petition`, `schedules`, `first_day_motion`, `dip_financing`, `sale_bid_procedures`, `retention`, `plan`, `disclosure_statement`, `objection`, `order`, `notice`, `monthly_operating_report`, `conversion`, `dismissal`, `other` | Categories of bankruptcy docket entries to include. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `docket_entries` | Individual events or submissions recorded by the bankruptcy court. |
| `docket_entries[].date_filed` | Date the court docket records for the filing or entry. |
| `docket_entries[].description` | Docket text describing what was submitted or ordered. |
| `docket_entries[].doc_type` | Category assigned to the source document. |
| `docket_entries[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `docket_entries[].entry_id` | Key identifying the specific entry within the court docket. |
| `docket_entries[].entry_number` | Document entry number on the court docket. |
| `docket_entries[].reference` | Public citation link when available. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `document_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Court document IDs to match. |
| `recap_available` | boolean or null | No | — | Filter by whether a PDF is available in the public RECAP archive. |

**Returns**

| Field | Meaning |
| --- | --- |
| `documents` | Files associated with entries in the selected court dockets. |
| `documents[].description` | Docket text describing what was submitted or ordered. |
| `documents[].docket_id` | Proceeding in which the file was submitted. |
| `documents[].document_id` | Key of the file representation associated with the docket entry. |
| `documents[].entry_id` | Key of the entry to which the file is attached. |
| `documents[].page_count` | Number of pages in the source document, when known. |
| `documents[].recap_available` | Whether a copy is obtainable through the public court-record archive. |
| `documents[].reference` | Public citation link when available. |
| `documents[].sha256` | SHA-256 content digest used to identify the exact file. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `issuer_links` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `ciks` | array of strings or null | No | 1–500 items. Each item: `^[0-9]{10}$` | SEC Central Index Keys (CIKs). |

**Returns**

| Field | Meaning |
| --- | --- |
| `issuer_links` | Matches between bankruptcy proceedings and SEC registrants. |
| `issuer_links[].cik` | SEC Central Index Key. |
| `issuer_links[].company_name` | Name of the company associated with the SEC registrant. |
| `issuer_links[].docket_id` | Clifton’s key for querying the bankruptcy proceeding and its entries. |
| `issuer_links[].entity_id` | Clifton identifier for the entity. |
| `issuer_links[].evidence_accession_number` | SEC accession of the filing that supports the match. |
| `issuer_links[].evidence_filing_date` | SEC submission date of the filing that supports the match. |
| `issuer_links[].matched_name` | Name or identifier that accounted for the identity match. |
| `issuer_links[].method` | Evidence used to match the bankruptcy case to an SEC registrant. |
| `issuer_links[].reference` | Public citation link when available. |
| `issuer_links[].similarity` | Similarity score assigned by the lookup. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

See the request tables for the enumerated filter values. No additional response vocabularies are fixed.

## Lists that depend on current records

Court codes and names are observed in `cases` records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find recent business Chapter 11 cases

```json
{"scope":"bankruptcy","version":1,"request":{"type":"cases","chapters":["11"],"filed_from":"2026-11-01","page_size":3}}
```

Illustrative response excerpt.

```json
{
  "cases": [
    {
      "docket_id": 1,
      "case_name": "Example Debtor LLC",
      "chapter": "11"
    }
  ]
}
```
