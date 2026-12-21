# `clifton_search`

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

## What search returns

Use `clifton_search` for specific financial figures and structured records. It can return company metrics by fiscal period, SEC filing lists, fund holdings, bond terms, economic observations, earnings dates, and identifiers such as CIKs. The `branding` scope returns company logos and brand colors. The `ownership` scope covers Schedule 13D/13G beneficial ownership, and `insiders` covers insider activity from Forms 4 and 144. It also screens US-listed stocks using the latest available close and other available fields. Search covers published fund performance and daily fund values. Its stock data does not include intraday prices or price and return histories. News, earnings call transcripts, analyst ratings and targets, short interest, and account details are outside its coverage.

**If `clifton_search` does not return the data you need and it could appear in SEC filing or other document text, try [`clifton_retrieve`](clifton_retrieve.md) before concluding Clifton lacks it.** Retrieve can find the filing passage that gives a figure context or explains a change.

## How to call it

Pass one argument, `request_json`, containing the serialized JSON body as a string. Preserve the digits of numeric literals when passing the string through your client.

1. Pass `{}` as the string value to list your scopes in `error.scopes`.
2. Pick a scope and pass `{"scope":"<scope>"}`, with the returned name in place of `<scope>`, to get its `error.schemas` entries. A successful probe has `isError: false`, `http_status: 422`, and `discovery: true`. Choose the entry for your operation.
3. Set `request.type` to `entry.type`, the sibling of `entry.request` (not the JSON Schema `type` keyword inside `entry.request`).

Set `scope` and `version` from that entry at the root. Add the fields defined by `entry.request` inside `request`.

