# `muni` search scope

> Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Municipal bond disclosures and security terms. For security terms, filter by CUSIP, ISIN, state, or issuer. Municipal prices, price history, and spread changes require administrator access.

Use [bonds](bonds.md) for broader instrument and exchange listing coverage.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `documents` | [v1](#documents-v1) | Find official statements and other public municipal disclosures. |
| `securities` | [v1](#securities-v1) | Read municipal issuer, coupon, tax, and maturity terms. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

For disclosure links, `printed_in_full` means the whole security identifier appeared in the document, `base_plus_ending` means it was reconstructed from a shared prefix and a printed ending, and `base_in_text` means the document identified the shared prefix.

This scope also accepts the alias `muni-bonds`.

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `document_ids` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{1,64}$` | Municipal disclosure document IDs to match. |
| `issuer_nums` | array of integers or null | No | 1–1000 items. Each item: >0 | Issuer numbers returned in municipal disclosure issuer records. |
| `issuer_name` | string or null | No | 2–200 characters | Match part of the bond issuer’s name, ignoring case. |
| `states` | array of strings or null | No | 1–50 items. Each item: `^[A-Z]{2}$` | Two-letter abbreviations for states associated with the municipal issues. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^(?:[A-Z0-9]{6}\|[A-Z0-9]{8}[0-9])$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `include_programs` | boolean | No | Default `false` | Also include programme-level documents associated with the selected securities. |
| `doc_types` | array of strings or null | No | 1–3 items. Each item: `official_statement`, `continuing_disclosure`, `event_notice` | Choose official statements, continuing disclosures, or event notices. |
| `emma_categories` | array of strings or null | No | 1–100 items. Each item: 1–200 characters | Filter by the public disclosure category labels assigned on EMMA. |
| `posted_from` | string or null | No | YYYY-MM-DD | Include disclosures posted on EMMA on or after this day. |
| `posted_to` | string or null | No | YYYY-MM-DD | Include disclosures posted on EMMA on or before this day. |
| `fiscal_year_end_from` | string or null | No | YYYY-MM-DD | Earliest fiscal year-end covered by the disclosure. |
| `fiscal_year_end_to` | string or null | No | YYYY-MM-DD | Latest fiscal year-end covered by the disclosure. |
| `is_preliminary` | boolean or null | No | — | Match documents by whether they are identified as preliminary disclosures. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `documents` | Disclosure documents associated with municipal securities. |
| `documents[].dated_on` | Date printed on the municipal disclosure document. |
| `documents[].doc_type` | Category assigned to the source document. |
| `documents[].emma_category` | Disclosure category on EMMA. |
| `documents[].emma_description` | Disclosure description on EMMA. |
| `documents[].emma_document_id` | Key used by the municipal disclosure system to identify the published file. |
| `documents[].fiscal_year_end` | End date of the fiscal year covered by the record. |
| `documents[].has_text` | Whether the document has text available. |
| `documents[].is_preliminary` | Whether the disclosure is marked preliminary, for example an initial offering statement. |
| `documents[].issuers` | Municipal issuers associated with the disclosure. |
| `documents[].issuers[].emma_issuer_ids` | Issuer codes under which the municipal disclosure system lists the entity. |
| `documents[].issuers[].is_pass_through` | Whether the linked issuer is a pass-through organization. |
| `documents[].issuers[].issuer_num` | Municipal disclosure issuer identifier used to look up related records. |
| `documents[].issuers[].name` | Name supplied for this record. |
| `documents[].issuers[].state` | US state or territory code of the municipal issuer. |
| `documents[].links` | Connections to the specific issuers, series, or securities covered by a disclosure. |
| `documents[].links[].found_by` | Evidence or matching basis used to connect the disclosure to the referenced security. |
| `documents[].links[].level` | Whether the document applies to an individual bond or to a program. |
| `documents[].posted_on` | Date the disclosure became available through the municipal repository. |
| `documents[].reference` | Public citation link when available. |
| `documents[].series` | Debt offerings covered by the municipal disclosure. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `securities` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | Two-letter abbreviations for states associated with the municipal issues. |
| `issuer_name` | string or null | No | 2–200 characters | Match part of the bond issuer’s name, ignoring case. |
| `municipal_taxable_federal` | boolean or null | No | — | Match bonds by whether interest is subject to US federal income tax. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `securities` | Municipal issues with their issuer and principal payment terms. |
| `securities[].coupon` | Stated coupon for the debt security. |
| `securities[].issuer` | Organization obligated to make payments on the debt. |
| `securities[].maturity_date` | Final scheduled date for repayment of principal. |
| `securities[].municipal_state` | State or territory associated with the municipal issue. |
| `securities[].municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `securities[].reference` | Public citation link when available. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `documents` v1 | `documents[].doc_type` | `official_statement`, `continuing_disclosure`, `event_notice` |
| `documents` v1 | `documents[].links[].level` | `bond`, `program` |
| `documents` v1 | `documents[].links[].found_by` | `printed_in_full`, `base_plus_ending`, `base_in_text` |

## Lists that depend on current records

Observe issuers and state abbreviations in `securities`. Use `documents[].emma_description` and `documents[].emma_category` for disclosure descriptions and categories. `documents[].issuers[].name` gives the issuer’s name.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find a municipal security by CUSIP

```json
{"scope":"muni","version":1,"request":{"type":"securities","cusips":["82650PCU7"],"page_size":5}}
```

Illustrative response excerpt.

```json
{
  "securities": [
    {
      "issuer": "Example Municipal Authority",
      "municipal_state": "NY",
      "coupon": "4.25"
    }
  ]
}
```
