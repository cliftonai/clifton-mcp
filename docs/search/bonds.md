# `bonds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Bond instruments, reference data, and call schedules. Issuers, securities, parties, documents, announcements, and links also cover notes listed on Euronext Dublin, LuxSE, TISE, and the Cayman Islands Stock Exchange.

Use [corporate bonds](corp-bonds.md) for the corporate-only cohort, [municipal bonds](muni.md) for municipal disclosures and spreads, and [Treasury](treasury.md) for Treasury prices and analytics.

## Operations

| Type | Versions |
| --- | --- |
| `announcements` | [v1](#announcements-v1) |
| `call_schedule` | [v1](#call_schedule-v1) |
| `documents` | [v1](#documents-v1) |
| `instruments` | [v1](#instruments-v1) |
| `issuers` | [v1](#issuers-v1) |
| `links` | [v1](#links-v1) |
| `parties` | [v1](#parties-v1) |
| `reference` | [v1](#reference-v1) |
| `securities` | [v1](#securities-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The exchange-listing policy applies to announcements, documents, issuers, links, parties, and securities. On those operations `source` identifies the exchange.

#### `announcements` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string | Yes | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `announcement_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Announcement ids. |
| `linked_kind` | string or null | No | `issuer`, `security` | Linked kind. |
| `linked_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Linked ids. |
| `categories` | array of strings or null | No | At least 1 item. Each item: `admission`, `delisting`, `redemption`, `amendment`, `payment`, `financial_report`, `notice`, `other` | Categories. |
| `announced_from` | string or null | No | YYYY-MM-DD | Lower bound for announced. |
| `announced_to` | string or null | No | YYYY-MM-DD | Upper bound for announced. |

**Returns**

| Field | Meaning |
| --- | --- |
| `announcements` | Exchange-published issuer notices. |
| `announcements[].announced_on` | Date the venue made the notice public. |
| `announcements[].announcement_id` | Listing venue’s key for the notice. |
| `announcements[].category` | Normalized topic assigned to the exchange notice. |
| `announcements[].source` | Exchange that published the listing record. |
| `announcements[].source_category` | Category text as supplied by the venue before classification. |
| `announcements[].title` | Headline under which the exchange published the material. |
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

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string | Yes | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `document_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Exchange document IDs to match. |
| `linked_kind` | string or null | No | `issuer`, `programme`, `security`, `announcement` | Linked kind. |
| `linked_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Linked ids. |
| `doc_types` | array of strings or null | No | At least 1 item. Each item: `offering_document`, `base_prospectus`, `final_terms`, `supplement`, `periodic_report`, `financial_statements`, `notice`, `indenture`, `other` | Doc types. |
| `published_from` | string or null | No | YYYY-MM-DD | Lower bound for published. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `documents` | Listing documents supplied by the selected exchange or issuer. |
| `documents[].bytes` | Size of the document file in bytes. |
| `documents[].doc_type` | Category assigned to the source document. |
| `documents[].document_date` | Date carried by the exchange document record. |
| `documents[].document_id` | Venue key for the listing document. |
| `documents[].has_text_layer` | Whether the document has a machine-readable text layer. |
| `documents[].language` | Language code reported for the published document. |
| `documents[].media_type` | MIME type that identifies the document file format. |
| `documents[].page_count` | Number of pages in the source document, when known. |
| `documents[].sha256` | SHA-256 content digest used to identify the exact file. |
| `documents[].source` | Exchange that published the listing record. |
| `documents[].source_doc_type` | Document classification supplied by the exchange. |
| `documents[].title` | Headline under which the exchange published the material. |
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
| `cohort` | string | Yes | `corporate`, `government`, `treasury`, `municipal` | Group of securities to query. |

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

#### `issuers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string or null | No | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `issuer_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Issuer ids. |
| `name` | string or null | No | At most 200 characters | Name or part of a name to match. |
| `countries` | array of strings or null | No | 1–100 items. Each item: `^[A-Z]{2}$` | Countries. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `issuers` | Organizations that issued or listed the selected securities. |
| `issuers[].address` | Postal location reported for the issuer. |
| `issuers[].country` | Jurisdiction recorded for the issuer. |
| `issuers[].issuer_id` | Identifier used by the listing venue for the issuing organization. |
| `issuers[].lei` | Legal Entity Identifier. |
| `issuers[].listing_agent` | Party acting as the listing agent for the security. |
| `issuers[].name` | Name supplied for this record. |
| `issuers[].sector` | Broad industry classification of the issuer. |
| `issuers[].source` | Exchange that published the listing record. |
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

#### `links` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string | Yes | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `subject_kind` | string or null | No | `document`, `announcement` | Subject kind. |
| `subject_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Subject ids. |
| `target_kind` | string or null | No | `issuer`, `programme`, `security`, `announcement` | Target kind. |
| `target_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Target ids. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `links` | Relationships between exchange listings, issuers, and related documents. |
| `links[].source` | Exchange that published the listing record. |
| `links[].subject_id` | Exchange record identifier of the document or announcement making up the subject of the link. |
| `links[].subject_kind` | Type of exchange record represented by that endpoint. |
| `links[].target_id` | Exchange record identifier of the record to which the subject is linked. |
| `links[].target_kind` | Type of exchange record represented by that endpoint. |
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

#### `parties` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string | Yes | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `security_ids` | array of strings | Yes | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Security ids. |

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
| `parties` | Named organizations and their roles in the debt listing. |
| `parties[].name` | Name supplied for this record. |
| `parties[].role` | Function performed by the named party in the debt offering. |
| `parties[].security_id` | Listing venue identifier for the debt security. |
| `parties[].source` | Exchange that published the listing record. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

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
| `bond_types` | array of strings | No | Each item: `corporate`, `government`, `treasury`, `municipal`, `agency`, `cd`. Default `["corporate"]` | Bond types. |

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
| `securities` | Debt securities and available exchange listing or reference attributes. |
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

#### `securities` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string or null | No | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `security_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Security ids. |
| `issuer_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Issuer ids. |
| `programme_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Programme ids. |
| `name` | string or null | No | At most 200 characters | Name or part of a name to match. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Lower bound for maturity. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Upper bound for maturity. |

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
| `securities` | Debt securities and available exchange listing or reference attributes. |
| `securities[].amount` | Principal or aggregate amount supplied in the exchange listing. |
| `securities[].bond_type` | Category of debt instrument. |
| `securities[].coupon_rate` | Stated interest rate used to compute scheduled coupon payments. |
| `securities[].coupon_text` | Coupon terms as written in the listing, which can include a reset formula. |
| `securities[].coupon_type` | Interest-payment structure, such as fixed, floating, or zero coupon. |
| `securities[].currency` | Denomination used for bond principal and stated payment amounts. |
| `securities[].day_count` | Convention for counting days and determining the year fraction used to accrue coupon interest. |
| `securities[].exchange_yield` | Yield published by the listing venue, where a quote is available. |
| `securities[].first_interest_date` | First scheduled coupon payment date after issuance. |
| `securities[].instrument_group` | Grouping that identifies related versions of the security in listing records. |
| `securities[].instrument_group_version` | Version observed for the listing’s instrument group. |
| `securities[].issue_date` | Date on which the debt was issued. |
| `securities[].issuer_id` | Identifier used by the listing venue for the issuing organization. |
| `securities[].labels` | Additional instrument attributes associated with the exchange listing. |
| `securities[].last_price` | Most recent quote reported by the exchange. |
| `securities[].listing_date` | Date trading admission was recorded by the exchange. |
| `securities[].listing_type` | Classification assigned to the instrument’s admission or listing. |
| `securities[].margin` | Contractual spread added to the benchmark when a floating coupon resets. |
| `securities[].market` | Exchange market segment where the security is listed. |
| `securities[].maturity_date` | Final scheduled date for repayment of principal. |
| `securities[].min_denomination` | Minimum tradable denomination of the bond. |
| `securities[].name` | Name supplied for this record. |
| `securities[].payment_frequency` | Interval or number of payments used to schedule coupon cash flows. |
| `securities[].price_date` | Trading or valuation day of the underlying quote. |
| `securities[].programme_id` | Venue identifier of the issuance programme under which the note was listed. |
| `securities[].redemption_price` | Amount payable upon principal redemption under the terms. |
| `securities[].reference_rate` | Benchmark used to reset the coupon on floating-rate debt. |
| `securities[].security_id` | Listing venue identifier for the debt security. |
| `securities[].source` | Exchange that published the listing record. |
| `securities[].status` | Lifecycle or reporting status of the record. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `instruments` v1 | `instruments[].currency` | `USD` |
| `reference` v1 | `securities[].rating_scope` | `issuer` |

## Lists that depend on current records

Issuer IDs, issuer names, and countries are observed in `issuers`. Use `securities` for listed security records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find reference data for Microsoft corporate bonds

```json
{"scope":"bonds","version":1,"request":{"type":"reference","tickers":["MSFT"],"bond_types":["corporate"],"page_size":2}}
```

Illustrative response excerpt.

```json
{
  "securities": [
    {
      "ticker": "MSFT",
      "bond_type": "corporate",
      "currency": "USD"
    }
  ]
}
```

### Find Cayman Islands Stock Exchange announcements

```json
{"scope":"bonds","version":1,"request":{"type":"announcements","source":"csx","announced_from":"2026-11-01","page_size":2}}
```

Illustrative response excerpt.

```json
{
  "announcements": [
    {
      "source": "csx",
      "announcement_id": "example",
      "title": "Example redemption notice",
      "category": "redemption",
      "source_category": "Redemption",
      "announced_on": "2026-12-14"
    }
  ]
}
```
