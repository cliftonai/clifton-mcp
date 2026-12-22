# `ownership` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Beneficial ownership holders, holdings, and history disclosed in Schedules 13D and 13G.

Use [insiders](insiders.md) for trades and planned sales reported on Forms 4 and 144.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `history` | [v1](#history-v1) | Follow reported stakes in selected issuers over time using `issuer_ciks`, optionally narrowed by `filer_ciks`. |
| `holders` | [v1](#holders-v1) | Find beneficial owners who report stakes in the selected issuers. |
| `holdings` | [v1](#holdings-v1) | Find the most recently reported stakes of selected beneficial-ownership filers. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

#### `history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers | Yes | 1–20 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `filer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys of the beneficial-ownership filers, supplied as integers. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `stakes` | Reported beneficial ownership positions from Schedules 13D and 13G. |
| `stakes[].accession_number` | SEC accession number for the filing. |
| `stakes[].citizenship` | Citizenship or place of organization as reported on the cover page. |
| `stakes[].class_title` | Title of the security class as reported in the filing. |
| `stakes[].copy_accession_numbers` | Other filings of this same report: co-filers who filed it again under their own CIK. Empty when it was filed once. |
| `stakes[].copy_filer_ciks` | The filer of each of those copies, in the same order. |
| `stakes[].copy_holder_ciks` | The CIK each of those copies states for this person, in the same order. Null where a copy states none. |
| `stakes[].event_date` | Date the event triggering the disclosure occurred. |
| `stakes[].exited` | Whether the holder reported exiting the stake. |
| `stakes[].filed_date` | Day the reporting person submitted the disclosure to the SEC. |
| `stakes[].filer_cik` | SEC Central Index Key of the person or entity submitting the schedule. |
| `stakes[].filer_name` | Name of the person or organization submitting the schedule. |
| `stakes[].form_type` | SEC form type as reported by the filing. |
| `stakes[].group_percent` | Combined percentage of the security class reported for a group, when disclosed. |
| `stakes[].group_shares` | What the filing states its reporting persons own together. Null unless it states a number. Never a sum of the persons. |
| `stakes[].holder_cik` | SEC Central Index Key of the beneficial owner, when identified. |
| `stakes[].holder_name` | Person or organization reported as holding the stake. |
| `stakes[].issuer_cik` | SEC Central Index Key of the issuer. |
| `stakes[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `stakes[].member_of_group` | Group membership status as indicated on the filing cover page. |
| `stakes[].percent_of_class` | Disclosed percentage of the security class beneficially owned. |
| `stakes[].person_no` | Number identifying the reporting person within the filing. |
| `stakes[].person_types` | Schedule 13D or 13G cover-page codes for the reporting person’s legal or institutional category. |
| `stakes[].reference` | Public citation link when available. |
| `stakes[].shared_dispositive` | Number of shares whose disposition the holder controls jointly. |
| `stakes[].shared_voting` | Number of shares over which the holder shares voting power. |
| `stakes[].shares` | What this person beneficially owns, as its cover page states it. |
| `stakes[].sole_dispositive` | Number of shares whose disposition the holder alone controls. |
| `stakes[].sole_voting` | Number of shares over which the holder alone has voting power. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `holders` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `cusips` | array of strings or null | No | 1–100 items. Each item: `^[0-9A-Z*@#]{9}$` | Filter by CUSIP identifiers. |
| `include_exited` | boolean | No | Default `false` | Also return positions whose most recent filing reports an exit. |

**Returns**

| Field | Meaning |
| --- | --- |
| `stakes` | Reported beneficial ownership positions from Schedules 13D and 13G. |
| `stakes[].accession_number` | SEC accession number for the filing. |
| `stakes[].citizenship` | Citizenship or place of organization as reported on the cover page. |
| `stakes[].class_title` | Title of the security class as reported in the filing. |
| `stakes[].copy_accession_numbers` | Other filings of this same report: co-filers who filed it again under their own CIK. Empty when it was filed once. |
| `stakes[].copy_filer_ciks` | The filer of each of those copies, in the same order. |
| `stakes[].copy_holder_ciks` | The CIK each of those copies states for this person, in the same order. Null where a copy states none. |
| `stakes[].event_date` | Date the event triggering the disclosure occurred. |
| `stakes[].exited` | Whether the holder reported exiting the stake. |
| `stakes[].filed_date` | Day the reporting person submitted the disclosure to the SEC. |
| `stakes[].filer_cik` | SEC Central Index Key of the person or entity submitting the schedule. |
| `stakes[].filer_name` | Name of the person or organization submitting the schedule. |
| `stakes[].form_type` | SEC form type as reported by the filing. |
| `stakes[].group_percent` | Combined percentage of the security class reported for a group, when disclosed. |
| `stakes[].group_shares` | What the filing states its reporting persons own together. Null unless it states a number. Never a sum of the persons. |
| `stakes[].holder_cik` | SEC Central Index Key of the beneficial owner, when identified. |
| `stakes[].holder_name` | Person or organization reported as holding the stake. |
| `stakes[].issuer_cik` | SEC Central Index Key of the issuer. |
| `stakes[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `stakes[].member_of_group` | Group membership status as indicated on the filing cover page. |
| `stakes[].percent_of_class` | Disclosed percentage of the security class beneficially owned. |
| `stakes[].person_no` | Number identifying the reporting person within the filing. |
| `stakes[].person_types` | Schedule 13D or 13G cover-page codes for the reporting person’s legal or institutional category. |
| `stakes[].reference` | Public citation link when available. |
| `stakes[].shared_dispositive` | Number of shares whose disposition the holder controls jointly. |
| `stakes[].shared_voting` | Number of shares over which the holder shares voting power. |
| `stakes[].shares` | What this person beneficially owns, as its cover page states it. |
| `stakes[].sole_dispositive` | Number of shares whose disposition the holder alone controls. |
| `stakes[].sole_voting` | Number of shares over which the holder alone has voting power. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `filer_ciks` | array of integers | Yes | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys of the beneficial-ownership filers, supplied as integers. |
| `include_exited` | boolean | No | Default `false` | Also return positions whose most recent filing reports an exit. |

**Returns**

| Field | Meaning |
| --- | --- |
| `stakes` | Reported beneficial ownership positions from Schedules 13D and 13G. |
| `stakes[].accession_number` | SEC accession number for the filing. |
| `stakes[].citizenship` | Citizenship or place of organization as reported on the cover page. |
| `stakes[].class_title` | Title of the security class as reported in the filing. |
| `stakes[].copy_accession_numbers` | Other filings of this same report: co-filers who filed it again under their own CIK. Empty when it was filed once. |
| `stakes[].copy_filer_ciks` | The filer of each of those copies, in the same order. |
| `stakes[].copy_holder_ciks` | The CIK each of those copies states for this person, in the same order. Null where a copy states none. |
| `stakes[].event_date` | Date the event triggering the disclosure occurred. |
| `stakes[].exited` | Whether the holder reported exiting the stake. |
| `stakes[].filed_date` | Day the reporting person submitted the disclosure to the SEC. |
| `stakes[].filer_cik` | SEC Central Index Key of the person or entity submitting the schedule. |
| `stakes[].filer_name` | Name of the person or organization submitting the schedule. |
| `stakes[].form_type` | SEC form type as reported by the filing. |
| `stakes[].group_percent` | Combined percentage of the security class reported for a group, when disclosed. |
| `stakes[].group_shares` | What the filing states its reporting persons own together. Null unless it states a number. Never a sum of the persons. |
| `stakes[].holder_cik` | SEC Central Index Key of the beneficial owner, when identified. |
| `stakes[].holder_name` | Person or organization reported as holding the stake. |
| `stakes[].issuer_cik` | SEC Central Index Key of the issuer. |
| `stakes[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `stakes[].member_of_group` | Group membership status as indicated on the filing cover page. |
| `stakes[].percent_of_class` | Disclosed percentage of the security class beneficially owned. |
| `stakes[].person_no` | Number identifying the reporting person within the filing. |
| `stakes[].person_types` | Schedule 13D or 13G cover-page codes for the reporting person’s legal or institutional category. |
| `stakes[].reference` | Public citation link when available. |
| `stakes[].shared_dispositive` | Number of shares whose disposition the holder controls jointly. |
| `stakes[].shared_voting` | Number of shares over which the holder shares voting power. |
| `stakes[].shares` | What this person beneficially owns, as its cover page states it. |
| `stakes[].sole_dispositive` | Number of shares whose disposition the holder alone controls. |
| `stakes[].sole_voting` | Number of shares over which the holder alone has voting power. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

No fixed response vocabularies.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find Tesla holders disclosed in Schedules 13D and 13G

```json
{"scope":"ownership","version":1,"request":{"type":"holders","issuer_ciks":[1318605],"page_size":3}}
```

Illustrative response excerpt.

```json
{
  "stakes": [
    {
      "issuer_cik": 1318605,
      "holder_name": "Example Holder",
      "shares": "168000000",
      "percent_of_class": "5.2500"
    }
  ]
}
```