Use the exact case of scope names and use the same tool for discovery and data. Send only documented fields for the chosen operation. Data success has a 2xx status and no discovery flag. See [connection and authentication](../API.md#authentication).

## Public scope catalog

Field paths are relative to `request`. `[]` marks fields in array items. A required nested field is required when its containing object is supplied.

For operations that accept `page_size`, the public cap is 100 records per page. A page can contain fewer records. If `pagination.next_cursor` is present and non-null, pass it back as `request.cursor` with the same request settings to continue. Where supported, `max_results` caps the total across pages. History operations can use `start_date`, `end_date`, and `ticks` as shown in the tables. Use live discovery for the exact controls of the operation you choose.

Scope aliases

- `muni-bonds` is an alias for `muni`.
- `treasury-bonds` is an alias for `treasury`.
- `mutual-funds` is an alias for `mutual_funds`.

### `bankruptcy`

US business Chapter 11 and Chapter 7 cases, docket entries, available documents, case events, court filing listings, and links across cases and to SEC filers. For `cases`, give at least one of `docket_ids`, `filed_from`, `name`, or `ciks`.

| Type | Versions |
| --- | --- |
| `case_events` | v1 |
| `case_links` | v1 |
| `cases` | v1 |
| `court_filings` | v1 |
| `docket_entries` | v1 |
| `documents` | v1 |
| `issuer_links` | v1 |

#### `case_events` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `events` | array of strings or null | No | At least 1 item. Each item: `petition_filed`, `dip_motion_filed`, `jointly_administered`, `sale_motion_filed`, `sale_approved`, `plan_filed`, `plan_confirmed`, `converted`, `dismissed` | Events. |

#### `case_links` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |

#### `cases` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `name` | string or null | No | At most 200 characters | Case name or substring. Give at least three characters, excluding spaces and punctuation used to separate words. |
| `ciks` | array of strings or null | No | 1–500 items. Each item: `^[0-9]{10}$` | SEC Central Index Keys (CIKs). |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |
| `court_ids` | array of strings or null | No | 1–100 items. Each item: `^[a-z0-9]{2,20}$` | Court codes to match. |
| `chapters` | array of strings or null | No | At least 1 item. Each item: `7`, `9`, `11`, `12`, `13`, `15` | Bankruptcy chapters to match. |

#### `court_filings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |

#### `docket_entries` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers | Yes | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `doc_types` | array of strings or null | No | At least 1 item. Each item: `petition`, `schedules`, `first_day_motion`, `dip_financing`, `sale_bid_procedures`, `retention`, `plan`, `disclosure_statement`, `objection`, `order`, `notice`, `monthly_operating_report`, `conversion`, `dismissal`, `other` | Doc types. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–50 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `document_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Court document IDs to match. |
| `recap_available` | boolean or null | No | — | Recap available. |

#### `issuer_links` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `docket_ids` | array of integers or null | No | 1–500 items. Each item: 1–9223372036854775807 | Case docket IDs to match. |
| `ciks` | array of strings or null | No | 1–500 items. Each item: `^[0-9]{10}$` | SEC Central Index Keys (CIKs). |

### `bonds`

Bond instruments, reference data, and call schedules. Issuers, securities, parties, documents, announcements, and links also cover notes listed on Euronext Dublin, LuxSE, TISE, and the Cayman Islands Stock Exchange.

| Type | Versions |
| --- | --- |
| `announcements` | v1 |
| `call_schedule` | v1 |
| `documents` | v1 |
| `instruments` | v1 |
| `issuers` | v1 |
| `links` | v1 |
| `parties` | v1 |
| `reference` | v1 |
| `securities` | v1 |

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

#### `call_schedule` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `isins` | array of strings | Yes | 1–100 items | Filter by ISIN identifiers. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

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

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | Yes | `corporate`, `government`, `treasury`, `municipal` | Group of securities to query. |

#### `issuers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string or null | No | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `issuer_ids` | array of strings or null | No | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Issuer ids. |
| `name` | string or null | No | At most 200 characters | Name or part of a name to match. |
| `countries` | array of strings or null | No | 1–100 items. Each item: `^[A-Z]{2}$` | Countries. |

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

#### `parties` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `source` | string | Yes | `euronext_dublin`, `luxse`, `tise`, `csx` | Source. |
| `security_ids` | array of strings | Yes | 1–500 items. Each item: `^[A-Za-z0-9][A-Za-z0-9_.:/+=%-]{0,499}$` | Security ids. |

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

### `branding`

Look up Clifton entity IDs with `entities` and type `lookup`, then pass those IDs to `branding` for company logos and brand colors. Active records in `logos[]` contain `variants[]` with `size` (`low`, `medium`, or `high`), `url`, `width`, and `height`, plus nullable `primary_hex` and `accent_hex` colors and an `observed_at` timestamp.

Signed logo URLs expire at the response's `expires_at` (about a day), so fetch fresh URLs when needed.

| Type | Versions |
| --- | --- |
| `logos` | v1 |

#### `logos` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `entity_ids` | array of strings | Yes | 1–100 items. Each item: UUID | Clifton entity IDs to match. |
| `include_withdrawn` | boolean | No | Default `false` | Withdrawals always return as `{entity_id, suppressed:true}`, regardless of this value. |

### `companies`

Company identities and listings, including tickers by SEC CIK and listed-market reference data.

| Type | Versions |
| --- | --- |
| `companies` | v1 |
| `listings` | v1 |
| `tickers` | v1 |
| `universe` | v1 |

#### `companies` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `normalized_tickers` | array of strings or null | No | 1–100 items | Normalized tickers. |
| `ciks` | array of strings or null | No | 1–100 items | SEC Central Index Keys (CIKs). |

#### `listings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `isins` | array of strings or null | No | 1–500 items. Each item: `^[A-Z]{2}[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |

#### `tickers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ciks` | array of integers or null | No | 1–500 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `source` | string or null | No | `sec_edgar`, `clifton_company_reference` | Only rows from this source. Required when ciks are omitted. |

#### `universe` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `types` | array of strings or null | No | 1–20 items. Each item: 1–16 characters | Types. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

### `company-fundamentals`

Reported company figures and ratios by fiscal period, and corporate events from 8-K filings such as dividends, splits, and debt issuance. Metrics, fields, and periods depend on your account.

Call `catalog` to see the fields and periods your account can use, then call `values` with `data_fields` from that list.

| Type | Versions |
| --- | --- |
| `catalog` | v1 |
| `events` | v1 |
| `values` | v1 |

#### `catalog` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `data_fields` | array of strings or null | No | 1–250 items. Each item: `^[a-z][a-z0-9_]{0,99}$` | Account-available data fields to return or filter by. |
| `kind` | string or null | No | `metric`, `ratio` | Kind. |

#### `events` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ciks` | array of integers or null | No | 1–10 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `tickers` | array of strings or null | No | 1–10 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `kinds` | array of strings or null | No | 1–3 items. Each item: `dividend`, `split`, `debt_issue` | `dividend`, `split`, `debt_issue`. All when left out. |
| `dated_since` | string or null | No | YYYY-MM-DD | Earliest event date included: the declaration, announcement or issue date. 5 years before `as_of` when left out. |
| `dated_until` | string or null | No | YYYY-MM-DD | Latest event date included; `as_of` when left out. |
| `as_of` | string or null | No | YYYY-MM-DD | Include only filings accepted by the end of this date in US Eastern time. Defaults to today. |

#### `values` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–10. Default `10` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `data_fields` | array of strings | Yes | 1–50 items. Each item: `^[a-z][a-z0-9_]{0,99}$` | Account-available data fields to return or filter by. |
| `dimension_keys` | array of strings or null | No | 1–50 items. Each item: At most 2000 characters | Only these dimensions (`""` is the company total). Every dimension when left out. |
| `fiscal_years` | array of integers or null | No | 1–10 items. Each item: 1900–2200 | Issuer fiscal years. Defaults to the last five unless a relative window is requested. |
| `fiscal_periods` | array of strings or null | No | 1–7 items. Each item: `Q1`, `Q2`, `Q3`, `Q4`, `FY`, `TTM`, `transition` | All applicable periods by default unless a relative window is requested. |
| `last_n_quarters` | integer or null | No | 1–40 | Most recent fiscal quarters per company as of the cutoff, including Q4. May accompany last_n_years. Omit fiscal_years and fiscal_periods. |
| `last_n_years` | integer or null | No | 1–10 | Most recent completed fiscal years per company as of the cutoff, as FY records. May accompany last_n_quarters. Omit fiscal_years and fiscal_periods. |
| `as_of` | string or null | No | YYYY-MM-DD | Include only filings accepted by the end of this date in US Eastern time. Defaults to today. |
| `latest_shares` | boolean | No | Default `false` | Return current common and fully diluted shares under their existing keys, without fiscal labels. Other requested fields retain fiscal periods. |
| `ciks` | array of integers or null | No | 1–10 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `tickers` | array of strings or null | No | 1–10 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |

### `corp-bonds`

Corporate bond instruments, reference records, and call schedules.

| Type | Versions |
| --- | --- |
| `call_schedule` | v1 |
| `instruments` | v1 |
| `reference` | v1 |

#### `call_schedule` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `isins` | array of strings | Yes | 1–100 items | Filter by ISIN identifiers. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `corporate`. Default `corporate` | Group of securities to query. |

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

### `earnings_metrics`

Issuer-reported adjusted margins from earnings disclosures.

| Type | Versions |
| --- | --- |
| `adjusted_margins` | v1 |

#### `adjusted_margins` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–100 items. Each item: `^[A-Z0-9][A-Z0-9.\-/]{0,31}$` | Filter by ticker symbols. |
| `metrics` | array of strings | No | 1–2 items. Allowed values: see live discovery for this operation. | Metric keys to return. |
| `period_start` | string or null | No | YYYY-MM-DD | Period start. |
| `period_end` | string or null | No | YYYY-MM-DD | Period end. |

### `economic`

Economic datasets, series, geographies, observations, and revision histories from sources including FRED, BLS, BEA, Census, Treasury, and the World Bank.

| Type | Versions |
| --- | --- |
| `datasets` | v1 |
| `geographies` | v1 |
| `history_observations` | v1 |
| `history_observations_metadata` | v1 |
| `history_revisions` | v1 |
| `history_revisions_metadata` | v1 |
| `observations` | v1 |
| `series` | v1 |

#### `datasets` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

#### `geographies` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `geography_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Geography keys. |

#### `history_observations` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_observations_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |

#### `history_revisions` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `selection[].period_start` | string | Yes | YYYY-MM-DD | Period start. |
| `selection[].period_end` | string | Yes | YYYY-MM-DD | Period end. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_revisions_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `selection[].period_start` | string | Yes | YYYY-MM-DD | Period start. |
| `selection[].period_end` | string | Yes | YYYY-MM-DD | Period end. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |

#### `observations` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `series_keys` | array of strings | Yes | 1–100 items. Each item: 1–512 characters. No NUL characters | Series identifiers to match. |
| `geography_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Geography keys. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `mode` | string | No | `latest`, `history`, `revisions`. Default `history` | Mode. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
| `revision_ids` | array of strings or null | No | 1–100 items. Each item: UUID | Revision ids. |

#### `series` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `series_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Series identifiers to match. |

### `entities`

Public identities and identifier bindings for companies, funds, issuers, economic series, and other entities. Supply a nonempty selector using `query`, `ids`, `identifiers`, or `domains`. A domain-only lookup is supported. Use `domains` and `open_bindings_only` for current data and leave out `as_of` when using either.

| Type | Versions |
| --- | --- |
| `lookup` | v1 |

#### `lookup` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ids` | array of strings or null | No | 1–100 items. Each item: UUID | Clifton entity IDs to match. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |
| `include_withdrawn` | boolean | No | Default `false` | Include withdrawn records. |
| `entity_kinds` | array of strings or null | No | 1–20 items. Each item: `company`, `fund`, `issuer`, `fund_series`, `government`, `agency`, `central_bank`, `municipality`, `index`, `currency`, `commodity`, `economic_series`, `source_issuer`, `security`, `digital_asset` | Entity types to include. |
| `query` | string or null | No | 1–512 characters. No NUL characters | Text to match. |
| `identifiers` | array of objects or null | No | 1–100 items | Qualified identifiers to look up. |
| `identifiers[].kind` | string | Yes | `ticker`, `cik`, `isin`, `cusip`, `series_id`, `class_id`, `registrant_cik`, `lei`, `figi`, `composite_figi`, `share_class_figi`, `sedol`, `economic_series_id`, `currency_code`, `asset_id`, `index_id`, `bond_reference_issuer_key`, `muni_documents_issuer_num`, `fred:series_id`, `FRED:series_id`, `bls:series_id`, `BLS:series_id`, `bea:series_id`, `BEA:series_id`, `census:series_id`, `CENSUS:series_id`, `treasury:series_id`, `TREASURY:series_id`, `worldbank:series_id`, `WORLDBANK:series_id`. 1–512 characters. No NUL characters | Identifier namespace or kind. |
| `identifiers[].value` | string | Yes | 1–512 characters. No NUL characters | Identifier value in the chosen namespace. |
| `identifiers[].exchange` | string or null | No | 1–512 characters. No NUL characters | Exchange to qualify a security identifier. |
| `domains` | array of strings or null | No | 1–100 items. Each item: At most 253 characters | Website hostnames to match to entities. |
| `mode` | string | No | `exact`, `prefix`, `ranked`. Default `prefix` | Name matching strategy. Use exact, prefix, or ranked matching. |
| `open_bindings_only` | boolean | No | Default `false` | Limit results to open identifier bindings. |

### `equities`

Equity instruments and reference data, including listing identifiers.

| Type | Versions |
| --- | --- |
| `instruments` | v1 |
| `reference` | v1 |

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `us_equities`. Default `us_equities` | Group of securities to query. |

#### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Symbols. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

### `etf_funds`

ETF profiles, holdings, metrics, composition, and facts from company filings and market data.

| Type | Versions |
| --- | --- |
| `composition` | v1 |
| `funds` | v1 |
| `holdings` | v1 |
| `latest_metrics` | v1 |
| `market_facts` | v1 |
| `metric_history` | v1 |
| `sec_facts` | v1 |

#### `composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Ticker. |
| `breakdown` | string | No | `sector`, `maturity`, `credit_quality`, `geography`, `asset_class`. Default `sector` | Breakdown. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `funds` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `series_ids` | array of strings or null | No | 1–100 items. Each item: `^S[0-9]{9}$` | Series ids. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |
| `actively_collected` | boolean or null | No | — | Actively collected. |

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Ticker. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `latest_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `market_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–5 items. Allowed values: see live discovery for this operation. | Fields. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `metric_history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

#### `sec_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–30. Default `30` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–3 items. Allowed values: see live discovery for this operation. | Fields. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

### `etfs`

ETF instrument identifiers and reference data.

| Type | Versions |
| --- | --- |
| `instruments` | v1 |
| `reference` | v1 |

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `us_equities`. Default `us_equities` | Group of securities to query. |

#### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Symbols. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

### `events`

Earnings release dates and call times. Version 2 also includes issuer identifiers.

| Type | Versions |
| --- | --- |
| `earnings` | v1, v2 |

#### `earnings` (v1, v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items. Each item: 1–32 characters. `^[^\x00\s]+$` | Filter by ticker symbols. |
| `keys` | array of objects or null | No | 1–500 items | Keys. |
| `keys[].ticker` | string | Yes | 1–32 characters. `^[^\x00\s]+$` | Ticker. |
| `keys[].fiscal_year` | string | Yes | `^\d{4}$` | Fiscal year. |
| `keys[].fiscal_quarter` | string | Yes | `Q1`, `Q2`, `Q3`, `Q4` | Fiscal quarter. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |

### `funds`

SEC fund profiles, screening, reports, metrics, holdings, holders, service providers, portfolio exposure, and prospectuses.

| Type | Versions |
| --- | --- |
| `exposure` | v1 |
| `holders` | v1 |
| `holdings` | v1 |
| `metrics` | v1 |
| `profile` | v1 |
| `prospectus` | v1 |
| `providers` | v1 |
| `reports` | v1 |
| `screen` | v1 |

#### `exposure` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `leis` | array of strings | Yes | 1–50 items. Each item: `^[0-9A-Z]{18}[0-9]{2}$` | Leis. |
| `period_from` | string | Yes | YYYY-MM-DD | Lower bound for period. |
| `period_to` | string | Yes | YYYY-MM-DD | Upper bound for period. |
| `group_by` | string | No | `fund`, `issuer`. Default `fund` | Group by. |
| `money_funds_only` | boolean | No | Default `false` | Only N-MFP3 reports. |

#### `holders` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–20 items. Each item: `^[0-9A-Z*@#]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–20 items. Each item: `^[A-Z]{2}[0-9A-Z]{9}[0-9]$` | Filter by ISIN identifiers. |
| `tickers` | array of strings or null | No | 1–20 items. Each item: `^[A-Z0-9.\-]{1,16}$` | Filter by ticker symbols. |
| `period_from` | string | Yes | YYYY-MM-DD | Lower bound for period. |
| `period_to` | string | Yes | YYYY-MM-DD | Upper bound for period. |

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_key` | string | Yes | `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund key. |
| `period_end` | string or null | No | YYYY-MM-DD | Period end. |
| `asset_categories` | array of strings or null | No | 1–50 items. Each item: 1–64 characters | Asset categories. |

#### `metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `metrics` | array of strings | Yes | 1–25 items. Each item: `total_return_pct`, `sales_usd`, `reinvestments_usd`, `redemptions_usd`, `realized_gain_usd`, `unrealized_appreciation_usd`, `net_assets_usd`, `shares_outstanding`, `nav_per_share`, `market_price_per_share`, `seven_day_gross_yield_pct`, `seven_day_net_yield_pct`, `daily_liquid_assets_pct`, `weekly_liquid_assets_pct`, `daily_liquid_assets_usd`, `weekly_liquid_assets_usd`, `gross_subscriptions_usd`, `gross_redemptions_usd`, `monthly_avg_net_assets_usd`, `daily_avg_net_assets_usd`, `securities_lending_income_usd`, `brokerage_commissions_usd`, `principal_transactions_usd`, `management_fee_pct`, `net_operating_expenses_pct` | Metric keys to return. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `class_ids` | array of strings or null | No | 1–100 items. Each item: `^C[0-9]{9}$` | Class ids. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `value_min` | number or string or null | No | — | Minimum value. |
| `value_max` | number or string or null | No | — | Maximum value. |

#### `profile` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `registrant_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Registrant ciks. |
| `tickers` | array of strings or null | No | 1–100 items. Each item: `^[A-Z0-9.\-]{1,16}$` | Filter by ticker symbols. |

#### `prospectus` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `20` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `tickers` | array of strings or null | No | 1–100 items. Each item: `^[A-Z0-9.\-]{1,16}$` | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `providers` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `registrant_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Registrant ciks. |
| `leis` | array of strings or null | No | 1–100 items. Each item: `^[0-9A-Z]{18}[0-9]{2}$` | Leis. |
| `names` | array of strings or null | No | 1–100 items. Each item: 1–500 characters | Exact provider names, case ignored. |
| `roles` | array of strings or null | No | At least 1 item. Each item: `adviser`, `sub_adviser`, `administrator`, `custodian`, `sub_custodian`, `transfer_agent`, `shareholder_servicing_agent`, `pricing_service`, `securities_lending_agent`, `liquidity_provider`, `principal_underwriter`, `auditor`, `broker`, `principal_broker`, `authorized_participant`, `collateral_manager`, `other` | Roles. |
| `latest_only` | boolean | No | Default `true` | Only each fund's latest current filing of the form that covers it, by period (registrant-level providers: the registrant's), as `profile` picks a fund's N-CEN. |

