# `company-fundamentals` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Released fiscal balance-sheet figures and date-limited price snapshots for market capitalization and price-to-book. A separate `events` operation returns 8-K disclosures about dividends, splits, and debt issuance.

Call `catalog` to see the fields and periods your account can use, then call `values` with those fields.

Use [earnings metrics](earnings_metrics.md) for reported adjusted margins, [events](events.md) for earnings schedules, and [retrieve](../clifton_retrieve.md#edgar) for the filing passage.

As of 2026-12-21, every organization gets these 10 released fields. The window for fiscal period ends and snapshot price dates is **2025-12-15 through 2026-12-14, inclusive**.

- Fiscal figures in `company-fundamentals/values`: `total_assets`, `total_current_assets`, `total_current_liabilities`, `cash_and_cash_equivalents`, `stockholders_equity`.
- Price-dated snapshots in `company-fundamentals/values`: `market_cap`, `pb_ratio`.
- Current names in stock scans: `industry_group_name`, `industry_name`, `sector_name`. Under this release, both fundamentals `catalog` and `values` return 422 when asked for these names.

Only accounts with full fundamentals access can use the broader catalog of 335 reported measures, plus calculated ratios. The reported measures cover balance sheet (64), banks (9), cash flow (69), cover page and identity (19), debt detail (28), equity changes and comprehensive income (22), income statement (88), insurers (6), REITs (5), segments (5), shares, dividends and leases (20). The release can change. Call [`catalog`](#catalog-v1) to see the financial fields and fiscal periods for your account.

A period listed by `catalog` is available to request for that field. Filing availability varies by company and cutoff. Call `values` for the company and period and check `null_reason` on any null result. For example, `not_reported` means the figure could not be found in the filings through the cutoff. For filing dates, use SEC filing search.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `catalog` | [v1](#catalog-v1) | List financial fields, units, and fiscal periods available to your account. |
| `events` | [v1](#events-v1) | Find dividends, splits, and debt issuance disclosed in SEC filings. |
| `values` | [v1](#values-v1) | Read released filing figures or price-dated snapshots using `tickers` or SEC `ciks`. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

#### `catalog` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `data_fields` | array of strings or null | No | 1–250 items. Each item: `^[a-z][a-z0-9_]{0,99}$` | Account-available data fields to return or filter by. |
| `kind` | string or null | No | `metric`, `ratio` | Filter to reported measures or calculated measures. Omit to list both. |

**Returns**

| Field | Meaning |
| --- | --- |
| `data_fields` | Catalog definitions for financial selectors available to the caller. |
| `data_fields[].additive` | Whether reported intervals can be added or subtracted to derive standalone quarters. |
| `data_fields[].basis` | For a ratio: its definition in one line. |
| `data_fields[].dimensions` | For a metric: `""` for the company total and the XBRL axes it is broken down by. |
| `data_fields[].fiscal_periods` | Released fiscal period selectors for this field. An empty list with period_type price denotes a price-dated snapshot. |
| `data_fields[].formula_version` | Version of the formula used for the field or measure. |
| `data_fields[].group` | Financial statement or subject area under which the catalog organizes this field. |
| `data_fields[].inputs` | Released supporting measures shown for the calculation, when available. |
| `data_fields[].key` | Stable selector for the catalog entry. |
| `data_fields[].kind` | `metric`: read from filings. `ratio`: calculated on request. |
| `data_fields[].name` | Name supplied for this record. |
| `data_fields[].period_type` | Time basis of the definition. Price denotes a market-dated snapshot, instant a point-in-time measure, and duration a reporting interval. |
| `data_fields[].reference` | Public citation link when available. |
| `data_fields[].source_tags` | For a metric: candidate XBRL tags in mapping order. Filing-level fallback rules can leave a period unavailable even when one of these tags reports it. |
| `data_fields[].unit` | `currency`, `currency/shares`, `shares`, `pure` (a decimal), `count`, `days`, or `""` for text and dates. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `events` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ciks` | array of integers or null | No | 1–10 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `tickers` | array of strings or null | No | 1–10 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |
| `kinds` | array of strings or null | No | 1–3 items. Each item: `dividend`, `split`, `debt_issue` | `dividend`, `split`, `debt_issue`. All when left out. |
| `dated_since` | string or null | No | YYYY-MM-DD | Earliest event date included: the declaration, announcement or issue date. 5 years before `as_of` when left out. |
| `dated_until` | string or null | No | YYYY-MM-DD | Latest event date included; `as_of` when left out. |
| `as_of` | string or null | No | YYYY-MM-DD | Include only filings accepted by the end of this date in US Eastern time. Defaults to today. |

**Returns**

| Field | Meaning |
| --- | --- |
| `events` | Corporate actions disclosed in filings, with details by event kind. |
| `events[].accepted_at` | Timestamp when the filing was accepted. |
| `events[].accession_number` | SEC accession number for the filing. |
| `events[].amendment` | True for an event an 8-K/A reports. |
| `events[].cik` | SEC Central Index Key. |
| `events[].data_field` | Field associated with the event’s reported figure. Use it with values only if the current catalog releases it for your account. |
| `events[].debt_issue` | Principal, pricing, and payment terms reported for a debt issuance. |
| `events[].debt_issue.coupon_rate` | The fixed coupon as a decimal (0.0535). Null for floating rate. |
| `events[].debt_issue.currency` | Currency in which the issuer denominated the borrowing. |
| `events[].debt_issue.issue_date` | Date on which the debt was issued. |
| `events[].debt_issue.maturity_date` | Final scheduled date for repayment of principal. |
| `events[].debt_issue.rate_type` | Whether the coupon is fixed or resets with a benchmark. |
| `events[].debt_issue.series_name` | The series as written, such as "5.350% Notes due 2036". |
| `events[].debt_issue.source_quote` | The sentence holding the terms. It may equal the event's quote. |
| `events[].dimension_key` | `""` for the company. Else the share class or note series, as `axis=member`. |
| `events[].dimension_label` | The filing's own label for the dimension. |
| `events[].dividend` | Payout amount per share and the relevant declaration, eligibility, and payment dates. |
| `events[].dividend.amount_basis` | Whether the amount is per pre-split or post-split share. Null unless a split is pending. |
| `events[].dividend.currency` | Currency of the reported cash payment per share. |
| `events[].dividend.declaration_date_basis` | `filing_date` when the document states no declaration date and the filing date stands in. |
| `events[].dividend.dividend_type` | Classification of the payout as regular, special, or another kind. |
| `events[].dividend.ex_date` | First trading date on which buyers do not acquire the right to the declared payment. |
| `events[].dividend.ex_date_basis` | With `ex_date`: stated, or derived from the record date. |
| `events[].dividend.frequency` | As the document states it. Null when it does not. |
| `events[].dividend.pay_date` | Scheduled date on which the company distributes the declared cash. |
| `events[].dividend.record_date` | Date on which the issuer determines holders eligible for the payment. |
| `events[].dividend.source_quote` | The sentence holding the dates. It may equal the event's quote. |
| `events[].event_date` | The declaration (dividend), announcement (split) or issue (debt) date. |
| `events[].filed_date` | Day the disclosure was submitted to the SEC. |
| `events[].form_type` | SEC form type as reported by the filing. |
| `events[].kind` | Corporate action category that determines which event detail object is populated. |
| `events[].reference` | Public citation link when available. |
| `events[].source_locator` | Location of the passage within its document. The locator can be null and its format depends on the extractor. |
| `events[].source_locator.document_sha256` | SHA-256 digest of the document used by the extractor. |
| `events[].source_locator.end` | Exclusive end offset in the normalized document text. |
| `events[].source_locator.normalizer` | Text preparation label. Use it to interpret the character offsets against the same prepared text. |
| `events[].source_locator.read_by` | Label for how the service found the passage, when available. |
| `events[].source_locator.start` | Zero-based start offset in the normalized document text. |
| `events[].source_quote` | The exact passage the value was read from. |
| `events[].source_tag` | `narrative:<Name>` for a sentence, `html:<metric>` for a table cell. |
| `events[].split` | Dates and conversion terms for a change in the number of shares. |
| `events[].split.distribution_date` | Date on which the new shares are scheduled for distribution. |
| `events[].split.effective_date` | The first split-adjusted trading day. |
| `events[].split.effective_date_basis` | Indicates whether the effective date was stated in the filing or inferred from other disclosures. |
| `events[].split.kind` | Direction of the share conversion, forward or reverse. |
| `events[].split.ratio_text` | The ratio as written, such as "ten-for-one". |
| `events[].split.record_date` | Date used to identify holders eligible to receive shares in the split. |
| `events[].split.source_quote` | The sentence holding the dates. It may equal the event's quote. |
| `events[].split.split_from` | Number of old shares surrendered in the stated conversion ratio. |
| `events[].split.split_to` | Number of new shares received in the stated conversion ratio. |
| `events[].unit` | Unit of the reported value. |
| `events[].value` | Dividend per share, split ratio (new shares per old) or principal. |
| `resolved_tickers` | On the first page: requested tickers that found a company which no longer holds them, such as a former ticker. |
| `resolved_tickers[].cik` | The company's SEC CIK, which the records were read by. |
| `resolved_tickers[].company_name` | Name of the company associated with the SEC registrant. |
| `resolved_tickers[].current_ticker` | The company's ticker today, when it has exactly one. |
| `resolved_tickers[].entity_id` | The company in `entities/lookup`. |
| `resolved_tickers[].match` | `current`: the company holds this ticker today. `former`: the company held it (on `as_of`, when one did) and does not hold it today. |
| `resolved_tickers[].reference` | Public citation link when available. |
| `resolved_tickers[].requested` | The ticker as requested. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `values` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–10. Default `10` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `data_fields` | array of strings | Yes | 1–50 items. Each item: `^[a-z][a-z0-9_]{0,99}$` | Account-available data fields to return or filter by. |
| `dimension_keys` | array of strings or null | No | 1–50 items. Each item: At most 2000 characters | Only these dimensions (`""` is the company total). Every dimension when left out. |
| `fiscal_years` | array of integers or null | No | 1–10 items. Each item: 1900–2200 | Issuer fiscal years. Defaults to the last five unless a relative window is requested. |
| `fiscal_periods` | array of strings or null | No | See the dated release and the account catalog. | Use the periods released for every selected field. Omit for snapshots. |
| `last_n_quarters` | integer or null | No | 1–40 | Most recent fiscal quarters per company as of the cutoff, including Q4. May accompany last_n_years. Omit fiscal_years and fiscal_periods. |
| `last_n_years` | integer or null | No | 1–10 | Most recent completed fiscal years per company as of the cutoff, as FY records. May accompany last_n_quarters. Omit fiscal_years and fiscal_periods. |
| `as_of` | string or null | No | YYYY-MM-DD | Cut off filings and prices at this date. Defaults to the earlier of today in US Eastern time and the release end. An explicit cutoff after 2026-12-14 returns 422 for fiscal figures and snapshots. Omit the cutoff or use an in-window date on or before 2026-12-14. |
| `latest_shares` | boolean | No | Default `false` | For supported share-count fields, return current counts without fiscal labels. Other requested fields retain their usual periods. Keep `false` for the fields available to every organization. |
| `ciks` | array of integers or null | No | 1–10 items. Each item: At most 9999999999. >0 | SEC Central Index Keys (CIKs). |
| `tickers` | array of strings or null | No | 1–10 items. Each item: 1–32 characters. `^[A-Za-z0-9][A-Za-z0-9.\-]*$` | Filter by ticker symbols. |

**Returns**

| Field | Meaning |
| --- | --- |
| `resolved_tickers` | Requested tickers that found a company on this page which no longer holds them, such as a company's former ticker. Empty when every ticker is its company's own. |
| `resolved_tickers[].cik` | The company's SEC CIK, which the records were read by. |
| `resolved_tickers[].company_name` | Name of the company associated with the SEC registrant. |
| `resolved_tickers[].current_ticker` | The company's ticker today, when it has exactly one. |
| `resolved_tickers[].entity_id` | The company in `entities/lookup`. |
| `resolved_tickers[].match` | `current`: the company holds this ticker today. `former`: the company held it (on `as_of`, when one did) and does not hold it today. |
| `resolved_tickers[].reference` | Public citation link when available. |
| `resolved_tickers[].requested` | The ticker as requested. |
| `values` | Reported or calculated fiscal and price-dated financial figures. |
| `values[].calculated` | True when the value is derived from inputs, such as a price ratio or a standalone quarter computed from year-to-date filings. |
| `values[].cik` | SEC Central Index Key. |
| `values[].data_field` | Financial selector from the account catalog that identifies the reported measure. |
| `values[].dimension_key` | `""` for the company total. Else sorted `axis=member` pairs. |
| `values[].dimension_label` | The filing's own label for the dimension. |
| `values[].filings` | Every filing the value used, oldest first. |
| `values[].filings[].accepted_at` | Timestamp when the filing was accepted. |
| `values[].filings[].accession_number` | SEC accession number for the filing. |
| `values[].filings[].filed_date` | Day the disclosure was submitted to the SEC. |
| `values[].filings[].form_type` | SEC form type as reported by the filing. |
| `values[].fiscal_period` | Fiscal period associated with the value. Null for a price-dated snapshot. |
| `values[].fiscal_year` | Null for a price ratio, which is dated by `price_date`. |
| `values[].footnotes` | Reviewed disclosure nuance for this fiscal result, including a blank value. |
| `values[].formula_version` | Version of the formula used for the field or measure. |
| `values[].kind` | Distinguishes a filing-backed metric from a computed ratio. |
| `values[].missing_inputs` | With `missing_input`, the data fields that were unavailable. |
| `values[].null_reason` | Machine-readable reason why a value is null. |
| `values[].null_reason_text` | `null_reason` in one plain-English sentence. Null when there is a value. |
| `values[].period_end` | End date of the reported period. |
| `values[].period_start` | Start date of the reported period. |
| `values[].period_type` | An instant is a point-in-time measure and a duration covers a reporting interval. For snapshots, use price_date to locate the value in time. |
| `values[].price_date` | The close's session date, for a price ratio. |
| `values[].price_symbols` | For a price ratio, the listings whose closes on `price_date` it used. The closes themselves are not returned. |
| `values[].reference` | Public citation link when available. |
| `values[].source_tag` | The XBRL or narrative source tag for a reported value. Null for calculated or unavailable values. |
| `values[].unit` | Unit of the reported value. |
| `values[].value` | In base units (dollars, shares). Ratios as decimals. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `catalog` v1 | `data_fields[].kind` | `metric`, `ratio` |
| `catalog` v1 | `data_fields[].period_type` | `instant`, `duration`, `price` |
| `catalog` v1 | `data_fields[].fiscal_periods[]` | `Q1`, `Q2`, `Q3`, `Q4`, `FY` |
| `events` v1 | `events[].kind` | `dividend`, `split`, `debt_issue` |
| `events` v1 | `events[].dividend.dividend_type` | `regular`, `special`, `other` |
| `events` v1 | `events[].dividend.declaration_date_basis` | `stated`, `filing_date` |
| `events` v1 | `events[].dividend.ex_date_basis` | `stated`, `derived` |
| `events` v1 | `events[].dividend.frequency` | `quarterly`, `monthly`, `semiannual`, `annual`, `irregular` |
| `events` v1 | `events[].dividend.amount_basis` | `pre_split`, `post_split` |
| `events` v1 | `events[].split.kind` | `forward`, `reverse` |
| `events` v1 | `events[].split.effective_date_basis` | `stated`, `derived` |
| `events` v1 | `events[].debt_issue.rate_type` | `fixed`, `floating` |
| `events` v1 | `resolved_tickers[].match` | `current`, `former` |
| `values` v1 | `values[].kind` | `metric`, `ratio` |
| `values` v1 | `values[].fiscal_period` | `Q1`, `Q2`, `Q3`, `Q4`, `FY` |
| `values` v1 | `values[].period_type` | `instant`, `duration` |
| `values` v1 | `values[].null_reason` | `not_reported`, `missing_input`, `mixed_restatement`, `not_additive`, `nonpositive_denominator`, `unit_mismatch`, `no_price`, `currency_mismatch` |
| `values` v1 | `resolved_tickers[].match` | `current`, `former` |

### Released fields

After the window ends, omitting `as_of` defaults to the release end (2026-12-14 for this release). The service keeps only in-window values, so pages can contain fewer rows or be empty. Under this release, an explicit `as_of` after 2026-12-14 returns 422 for fiscal figures and price snapshots. Omit it or use an in-window date on or before 2026-12-14. The released set and window can change. Call `catalog` to check the current financial fields and periods for your account.

| Field | Meaning | Released periods | Unit | Operations |
| --- | --- | --- | --- | --- |
| `total_assets` | Carrying value of all recognized resources at period end | `FY`, `Q1`, `Q2`, `Q3`, `Q4` | `currency` | `catalog`, `values` |
| `total_current_assets` | Assets expected to turn into cash or be used within a year or the operating cycle | `FY`, `Q1`, `Q2`, `Q3`, `Q4` | `currency` | `catalog`, `values` |
| `total_current_liabilities` | Obligations due within a year or the operating cycle | `FY`, `Q1`, `Q2`, `Q3`, `Q4` | `currency` | `catalog`, `values` |
| `cash_and_cash_equivalents` | Cash balances and highly liquid short-term investments readily convertible to cash | `FY`, `Q1`, `Q2`, `Q3`, `Q4` | `currency` | `catalog`, `values` |
| `stockholders_equity` | Net assets attributable to shareholders of the parent company | `FY`, `Q1`, `Q2`, `Q3`, `Q4` | `currency` | `catalog`, `values` |
| `market_cap` | Market value of the company’s outstanding shares | `snapshot` | `currency` | `catalog`, `values` |
| `pb_ratio` | Market capitalization divided by parent stockholders’ equity | `snapshot` | `pure` | `catalog`, `values` |
| `industry_name` | Industry classification within the group | `current` | — | `scan`, [`scan_fields`](stocks.md#scan_fields-v1) |
| `sector_name` | Broadest industry classification assigned to the company | `current` | — | `scan`, [`scan_fields`](stocks.md#scan_fields-v1) |
| `industry_group_name` | Group of related industries within the sector | `current` | — | `scan`, [`scan_fields`](stocks.md#scan_fields-v1) |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

See [Get Apple total assets within the released window](../clifton_search.md#get-apple-total-assets-within-the-released-window) for a `values` example.

### Find reported Apple dividend events

```json
{"scope":"company-fundamentals","version":1,"request":{"type":"events","tickers":["AAPL"],"kinds":["dividend"]}}
```

Illustrative response excerpt.

```json
{
  "events": [
    {
      "cik": 320193,
      "kind": "dividend",
      "event_date": "2022-01-27",
      "value": "0.22",
      "unit": "USD/shares"
    }
  ]
}
```

### List ratio definitions available to your account

```json
{"scope":"company-fundamentals","version":1,"request":{"type":"catalog","kind":"ratio"}}
```

Illustrative response excerpt.

```json
{
  "data_fields": [
    {
      "key": "pb_ratio",
      "name": "Price to book",
      "kind": "ratio",
      "period_type": "price",
      "fiscal_periods": [],
      "unit": "pure"
    }
  ]
}
```
