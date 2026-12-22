# `funds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

SEC fund profiles, screening, reports, metrics, holdings, holders, service providers, portfolio exposure, and prospectuses.

Use [ETF funds](etf_funds.md) for ETF metrics and [mutual funds](mutual_funds.md) for money market and ultra-short bond share-class series.

## Operations

| Type | Versions |
| --- | --- |
| `exposure` | [v1](#exposure-v1) |
| `holders` | [v1](#holders-v1) |
| `holdings` | [v1](#holdings-v1) |
| `metrics` | [v1](#metrics-v1) |
| `profile` | [v1](#profile-v1) |
| `prospectus` | [v1](#prospectus-v1) |
| `providers` | [v1](#providers-v1) |
| `reports` | [v1](#reports-v1) |
| `screen` | [v1](#screen-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The filings policy removes licensed security identifiers from the structured filing records and their nested detail.

See [Metrics and units](#metrics-and-units) for definitions.

Form N-PORT is the SEC’s portfolio holdings report. Use `screen` to find fund profiles by fund type, operating characteristics, or minimum average net assets. Use `metrics` for dated measures.

`**` marks additional filing detail fields. The form, instrument, and disclosures in each filing determine which fields and nested sections appear.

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

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `exposure` | Aggregate positions grouped by fund or by the underlying issuer. |
| `exposure[].accession_number` | The fund's report, when grouped by fund. |
| `exposure[].fund_key` | Set when grouped by fund. |
| `exposure[].fund_name` | Name under which the fund appears in the records. |
| `exposure[].funds` | Number of distinct funds contributing to the aggregate. |
| `exposure[].lei` | Set when grouped by issuer. |
| `exposure[].lines` | Number of individual reported positions contributing to the aggregate. |
| `exposure[].pct_of_net_assets` | Exposure as a percentage of the fund’s net assets when grouped by fund. |
| `exposure[].period_end` | End date of the reported period. |
| `exposure[].reference` | Public citation link when available. |
| `exposure[].value_usd` | Value in US dollars. |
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

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `holders` | Funds with a disclosed position in the selected security. |
| `holders[].accession_number` | SEC accession number for the filing. |
| `holders[].balance` | Quantity of the position reported by the fund. Interpret it in the filing’s quantity units. |
| `holders[].form_type` | SEC form type as reported by the filing. |
| `holders[].fund_key` | Fund or series key used to connect records across filings. |
| `holders[].fund_name` | Name under which the fund appears in the records. |
| `holders[].pct_of_net_assets` | Percentage of the reporting fund’s net assets represented by this position. |
| `holders[].period_end` | End date of the reported period. |
| `holders[].prior_balance` | Position quantity from the preceding comparable report for the same fund and security. |
| `holders[].prior_period_end` | The fund's previous report holding this security, if any. |
| `holders[].prior_value_usd` | Prior value in US dollars. |
| `holders[].reference` | Public citation link when available. |
| `holders[].registrant_cik` | SEC Central Index Key of the registrant. |
| `holders[].ticker` | Requested symbol matched to the security held by the fund. |
| `holders[].value_usd` | Value in US dollars. |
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
| `unmatched_tickers` | Requested tickers that could not be matched to a security. Holder coverage for them is unknown. |

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_key` | string | Yes | `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund key. |
| `period_end` | string or null | No | YYYY-MM-DD | Period end. |
| `asset_categories` | array of strings or null | No | 1–50 items. Each item: 1–64 characters | Asset categories. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `holdings` | Individual positions reported by the fund. |
| `holdings[].accession_number` | SEC accession number for the filing. |
| `holdings[].asset_category` | Filing category for the asset held, such as debt or equity. |
| `holdings[].balance` | Quantity of the position reported by the fund. Interpret it in the filing’s quantity units. |
| `holdings[].country` | Country attributed to the holding in the fund’s filing. |
| `holdings[].currency` | Currency used to express reported monetary values for the holding. |
| `holdings[].detail` | Additional instrument disclosures as filed. Sections depend on the form and instrument. |
| `holdings[].detail.**` | Additional as-filed fields under this object. Their keys and nesting vary. |
| `holdings[].detail.coupon` | Coupon reported for the portfolio security. |
| `holdings[].detail.daily_liquid` | Whether the security qualifies as a daily liquid asset. |
| `holdings[].detail.debt` | Terms and risk characteristics for debt instruments. |
| `holdings[].detail.demand_features` | Demand features reported for the security. |
| `holdings[].detail.derivative` | Contract details for derivative positions. |
| `holdings[].detail.exchange_rate` | The reported exchange rate for the position’s currency. |
| `holdings[].detail.lending` | Securities lending and collateral information for the position. |
| `holdings[].detail.ratings` | Credit ratings reported for the position. |
| `holdings[].detail.repo` | Terms and collateral for repurchase agreements. |
| `holdings[].detail.weekly_liquid` | Whether the security qualifies as a weekly liquid asset. |
| `holdings[].fair_value_level` | Fair-value hierarchy level for the inputs used to value the position. |
| `holdings[].form_type` | SEC form type as reported by the filing. |
| `holdings[].fund_key` | Fund or series key used to connect records across filings. |
| `holdings[].is_derivative` | True when the record concerns a derivative security or contract. |
| `holdings[].is_restricted` | True when the fund reports restrictions on resale of the security. |
| `holdings[].issuer_category` | Filing classification of the entity that issued the holding. |
| `holdings[].lei` | Legal Entity Identifier. |
| `holdings[].line_no` | Line number of the item in its filing or report. |
| `holdings[].maturity_date` | Final scheduled date for repayment of principal. |
| `holdings[].name` | Name supplied for this record. |
| `holdings[].other_ids` | Additional identifier attributes recorded for the instrument. |
| `holdings[].other_ids.*` | Entry keyed by the corresponding field or dimension name. |
| `holdings[].payoff_profile` | Type of payoff defined by the security terms. |
| `holdings[].pct_of_net_assets` | Percentage of the reporting fund’s net assets represented by this position. |
| `holdings[].period_end` | End date of the reported period. |
| `holdings[].reference` | Public citation link when available. |
| `holdings[].ticker` | Trading symbol of the portfolio security, when matched. |
| `holdings[].title` | Security designation as shown in the fund’s holdings report. |
| `holdings[].units` | Reported quantity code, such as shares or principal amount. It determines how to interpret balance. |
| `holdings[].value_usd` | Value in US dollars. |
| `holdings[].yield_pct` | Security yield expressed in percentage points as reported by the fund. |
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

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].accession_number` | SEC accession number for the filing. |
| `metrics[].as_of` | Date that the reported fund measure represents. |
| `metrics[].class_id` | Empty for a fund-level number. |
| `metrics[].form_type` | SEC form type as reported by the filing. |
| `metrics[].fund_key` | Fund or series key used to connect records across filings. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].period` | Reporting interval or snapshot basis attached to the observation. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `profile` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `registrant_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | Registrant ciks. |
| `tickers` | array of strings or null | No | 1–100 items. Each item: `^[A-Z0-9.\-]{1,16}$` | Filter by ticker symbols. |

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
| `profiles` | Fund identification, classification, and operating attributes as disclosed. |
| `profiles[].accession_number` | SEC accession number for the filing. |
| `profiles[].avg_net_assets` | Mean fund assets less liabilities over the reported interval. |
| `profiles[].detail` | Additional Form N-CEN disclosures. Sections appear when the filing supplies them. |
| `profiles[].detail.**` | Additional as-filed fields under this object. Their keys and nesting vary. |
| `profiles[].detail.avg_portfolio_securities_value` | Average portfolio securities value reported for the period. |
| `profiles[].detail.closed_end` | Closed-end fund disclosures when filed. |
| `profiles[].detail.etf` | ETF listings, creation and redemption terms, and transaction fees when available. |
| `profiles[].detail.etf.creation_unit_num_of_shares` | Number of shares in one creation unit. |
| `profiles[].detail.etf.is_collateral_required` | Whether collateral is required for creation or redemption. |
| `profiles[].detail.etf.is_in_kind_etf` | Whether the ETF reports in-kind creation or redemption. |
| `profiles[].detail.etf.listings` | Trading venues and symbols as filed. |
| `profiles[].detail.etf.listings[].exchange` | Exchange reported for this listing. |
| `profiles[].detail.etf.listings[].ticker` | Trading symbol reported for this listing. |
| `profiles[].detail.fund_lend_securities` | Securities lending disclosures, including reported adverse impacts and liquidation. |
| `profiles[].detail.fund_types` | Fund classifications and related disclosures as filed. |
| `profiles[].detail.fund_types.fundType` | Fund type reported on Form N-CEN. |
| `profiles[].detail.fund_types.indexFundInfo` | Index fund affiliation, exclusivity, and tracking differences and volatility. |
| `profiles[].detail.fund_types.masterFeederFundInfo` | Master-feeder fund disclosures. |
| `profiles[].detail.fund_types.masterFeederFundInfo.feederFunds` | Feeder fund names and registration information as filed. |
| `profiles[].detail.is_admin_hired_or_terminated` | Whether a fund administrator was hired or terminated. |
| `profiles[].detail.is_brokerage_research_payment` | Whether the fund reports brokerage payments for research or services. |
| `profiles[].detail.is_custodian_hired_or_terminated` | Whether a custodian was hired or terminated. |
| `profiles[].detail.is_expense_limitation_in_place` | Whether the fund reports an expense limitation. |
| `profiles[].detail.is_expense_reduced_or_waived` | Whether fund expenses were reduced or waived. |
| `profiles[].detail.is_expense_waived_recoupable` | Whether waived expenses can be recouped. |
| `profiles[].detail.is_fees_waived_recoupable` | Whether waived fees can be recouped. |
| `profiles[].detail.is_first_filing` | Whether this is the fund’s first filing. |
| `profiles[].detail.is_foreign_subsidiary` | Whether the fund reports investing through a foreign subsidiary. |
| `profiles[].detail.is_fund_securities_lending` | Whether the fund reports engaging in securities lending. |
| `profiles[].detail.is_interfund_borrowing` | Whether the fund reports borrowing from other funds. |
| `profiles[].detail.is_interfund_lending` | Whether the fund reports lending to other funds. |
| `profiles[].detail.is_liquidity_hired_terminated` | Whether a liquidity classification service was hired or terminated. |
| `profiles[].detail.is_pricing_service_hired_or_terminated` | Whether a pricing service was hired or terminated. |
| `profiles[].detail.is_shareholder_service_hired_terminated` | Whether a shareholder service provider was hired or terminated. |
| `profiles[].detail.is_transfer_agent_hired_or_terminated` | Whether a transfer agent was hired or terminated. |
| `profiles[].detail.num_added_class` | Number of share classes added during the period. |
| `profiles[].detail.num_authorized_class` | Number of authorized share classes. |
| `profiles[].detail.num_terminated_class` | Number of share classes terminated during the period. |
| `profiles[].detail.other_fee_desc` | Description of other fees paid to agents or managers as filed. |
| `profiles[].detail.payment_to_agent_manager_types` | Types of payments reported to agents or managers. |
| `profiles[].detail.rely_on_rule_types` | Rule types the fund reports relying on. |
| `profiles[].detail.series_lei` | Legal Entity Identifier of the fund series. |
| `profiles[].exchange` | Venue on which the security or fund class is listed. |
| `profiles[].fund_key` | Fund or series key used to connect records across filings. |
| `profiles[].fund_name` | Name under which the fund appears in the records. |
| `profiles[].fund_types` | Investment company classifications reported on the form. |
| `profiles[].had_nav_error` | Whether the fund disclosed an error in calculating its net asset value. |
| `profiles[].has_credit_line` | Whether the fund reported access to a borrowing facility. |
| `profiles[].investment_company_type` | Regulatory classification reported by the investment company. |
| `profiles[].is_closed_end` | Whether the investment company is structured as a closed-end fund. |
| `profiles[].is_etf` | Whether the row identifies an exchange-traded fund. |
| `profiles[].is_index` | Whether the fund seeks to replicate an index. |
| `profiles[].is_non_diversified` | Whether the investment company is classified as non-diversified in the filing. |
| `profiles[].lends_securities` | Whether the fund reports making securities available for borrowing. |
| `profiles[].period_end` | End date of the reported period. |
| `profiles[].reference` | Public citation link when available. |
| `profiles[].registrant_cik` | SEC Central Index Key of the registrant. |
| `profiles[].registrant_name` | Legal name of the entity that submitted the fund filing. |
| `profiles[].tickers` | Trading symbols for share classes associated with the fund. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `prospectus` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `20` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `fund_keys` | array of strings or null | No | 1–100 items. Each item: `^(S[0-9]{9}\|[1-9][0-9]{0,9})$` | Fund keys. |
| `tickers` | array of strings or null | No | 1–100 items. Each item: `^[A-Z0-9.\-]{1,16}$` | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `as_of_date` | The day answered for. |
| `funds` | Prospectus disclosures for the requested investment funds. |
| `funds[].accession_number` | The fund's newest prospectus filing filed by as_of. |
| `funds[].asset_class_focus` | Asset class emphasized in the stated investment strategy. |
| `funds[].asset_class_focus.value` | Null when no filing states it. |
| `funds[].class_ids` | SEC identifiers of the share classes listed in the prospectus. |
| `funds[].fund_key` | Fund or series key used to connect records across filings. |
| `funds[].fund_name` | Name under which the fund appears in the records. |
| `funds[].managers` | Current portfolio management disclosures and reported changes. |
| `funds[].managers.changes` | Supplements' changes applied on top, oldest first. |
| `funds[].managers.changes[].accession_number` | SEC accession number for the filing. |
| `funds[].managers.changes[].change` | Description of the update to the portfolio management team. |
| `funds[].managers.changes[].effective_date` | Date the management appointment or departure applies. |
| `funds[].managers.changes[].filed_date` | Date the management change was reported to the SEC. |
| `funds[].managers.changes[].form_type` | SEC form type as reported by the filing. |
| `funds[].managers.changes[].name` | Name supplied for this record. |
| `funds[].managers.value` | The managers on as_of: the newest list a filing states, with later supplements' changes applied. Null when no filing lists them. |
| `funds[].managers.value[].name` | Name supplied for this record. |
| `funds[].managers.value[].since` | Date or reporting year when the individual began managing the fund. |
| `funds[].managers.value[].title` | Portfolio management position identified in the prospectus. |
| `funds[].market_cap_focus` | Size segment of companies targeted by the stated investment strategy. |
| `funds[].market_cap_focus.value` | Null when no filing states it. |
| `funds[].objective` | Stated investment objective from the prospectus. |
| `funds[].objective.value` | Null when no filing states it. |
| `funds[].reference` | Public citation link when available. |
| `funds[].registrant_cik` | SEC Central Index Key of the registrant. |
| `funds[].registrant_name` | Legal name of the entity that submitted the fund filing. |
| `funds[].strategy` | Prospectus disclosure explaining how the fund pursues its investment objective. |
| `funds[].strategy.value` | Null when no filing states it. |
| `funds[].tickers` | Trading symbols for share classes associated with the fund. |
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
| `providers` | Organizations that the fund reports as providing services. |
| `providers[].accession_number` | SEC accession number for the filing. |
| `providers[].commission_usd` | Commission in US dollars. |
| `providers[].country` | Jurisdiction of the provider’s address in the filing. |
| `providers[].crd_number` | Central Registration Depository number of the named party. |
| `providers[].detail` | Additional service-provider disclosures from the filing. |
| `providers[].detail.**` | Additional as-filed fields under this object. Their keys and nesting vary. |
| `providers[].detail.cik` | SEC Central Index Key of the provider when supplied. |
| `providers[].detail.city` | Auditor’s city as reported by the fund. |
| `providers[].detail.form_role` | Service-provider role as reported on the form. |
| `providers[].detail.is_sub` | Whether the firm is reported as a sub-provider. |
| `providers[].detail.pcaob_number` | Public Company Accounting Oversight Board registration number. |
| `providers[].detail.state_country` | Auditor’s state or country as reported by the fund. |
| `providers[].ended_on` | Date the provider’s service relationship ended. |
| `providers[].file_number` | SEC file number under which the registrant files reports. |
| `providers[].filed_date` | Date the service-provider information was filed with the SEC. |
| `providers[].form_type` | SEC form type as reported by the filing. |
| `providers[].fund_key` | Empty for a registrant-level provider. |
| `providers[].is_affiliated` | Whether the filing identifies the provider as affiliated with the fund. |
| `providers[].lei` | Legal Entity Identifier. |
| `providers[].line_no` | Line number of the item in its filing or report. |
| `providers[].name` | Name supplied for this record. |
| `providers[].purchase_usd` | Purchase in US dollars. |
| `providers[].redemption_usd` | Redemption in US dollars. |
| `providers[].reference` | Public citation link when available. |
| `providers[].registrant_cik` | SEC Central Index Key of the registrant. |
| `providers[].registrant_name` | Legal name of the entity that submitted the fund filing. |
| `providers[].role` | Service performed for the fund, such as custody or administration. |
| `providers[].rssd_id` | Federal Reserve identifier for the institution. |
| `providers[].started_on` | Date the provider’s service relationship began. |
| `providers[].state` | Jurisdiction of the provider’s address in the filing. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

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
| `reports` | Disclosed fund filing summaries with report-specific detail when available. |
| `reports[].accession_number` | SEC accession number for the filing. |
| `reports[].current` | Whether this is the effective filing for the fund and reporting period. |
| `reports[].detail` | Additional report information when available. Sections depend on the form and the fund. |
| `reports[].detail.**` | Additional as-filed fields under this object. Their keys and nesting vary. |
| `reports[].detail.balance_sheet` | Additional Form N-PORT balance sheet items, including amounts payable by counterparty and maturity. |
| `reports[].detail.balance_sheet.assets_attributable_to_misc_securities` | Assets attributable to miscellaneous securities. |
| `reports[].detail.balance_sheet.assets_invested` | Amount of assets invested. |
| `reports[].detail.balance_sheet.cash_not_reported_elsewhere` | Cash and cash equivalents omitted from other reported items. |
| `reports[].detail.balance_sheet.delayed_delivery` | Amount due for delayed-delivery purchases. |
| `reports[].detail.balance_sheet.liquidation_preference` | Liquidation preference amount reported by the fund. |
| `reports[].detail.balance_sheet.payable_after_year_banks` | Amounts payable to banks after one year. |
| `reports[].detail.balance_sheet.payable_after_year_controlled_companies` | Amounts payable to controlled companies after one year. |
| `reports[].detail.balance_sheet.payable_after_year_other` | Amounts payable to other counterparties after one year. |
| `reports[].detail.balance_sheet.payable_after_year_other_affiliates` | Amounts payable to other affiliates after one year. |
| `reports[].detail.balance_sheet.payable_within_year_banks` | Amounts payable to banks within one year. |
| `reports[].detail.balance_sheet.payable_within_year_controlled_companies` | Amounts payable to controlled companies within one year. |
| `reports[].detail.balance_sheet.payable_within_year_other` | Amounts payable to other counterparties within one year. |
| `reports[].detail.balance_sheet.payable_within_year_other_affiliates` | Amounts payable to other affiliates within one year. |
| `reports[].detail.balance_sheet.standby_commitments` | Amount of standby commitments. |
| `reports[].detail.derivative_gains` | Monthly realized gains and changes in unrealized appreciation as filed on Form N-PORT. |
| `reports[].detail.derivative_gains.derivatives` | Gains by derivative contract category and month. |
| `reports[].detail.derivative_gains.other_than_derivatives` | Gains on investments other than derivatives. |
| `reports[].detail.derivative_gains.other_than_derivatives.month1` | Gains reported for month 1 of the period. |
| `reports[].detail.derivative_gains.other_than_derivatives.month1.netRealizedGain` | Net realized gain or loss. |
| `reports[].detail.derivative_gains.other_than_derivatives.month1.netUnrealizedAppr` | Net change in unrealized appreciation or depreciation. |
| `reports[].detail.derivative_gains.other_than_derivatives.month2` | Gains reported for month 2 of the period. |
| `reports[].detail.derivative_gains.other_than_derivatives.month2.netRealizedGain` | Net realized gain or loss. |
| `reports[].detail.derivative_gains.other_than_derivatives.month2.netUnrealizedAppr` | Net change in unrealized appreciation or depreciation. |
| `reports[].detail.derivative_gains.other_than_derivatives.month3` | Gains reported for month 3 of the period. |
| `reports[].detail.derivative_gains.other_than_derivatives.month3.netRealizedGain` | Net realized gain or loss. |
| `reports[].detail.derivative_gains.other_than_derivatives.month3.netUnrealizedAppr` | Net change in unrealized appreciation or depreciation. |
| `reports[].detail.government` | Whether the money market fund reports that it is a government fund. |
| `reports[].detail.lending_borrowers` | Securities lending borrowers as filed. |
| `reports[].detail.liquidity_fee_applies` | Whether the money market fund reports that a liquidity fee applies. |
| `reports[].detail.liquidity_fees` | Reported periods and terms of money market fund liquidity fees. |
| `reports[].detail.non_cash_collateral` | Whether the fund reports holding non-cash collateral. |
| `reports[].detail.non_cash_collateral_held` | Amounts and characteristics of non-cash collateral held. |
| `reports[].detail.portfolio_amortized_cost` | Amortized cost of the money market fund’s portfolio. |
| `reports[].detail.portfolio_value` | Value of portfolio securities reported by the money market fund. |
| `reports[].detail.risk` | Form N-PORT interest-rate and credit-spread sensitivity disclosures as filed. |
| `reports[].detail.risk.credit_spread_investment_grade` | Investment-grade credit-spread sensitivity. |
| `reports[].detail.risk.credit_spread_investment_grade.10y` | Reported sensitivity at the ten-year maturity. |
| `reports[].detail.risk.credit_spread_investment_grade.1y` | Reported sensitivity at the one-year maturity. |
| `reports[].detail.risk.credit_spread_investment_grade.30y` | Reported sensitivity at the thirty-year maturity. |
| `reports[].detail.risk.credit_spread_investment_grade.3m` | Reported sensitivity at the three-month maturity. |
| `reports[].detail.risk.credit_spread_investment_grade.5y` | Reported sensitivity at the five-year maturity. |
| `reports[].detail.risk.credit_spread_non_investment_grade` | Non-investment-grade credit-spread sensitivity. |
| `reports[].detail.risk.credit_spread_non_investment_grade.10y` | Reported sensitivity at the ten-year maturity. |
| `reports[].detail.risk.credit_spread_non_investment_grade.1y` | Reported sensitivity at the one-year maturity. |
| `reports[].detail.risk.credit_spread_non_investment_grade.30y` | Reported sensitivity at the thirty-year maturity. |
| `reports[].detail.risk.credit_spread_non_investment_grade.3m` | Reported sensitivity at the three-month maturity. |
| `reports[].detail.risk.credit_spread_non_investment_grade.5y` | Reported sensitivity at the five-year maturity. |
| `reports[].detail.risk.interest_rate` | Interest-rate sensitivity by currency. |
| `reports[].detail.risk.interest_rate[].currency` | Currency for the interest-rate sensitivity values. |
| `reports[].detail.risk.interest_rate[].dv01` | Portfolio value sensitivity to a one-basis-point interest-rate change. |
| `reports[].detail.risk.interest_rate[].dv01.10y` | Reported sensitivity at the ten-year maturity. |
| `reports[].detail.risk.interest_rate[].dv01.1y` | Reported sensitivity at the one-year maturity. |
| `reports[].detail.risk.interest_rate[].dv01.30y` | Reported sensitivity at the thirty-year maturity. |
| `reports[].detail.risk.interest_rate[].dv01.3m` | Reported sensitivity at the three-month maturity. |
| `reports[].detail.risk.interest_rate[].dv01.5y` | Reported sensitivity at the five-year maturity. |
| `reports[].detail.risk.interest_rate[].dv100` | Portfolio value sensitivity to a 100-basis-point interest-rate change. |
| `reports[].detail.risk.interest_rate[].dv100.10y` | Reported sensitivity at the ten-year maturity. |
| `reports[].detail.risk.interest_rate[].dv100.1y` | Reported sensitivity at the one-year maturity. |
| `reports[].detail.risk.interest_rate[].dv100.30y` | Reported sensitivity at the thirty-year maturity. |
| `reports[].detail.risk.interest_rate[].dv100.3m` | Reported sensitivity at the three-month maturity. |
| `reports[].detail.risk.interest_rate[].dv100.5y` | Reported sensitivity at the five-year maturity. |
| `reports[].detail.series_lei` | Legal Entity Identifier of the fund series. |
| `reports[].detail.stable_price_per_share` | Stable price per share reported by the money market fund. |
| `reports[].detail.unassigned_returns` | Monthly returns that the filing does not associate with a share class. |
| `reports[].detail.value_at_risk` | Value-at-risk disclosures, including designated reference portfolios when supplied. |
| `reports[].form_type` | SEC form type as reported by the filing. |
| `reports[].fund_key` | Fund or series key used to connect records across filings. |
| `reports[].fund_name` | Name under which the fund appears in the records. |
| `reports[].holdings_count` | Number of holdings listed in this report. |
| `reports[].investment_company_type` | Regulatory classification reported by the investment company. |
| `reports[].is_etf` | Whether the row identifies an exchange-traded fund. |
| `reports[].is_feeder` | Whether the fund invests through a master fund. |
| `reports[].is_master` | Whether the fund serves as the pooled vehicle for feeder funds. |
| `reports[].is_retail_mmf` | Whether the money market fund is classified for retail investors. |
| `reports[].is_stable_nav` | Whether the money market fund seeks a stable net asset value per share. |
| `reports[].mmf_category` | Money market fund category reported on the filing. |
| `reports[].net_assets` | Fund assets after subtracting liabilities as of the report date. |
| `reports[].period_end` | End date of the reported period. |
| `reports[].reference` | Public citation link when available. |
| `reports[].registrant_cik` | SEC Central Index Key of the registrant. |
| `reports[].shares_outstanding` | Number of issued shares held by investors for the period or security class. |
| `reports[].total_assets` | Reported value of the resources held by the fund. |
| `reports[].total_liabilities` | Reported obligations and amounts payable by the fund. |
| `reports[].wal_days` | Weighted average life, money funds only. |
| `reports[].wam_days` | Weighted average maturity, money funds only. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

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
| `profiles` | Fund identification, classification, and operating attributes as disclosed. |
| `profiles[].accession_number` | SEC accession number for the filing. |
| `profiles[].avg_net_assets` | Mean fund assets less liabilities over the reported interval. |
| `profiles[].detail` | Additional Form N-CEN disclosures. Sections appear when the filing supplies them. |
| `profiles[].detail.**` | Additional as-filed fields under this object. Their keys and nesting vary. |
| `profiles[].detail.avg_portfolio_securities_value` | Average portfolio securities value reported for the period. |
| `profiles[].detail.closed_end` | Closed-end fund disclosures when filed. |
| `profiles[].detail.etf` | ETF listings, creation and redemption terms, and transaction fees when available. |
| `profiles[].detail.etf.creation_unit_num_of_shares` | Number of shares in one creation unit. |
| `profiles[].detail.etf.is_collateral_required` | Whether collateral is required for creation or redemption. |
| `profiles[].detail.etf.is_in_kind_etf` | Whether the ETF reports in-kind creation or redemption. |
| `profiles[].detail.etf.listings` | Trading venues and symbols as filed. |
| `profiles[].detail.etf.listings[].exchange` | Exchange reported for this listing. |
| `profiles[].detail.etf.listings[].ticker` | Trading symbol reported for this listing. |
| `profiles[].detail.fund_lend_securities` | Securities lending disclosures, including reported adverse impacts and liquidation. |
| `profiles[].detail.fund_types` | Fund classifications and related disclosures as filed. |
| `profiles[].detail.fund_types.fundType` | Fund type reported on Form N-CEN. |
| `profiles[].detail.fund_types.indexFundInfo` | Index fund affiliation, exclusivity, and tracking differences and volatility. |
| `profiles[].detail.fund_types.masterFeederFundInfo` | Master-feeder fund disclosures. |
| `profiles[].detail.fund_types.masterFeederFundInfo.feederFunds` | Feeder fund names and registration information as filed. |
| `profiles[].detail.is_admin_hired_or_terminated` | Whether a fund administrator was hired or terminated. |
| `profiles[].detail.is_brokerage_research_payment` | Whether the fund reports brokerage payments for research or services. |
| `profiles[].detail.is_custodian_hired_or_terminated` | Whether a custodian was hired or terminated. |
| `profiles[].detail.is_expense_limitation_in_place` | Whether the fund reports an expense limitation. |
| `profiles[].detail.is_expense_reduced_or_waived` | Whether fund expenses were reduced or waived. |
| `profiles[].detail.is_expense_waived_recoupable` | Whether waived expenses can be recouped. |
| `profiles[].detail.is_fees_waived_recoupable` | Whether waived fees can be recouped. |
| `profiles[].detail.is_first_filing` | Whether this is the fund’s first filing. |
| `profiles[].detail.is_foreign_subsidiary` | Whether the fund reports investing through a foreign subsidiary. |
| `profiles[].detail.is_fund_securities_lending` | Whether the fund reports engaging in securities lending. |
| `profiles[].detail.is_interfund_borrowing` | Whether the fund reports borrowing from other funds. |
| `profiles[].detail.is_interfund_lending` | Whether the fund reports lending to other funds. |
| `profiles[].detail.is_liquidity_hired_terminated` | Whether a liquidity classification service was hired or terminated. |
| `profiles[].detail.is_pricing_service_hired_or_terminated` | Whether a pricing service was hired or terminated. |
| `profiles[].detail.is_shareholder_service_hired_terminated` | Whether a shareholder service provider was hired or terminated. |
| `profiles[].detail.is_transfer_agent_hired_or_terminated` | Whether a transfer agent was hired or terminated. |
| `profiles[].detail.num_added_class` | Number of share classes added during the period. |
| `profiles[].detail.num_authorized_class` | Number of authorized share classes. |
| `profiles[].detail.num_terminated_class` | Number of share classes terminated during the period. |
| `profiles[].detail.other_fee_desc` | Description of other fees paid to agents or managers as filed. |
| `profiles[].detail.payment_to_agent_manager_types` | Types of payments reported to agents or managers. |
| `profiles[].detail.rely_on_rule_types` | Rule types the fund reports relying on. |
| `profiles[].detail.series_lei` | Legal Entity Identifier of the fund series. |
| `profiles[].exchange` | Venue on which the security or fund class is listed. |
| `profiles[].fund_key` | Fund or series key used to connect records across filings. |
| `profiles[].fund_name` | Name under which the fund appears in the records. |
| `profiles[].fund_types` | Investment company classifications reported on the form. |
| `profiles[].had_nav_error` | Whether the fund disclosed an error in calculating its net asset value. |
| `profiles[].has_credit_line` | Whether the fund reported access to a borrowing facility. |
| `profiles[].investment_company_type` | Regulatory classification reported by the investment company. |
| `profiles[].is_closed_end` | Whether the investment company is structured as a closed-end fund. |
| `profiles[].is_etf` | Whether the row identifies an exchange-traded fund. |
| `profiles[].is_index` | Whether the fund seeks to replicate an index. |
| `profiles[].is_non_diversified` | Whether the investment company is classified as non-diversified in the filing. |
| `profiles[].lends_securities` | Whether the fund reports making securities available for borrowing. |
| `profiles[].period_end` | End date of the reported period. |
| `profiles[].reference` | Public citation link when available. |
| `profiles[].registrant_cik` | SEC Central Index Key of the registrant. |
| `profiles[].registrant_name` | Legal name of the entity that submitted the fund filing. |
| `profiles[].tickers` | Trading symbols for share classes associated with the fund. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `prospectus` v1 | `funds[].managers.changes[].change` | `added`, `removed` |

### Metrics and units

Applies to `metrics` v1.

| Metric | Meaning | Unit |
| --- | --- | --- |
| `brokerage_commissions_usd` | Amount the fund paid to brokers to execute trades. | `usd` |
| `daily_avg_net_assets_usd` | Mean of the fund’s daily assets minus liabilities over the reported period. | `usd` |
| `daily_liquid_assets_pct` | Percentage of assets meeting the money market fund’s daily liquidity criteria. | `pct` |
| `daily_liquid_assets_usd` | Dollar amount of assets meeting the money market fund’s daily liquidity criteria. | `usd` |
| `gross_redemptions_usd` | Gross daily share redemptions reported on Form N-MFP3, in US dollars. | `usd` |
| `gross_subscriptions_usd` | Gross daily share subscriptions reported on Form N-MFP3, in US dollars. | `usd` |
| `management_fee_pct` | Adviser compensation expressed as a percentage of the fund’s asset base. | `pct` |
| `market_price_per_share` | Price of one fund share at the end of the reported trading session. | `usd_per_share` |
| `monthly_avg_net_assets_usd` | Mean of the fund’s net asset observations over the reported month. | `usd` |
| `nav_per_share` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. | `usd_per_share` |
| `net_assets_usd` | Fund assets remaining after deducting liabilities. | `usd` |
| `net_operating_expenses_pct` | Operating expenses relative to fund assets after applicable waivers and reimbursements. | `pct` |
| `principal_transactions_usd` | Amount of trades in which a dealer acted as counterparty for its own account. | `usd` |
| `realized_gain_usd` | Net gains or losses recognized on positions closed during the reporting period. | `usd` |
| `redemptions_usd` | Monthly share redemptions reported on Form N-PORT, in US dollars. | `usd` |
| `reinvestments_usd` | Cash distributions used to acquire additional shares during the period. | `usd` |
| `sales_usd` | Monthly share sales reported on Form N-PORT, in US dollars. | `usd` |
| `securities_lending_income_usd` | Amount earned from temporarily lending portfolio securities. | `usd` |
| `seven_day_gross_yield_pct` | Annualized income over seven days before fund operating expenses. | `pct` |
| `seven_day_net_yield_pct` | Annualized investment income over seven days after expenses, using the disclosed fund yield. | `pct` |
| `shares_outstanding` | Number of fund shares issued and held by investors as of the observation date. | `shares` |
| `total_return_pct` | Change in investment value, including distributions, expressed as a percentage. | `pct` |
| `unrealized_appreciation_usd` | Change in the value of positions still held, before disposal. | `usd` |
| `weekly_liquid_assets_pct` | Percentage of assets meeting the money market fund’s weekly liquidity criteria. | `pct` |
| `weekly_liquid_assets_usd` | Dollar amount of assets meeting the money market fund’s weekly liquidity criteria. | `usd` |

## Lists that depend on current records

Observe filing types in `reports` and fund identifiers in `profile` or `screen`.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Screen for ETFs

```json
{"scope":"funds","version":1,"request":{"type":"screen","is_etf":true,"page_size":2}}
```

Illustrative response excerpt.

```json
{
  "profiles": [
    {
      "fund_key": "S000000001",
      "fund_name": "Example Equity Index ETF",
      "is_etf": true
    }
  ]
}
```

### Find SEC-filed fund reports

```json
{"scope":"funds","version":1,"request":{"type":"reports","period_from":"2026-09-01","period_to":"2026-09-30","form":"NPORT-P","page_size":2}}
```

Illustrative response excerpt.

```json
{
  "reports": [
    {
      "accession_number": "0000000000-26-000001",
      "form_type": "NPORT-P",
      "period_end": "2026-09-30"
    }
  ]
}
```