#### `reports` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `registrant_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Registrant ciks. |
| `period_from` | string or null | No | YYYY-MM-DD | Lower bound for period. |
| `period_to` | string or null | No | YYYY-MM-DD | Upper bound for period. |
| `form` | string or null | No | `NPORT-P`, `N-MFP3` | Amendments included. |
| `mmf_categories` | array of strings or null | No | At least 1 item. Each item: `government`, `prime`, `single_state`, `other_tax_exempt` | Mmf categories. |
| `min_net_assets` | number or string or null | No | — | Min net assets. |
| `include_superseded` | boolean | No | Default `false` | Include superseded. |

#### `screen` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `is_etf` | boolean or null | No | — | Is etf. |
| `is_index` | boolean or null | No | — | Is index. |
| `is_closed_end` | boolean or null | No | — | Is closed end. |
| `is_non_diversified` | boolean or null | No | — | Is non diversified. |
| `lends_securities` | boolean or null | No | — | Lends securities. |
| `has_credit_line` | boolean or null | No | — | Has credit line. |
| `had_nav_error` | boolean or null | No | — | Had nav error. |
| `fund_types` | array of strings or null | No | 1–30 items. Each item: 1–64 characters | Any of these N-CEN fund types. |
| `min_avg_net_assets` | number or string or null | No | At least 0.0 | Min avg net assets. |

### `insiders`

Disclosed insider trades, activity, positions, and planned sales from Forms 4 and 144.

| Type | Versions |
| --- | --- |
| `activity` | v1 |
| `planned_sales` | v1 |
| `positions` | v1 |
| `trades` | v1 |

#### `activity` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |
| `min_buyers` | integer or null | No | 1–1000 | Only companies where at least this many insiders bought. |
| `min_sellers` | integer or null | No | 1–1000 | Min sellers. |
| `order` | string | No | `net_buying`, `net_selling`. Default `net_buying` | Largest net buying first, or largest net selling first. |

#### `planned_sales` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `seller_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Seller ciks. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |
| `min_value_usd` | number or string or null | No | At least 0.0 | Min value usd. |
| `include_superseded` | boolean | No | Default `false` | Include superseded. |

#### `positions` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `owner_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Owner ciks. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `include_closed` | boolean | No | Default `false` | Also return positions whose last line left 0 shares. |

#### `trades` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `owner_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Owner ciks. |
| `accession_numbers` | array of strings or null | No | 1–100 items. Each item: `^[0-9]{10}-[0-9]{2}-[0-9]{6}$` | SEC filing accession numbers to match. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `transaction_codes` | array of strings or null | No | 1–26 items. Each item: `^[A-Z]$` | P is an open-market buy, S an open-market sale. |
| `roles` | array of strings or null | No | At least 1 item. Each item: `ceo`, `cfo`, `coo`, `president`, `chair`, `general_counsel`, `other_officer`, `director`, `ten_percent_owner`, `other` | Only filings with a reporting owner in one of these roles. |
| `open_market_only` | boolean | No | Default `false` | Open market only. |
| `min_value_usd` | number or string or null | No | At least 0.0 | Min value usd. |
| `include_superseded` | boolean | No | Default `false` | Also return trades from replaced versions. |

### `muni`

Municipal bond documents, securities, prices, and spreads. Market requests need bounded selection using CUSIPs, ISINs, states, or issuers as supported by the operation.

| Type | Versions |
| --- | --- |
| `documents` | v1 |
| `history_prices` | v1 |
| `history_prices_metadata` | v1 |
| `prices` | v1 |
| `securities` | v1 |
| `spread_changes` | v1 |

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `document_ids` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{1,64}$` | Municipal disclosure document IDs to match. |
| `issuer_nums` | array of integers or null | No | 1–1000 items. Each item: >0 | Issuer nums. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `states` | array of strings or null | No | 1–50 items. Each item: `^[A-Z]{2}$` | States. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^(?:[A-Z0-9]{6}\|[A-Z0-9]{8}[0-9])$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `include_programs` | boolean | No | Default `false` | Include programs. |
| `doc_types` | array of strings or null | No | 1–3 items. Each item: `official_statement`, `continuing_disclosure`, `event_notice` | Doc types. |
| `emma_categories` | array of strings or null | No | 1–100 items. Each item: 1–200 characters | Emma categories. |
| `posted_from` | string or null | No | YYYY-MM-DD | Lower bound for posted. |
| `posted_to` | string or null | No | YYYY-MM-DD | Upper bound for posted. |
| `fiscal_year_end_from` | string or null | No | YYYY-MM-DD | Lower bound for fiscal year end. |
| `fiscal_year_end_to` | string or null | No | YYYY-MM-DD | Upper bound for fiscal year end. |
| `is_preliminary` | boolean or null | No | — | Is preliminary. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

#### `history_prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_prices_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |

#### `prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Mode. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `lookback_days` | integer | No | 1–366. Default `31` | Lookback days. |
| `metric` | string | No | `price`, `yield_to_maturity`, `yield_to_worst`, `g_spread`, `i_spread`, `z_spread`, `oas`. Default `price` | Metric. |
| `metric_min` | number or string or null | No | — | Minimum metric. |
| `metric_max` | number or string or null | No | — | Maximum metric. |
| `sort_by` | string | No | `price`, `yield_to_maturity`, `yield_to_worst`, `g_spread`, `i_spread`, `z_spread`, `oas`, `isin`, `price_timestamp`. Default `isin` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |

#### `securities` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

#### `spread_changes` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `metric` | string | Yes | `g_spread`, `i_spread`, `z_spread`, `oas` | Metric. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `comparison` | string | No | `previous_calendar_day`, `previous_available_day`. Default `previous_calendar_day` | Comparison. |
| `lookback_days` | integer | No | 1–31. Default `7` | Lookback days. |
| `minimum_absolute_change_bp` | number or string | No | At least 0.0. Default `1` | Minimum absolute change bp. |
| `direction` | string | No | `either`, `widening`, `tightening`. Default `either` | Direction. |

### `mutual_funds`

Mutual fund share classes, ratings, composition, and metrics such as NAV, yield, and expenses. Includes money market funds.

| Type | Versions |
| --- | --- |
| `composition` | v1, v2 |
| `history_composition` | v1, v2 |
| `history_composition_metadata` | v1, v2 |
| `history_metrics` | v1, v2 |
| `history_metrics_metadata` | v1, v2 |
| `history_ratings` | v1 |
| `history_ratings_metadata` | v1 |
| `latest_metrics` | v1, v2 |
| `metric_history` | v1, v2 |
| `ratings` | v1 |
| `share_classes` | v1, v2 |

#### `composition` (v1, v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `history_composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Date bases. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum history observations returned for the requested interval. |

#### `history_composition` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Date bases. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum history observations returned for the requested interval. |

#### `history_composition_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Date bases. |

#### `history_composition_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Date bases. |

#### `history_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_metrics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_metrics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |

#### `history_metrics_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |

#### `history_ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Agencies. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating types. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_ratings_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Agencies. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating types. |

#### `latest_metrics` (v1, v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `metric_history` (v1, v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

#### `ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

#### `share_classes` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |

#### `share_classes` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |
| `actively_collected` | boolean or null | No | — | Actively collected. |

### `ownership`

Beneficial ownership holders, holdings, and history disclosed in Schedules 13D and 13G.

| Type | Versions |
| --- | --- |
| `history` | v1 |
| `holders` | v1 |
| `holdings` | v1 |

#### `history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers | Yes | 1–20 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `filer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Filer ciks. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |

#### `holders` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `cusips` | array of strings or null | No | 1–100 items. Each item: `^[0-9A-Z*@#]{9}$` | Filter by CUSIP identifiers. |
| `include_exited` | boolean | No | Default `false` | Also return persons whose latest filing reports an exit. |

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `filer_ciks` | array of integers | Yes | 1–100 items. Each item: At most 9999999999. >0 | Filer ciks. |
| `include_exited` | boolean | No | Default `false` | Include exited. |

### `sec`

SEC filing metadata such as accession numbers, filing dates, and primary documents.

| Type | Versions |
| --- | --- |
| `filings` | v1 |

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

### `stocks`

US-listed stock instruments and reference data, plus screening by the latest close and other available fields. Metrics, fields, and periods depend on your account.

Call `scan_fields` (and `scan_field_values` for classification values), then call `scan`. Read the `filter_by` grammar from the `scan` entry in live discovery.

| Type | Versions |
| --- | --- |
| `instruments` | v1 |
| `reference` | v1 |
| `scan` | v1 |
| `scan_field_values` | v1 |
| `scan_fields` | v1 |

#### `instruments` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–100000. Default `10000` | Total result limit across pages. |
| `cohort` | string | No | `us_equities`. Default `us_equities` | Group of securities to query. |

#### `reference` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `symbols` | array of strings or null | No | 1–100 items | Symbols. |
| `instrument_ids` | array of strings or null | No | 1–100 items | Instrument identifiers to match. |
| `name` | string or null | No | 2–200 characters | Name or part of a name to match. |
| `active` | boolean or null | No | — | Filter by whether the instrument is active. |

#### `scan` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `universe` | object | No | — | Group of stocks to scan. |
| `universe.kind` | string | No | `us_listed_companies`. Default `us_listed_companies` | Stock universe to screen. |
| `tickers` | array of strings or null | No | 1–100 items | Filter by ticker symbols. |
| `filter_by` | object or null | No | — | Filter expression on fields available to your account. |
| `sort_by` | string | No | Use a sortable field from `scan_fields`. Default `entity_id` | Field used to order results. |
| `descending` | boolean | No | Default `false` | Sort from highest to lowest when true. |
| `data_fields` | array of strings | No | 1–20 items | Account-available data fields to return or filter by. |
| `session_date` | string or null | No | YYYY-MM-DD | Trading session to screen. Defaults to the last completed NYSE session. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |

#### `scan_field_values` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `field` | string | Yes | Use a classification field from `scan_fields` | Classification field from `scan_fields` whose values you want to list. |

#### `scan_fields` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |

### `treasury`

US Treasury prices, pricing dates, analytics, and the inputs used to calculate them.

| Type | Versions |
| --- | --- |
| `analytics` | v1 |
| `analytics_dates` | v1 |
| `analytics_inputs` | v1 |
| `history_analytics` | v1 |
| `history_analytics_metadata` | v1 |
| `history_prices` | v1, v2 |
| `history_prices_metadata` | v1, v2 |
| `prices` | v1, v2 |

#### `analytics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Mode. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Security types. |
| `coupon_min` | number or string or null | No | At least 0.0 | Minimum coupon. |
| `coupon_max` | number or string or null | No | At least 0.0 | Maximum coupon. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Minimum price. |
| `price_max` | number or string or null | No | At least 0.0 | Maximum price. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Lower bound for maturity. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Upper bound for maturity. |
| `call_from` | string or null | No | YYYY-MM-DD | Lower bound for call. |
| `call_to` | string or null | No | YYYY-MM-DD | Upper bound for call. |
| `has_call_date` | boolean or null | No | — | Has call date. |
| `has_close` | boolean or null | No | — | Has close. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | Selection. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |
| `yield_min` | number or string or null | No | — | Minimum yield. |
| `yield_max` | number or string or null | No | — | Maximum yield. |
| `duration_min` | number or string or null | No | — | Minimum duration. |
| `duration_max` | number or string or null | No | — | Maximum duration. |

#### `analytics_dates` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |
| `after` | string or null | No | YYYY-MM-DD | After. |

#### `analytics_inputs` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings | Yes | 1–50 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

#### `history_analytics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_analytics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |

#### `history_prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_prices` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum history observations returned for the requested interval. |

#### `history_prices_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |

#### `history_prices_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |

#### `prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Mode. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Security types. |
| `coupon_min` | number or string or null | No | At least 0.0 | Minimum coupon. |
| `coupon_max` | number or string or null | No | At least 0.0 | Maximum coupon. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Minimum price. |
| `price_max` | number or string or null | No | At least 0.0 | Maximum price. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Lower bound for maturity. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Upper bound for maturity. |
| `call_from` | string or null | No | YYYY-MM-DD | Lower bound for call. |
| `call_to` | string or null | No | YYYY-MM-DD | Upper bound for call. |
| `has_call_date` | boolean or null | No | — | Has call date. |
| `has_close` | boolean or null | No | — | Has close. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | Selection. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |

#### `prices` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Mode. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Security types. |
| `coupon_min` | number or string or null | No | At least 0.0 | Minimum coupon. |
| `coupon_max` | number or string or null | No | At least 0.0 | Maximum coupon. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Minimum price. |
| `price_max` | number or string or null | No | At least 0.0 | Maximum price. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Lower bound for maturity. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Upper bound for maturity. |
| `call_from` | string or null | No | YYYY-MM-DD | Lower bound for call. |
| `call_to` | string or null | No | YYYY-MM-DD | Upper bound for call. |
| `has_call_date` | boolean or null | No | — | Has call date. |
| `has_close` | boolean or null | No | — | Has close. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | Selection. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |
| `yield_min` | number or string or null | No | — | Minimum yield. |
| `yield_max` | number or string or null | No | — | Maximum yield. |
| `duration_min` | number or string or null | No | — | Minimum duration. |
| `duration_max` | number or string or null | No | — | Maximum duration. |

## Worked examples

For discovery, the following are complete tool arguments. Both are expected to return 422 with `discovery: true` and `isError: false`.

```json
{"request_json": "{}"}
```

```json
{"request_json": "{\"scope\":\"sec\"}"}
```

For the data examples below, serialize each body and pass the resulting string as `request_json`.

### Find recent business Chapter 11 cases

```json
{"scope":"bankruptcy","version":1,"request":{"type":"cases","chapters":["11"],"filed_from":"2026-11-01","page_size":3}}
```

### Find reference data for Microsoft corporate bonds

```json
{"scope":"bonds","version":1,"request":{"type":"reference","tickers":["MSFT"],"bond_types":["corporate"],"page_size":2}}
```

### Find Apple's Clifton entity ID by ticker

```json
{"scope":"entities","version":1,"request":{"type":"lookup","identifiers":[{"kind":"ticker","value":"AAPL"}],"open_bindings_only":true,"page_size":1}}
```

The lookup returns `entity_id` `3d7817a3-cbe2-5809-ab0d-17bfe440d374` in `records`. Use it in the next request.

### Fetch Apple's logo and brand colors

```json
{"scope":"branding","version":1,"request":{"type":"logos","entity_ids":["3d7817a3-cbe2-5809-ab0d-17bfe440d374"]}}
```

Both requests were verified live on 2026-12-21.

### Find tickers by CIK

```json
{"scope":"companies","version":1,"request":{"type":"tickers","ciks":[320193]}}
```

### Find reported Apple dividend events

```json
{"scope":"company-fundamentals","version":1,"request":{"type":"events","tickers":["AAPL"],"kinds":["dividend"]}}
```

### List ratio definitions available to your account

```json
{"scope":"company-fundamentals","version":1,"request":{"type":"catalog","kind":"ratio"}}
```

### Find reference data for Apple corporate bonds

```json
{"scope":"corp-bonds","version":1,"request":{"type":"reference","tickers":["AAPL"],"page_size":2}}
```

### Find adjusted margins from Nvidia earnings

```json
{"scope":"earnings_metrics","version":1,"request":{"type":"adjusted_margins","tickers":["NVDA"],"period_start":"2026-09-01","period_end":"2026-12-01","page_size":5}}
```

### Discover BLS economic datasets

```json
{"scope":"economic","version":1,"request":{"type":"datasets","provider":"bls","page_size":5}}
```

### Find companies and issuers whose names start with Apple

```json
{"scope":"entities","version":1,"request":{"type":"lookup","query":"Apple","mode":"prefix","page_size":3}}
```

### Look up an entity by CIK

```json
{"scope":"entities","version":1,"request":{"type":"lookup","identifiers":[{"kind":"cik","value":"320193"}]}}
```

### List US equity instruments

```json
{"scope":"equities","version":1,"request":{"type":"instruments","cohort":"us_equities","page_size":3}}
```

### Find the SGOV fund

```json
{"scope":"etf_funds","version":1,"request":{"type":"funds","tickers":["SGOV"],"page_size":5}}
```

### List ETF instruments

```json
{"scope":"etfs","version":1,"request":{"type":"instruments","cohort":"us_equities","page_size":3}}
```

### Find upcoming and reported Apple earnings dates

```json
{"scope":"events","version":1,"request":{"type":"earnings","tickers":["AAPL"],"page_size":10}}
```

### Screen for ETFs

```json
{"scope":"funds","version":1,"request":{"type":"screen","is_etf":true,"page_size":2}}
```

### Find reported Nvidia insider trades

```json
{"scope":"insiders","version":1,"request":{"type":"trades","issuer_ciks":[1045810],"date_from":"2026-01-01","date_to":"2026-12-31"}}
```

### Find a municipal security by CUSIP

```json
{"scope":"muni","version":1,"request":{"type":"securities","cusips":["82650PCU7"],"page_size":5}}
```

### Find recent VUSXX metrics

```json
{"scope":"mutual_funds","version":1,"request":{"type":"latest_metrics","tickers":["VUSXX"],"metrics":["nav","sec_yield_7d"]}}
```

### Find Tesla holders disclosed in Schedules 13D and 13G

```json
{"scope":"ownership","version":1,"request":{"type":"holders","issuer_ciks":[1318605],"page_size":3}}
```

### Find Apple 10-K filings

```json
{"scope":"sec","version":1,"request":{"type":"filings","ciks":[320193],"form_types":["10-K"],"filed_since":"2024-01-01","page_size":50}}
```

### Discover stock scan fields available to your account

```json
{"scope":"stocks","version":1,"request":{"type":"scan_fields","page_size":10}}
```

### Find the latest Treasury closing price

```json
{"scope":"treasury","version":2,"request":{"type":"prices","mode":"latest","cusips":["91282CJC6"],"price_basis":"close","max_results":10}}
```

This illustrative SEC filing response shows the MCP source link fields.

```json
{
  "filings": [
    {
      "cik": 320193,
      "accession_number": "0000320193-26-000101",
      "form_type": "10-k",
      "reference": "https://www.sec.gov/Archives/edgar/data/320193/000032019326000101/aapl-20260926.htm"
    }
  ],
  "reference": [
    "https://www.sec.gov/Archives/edgar/data/320193/000032019326000101/aapl-20260926.htm"
  ]
}
```

## Reading results and errors

MCP adds a `reference` link to a record with a source, or null if the link cannot be published. The root `reference` array lists unique public URLs for the page and is empty when there are none. Use those links to cite the records. CUSIP and ISIN values are stripped from the response. You can still filter by them where the request schema supports it. Search is not billed and is subject to rate limits.

Use `structuredContent.http_status` and parse `structuredContent.response_json`. If your host only shows content blocks, the first contains the body and the second gives status metadata.

- **Discovery.** A successful probe has `isError: false` and reports `http_status: 422` and `discovery: true` in the tool result's `structuredContent`. In the parsed `response_json`, read `error.scopes` for scopes or choose an operation from `error.schemas` entries. Rely on those entries even when `error.operations` is absent.
- **Data.** A successful data call has a 2xx status, a complete response body, and no discovery flag. An actual validation error is still an error when it includes discovery help.

Public errors have an `error` object with `kind` and `message`, and usually a `request_id` at the root. Errors may include `error.field` or up to 50 entries in `error.errors`. If there are more, `error.errors_truncated` is true. MCP delivery errors use `error.code` and `error.message` in a content block.

| Status | Kind | What to do |
| --- | --- | --- |
| 401 | `unauthorized` | Check the credentials used to connect. |
| 403 | `not_allowed` | Check organization eligibility and operation access. |
| 413 | `invalid_input` | Reduce the request size or narrow the query to fit the service limits. |
| 415 | `invalid_input` | When calling the underlying HTTP API, use `Content-Type: application/json`. |
| 422 | `invalid_input` | For a data call, check the indicated fields and the live schema. Account-specific selectors can also cause this error. |
| 429 | `rate_limited` | Wait for `Retry-After`. MCP exposes the delay in seconds as `retry_after` when supplied. |
| 502, 503, 504 | `unavailable` | Back off before retrying a confirmed service-unavailable error. Apply the unknown-outcome rule below. |
| Other 5xx | `internal` | Keep the request ID for support. |

The limit for `request_json` is 256 KiB in UTF-8. The complete encoded MCP response, including framing and both body copies, must fit in 1 MiB. If it would exceed that limit, narrow the query or request a smaller page where supported. Delivery ends within 45 seconds. **Never automatically retry `data_read_outcome_unknown`**, even if it carries status 504. Dispatched work may still finish. Keep the request ID for support.
