# `etf_funds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

ETF profiles, holdings, metrics, composition, and facts from company filings and market data.

Use [ETFs](etfs.md) for instrument identifiers or [funds](funds.md) for SEC fund-report records and prospectuses.

## Operations

| Type | Versions |
| --- | --- |
| `composition` | [v1](#composition-v1) |
| `funds` | [v1](#funds-v1) |
| `holdings` | [v1](#holdings-v1) |
| `latest_metrics` | [v1](#latest_metrics-v1) |
| `market_facts` | [v1](#market_facts-v1) |
| `metric_history` | [v1](#metric_history-v1) |
| `sec_facts` | [v1](#sec_facts-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

See [Metrics and units](#metrics-and-units) for definitions.

#### `composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Ticker. |
| `breakdown` | string | No | `sector`, `maturity`, `credit_quality`, `geography`, `asset_class`. Default `sector` | Breakdown. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `lines` | Portfolio positions or allocation buckets, depending on the operation. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].breakdown` | Dimension used to group the allocation, such as sector or geography. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `lines[].weight` | Share of the stated weight basis, as a fraction. Derivative holdings use their market value for market-value weights. |
| `lines[].weight_basis` | Denominator used for the allocation, such as market value or net assets. The basis may be unstated. |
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

#### `funds` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `series_ids` | array of strings or null | No | 1–100 items. Each item: `^S[0-9]{9}$` | Series ids. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |
| `actively_collected` | boolean or null | No | — | Actively collected. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `funds` | ETF profiles matching the requested tickers, series or sponsor. |
| `funds[].actively_collected` | Whether updates are collected for this share class. |
| `funds[].benchmark_name` | Market index used as the fund’s performance comparator. |
| `funds[].cik` | SEC Central Index Key. |
| `funds[].class_id` | SEC identifier for the individual share class. |
| `funds[].credit_rating_status` | Whether and how a credit rating is reported for the fund. |
| `funds[].fund_category` | Classification of the investment mandate or assets held. |
| `funds[].fund_name` | Name under which the fund appears in the records. |
| `funds[].inception_date` | Day on which the fund or class began operations. |
| `funds[].note` | Explanation accompanying a null or qualified sponsor observation. |
| `funds[].note.field` | Field key selected by the request or represented by the record. |
| `funds[].note.text` | Optional sponsor-supplied explanation of the qualification. |
| `funds[].reference` | Public citation link when available. |
| `funds[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `funds[].sponsor` | Organization that offers the fund. |
| `funds[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Ticker. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `lines` | Portfolio positions or allocation buckets, depending on the operation. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].asset_class` | Investment type of the holding, such as cash, equity, or debt. |
| `lines[].coupon_rate` | Stated interest rate on the debt position. |
| `lines[].currency` | Currency of the reported monetary amounts on the position. |
| `lines[].duration_years` | Reported interest-rate sensitivity of the position in years. |
| `lines[].exchange` | Trading venue of the reported position. |
| `lines[].exposure_value` | Monetary size of the economic exposure reported for the position. |
| `lines[].exposure_weight` | Exposure as a fraction of net assets, independent of the allocation basis. A negative value indicates short exposure. |
| `lines[].holding_ticker` | Trading symbol of the instrument owned by the fund. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].location` | Country or other geographic exposure assigned to the position. |
| `lines[].market_value` | Amount at which the sponsor valued the position. |
| `lines[].maturity_date` | Final scheduled date for repayment of principal. |
| `lines[].name` | Name supplied for this record. |
| `lines[].par_value` | Face amount of the debt position held by the fund. |
| `lines[].price` | Quoted market amount per unit of the holding. |
| `lines[].quantity` | Number of units held, in the instrument’s native quantity convention. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sedol` | Stock Exchange Daily Official List code for the holding. |
| `lines[].sponsor_sector` | Industry group assigned by the fund sponsor. |
| `lines[].sponsor_security_id` | Sponsor’s identifier for the security when supplied. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `lines[].weight` | Share of the stated weight basis, as a fraction. Derivative holdings use their market value for market-value weights. |
| `lines[].weight_basis` | Denominator used for the allocation, such as market value or net assets. The basis may be unstated. |
| `lines[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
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

#### `latest_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Sponsor-reported date or the date when the fact was observed. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].note` | Explanation accompanying a null or qualified sponsor observation. |
| `metrics[].note.field` | Field key selected by the request or represented by the record. |
| `metrics[].note.text` | Optional sponsor-supplied explanation of the qualification. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `market_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–5 items. Each item: `dividend_indicated_yield`, `eqy_dvd_cash_net_next`, `eqy_dvd_ind_amt`, `eqy_dvd_yld_ind_net`, `eqy_raw_beta_6m` | Fields. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `facts` | Reported or derived ETF observations for the requested codes. |
| `facts[].close` | Closing trading price used as the denominator for the applicable calculation. |
| `facts[].ex_dividend_date` | Ex-date of the distribution the value reads. |
| `facts[].field` | Field key selected by the request or represented by the record. |
| `facts[].instrument_id` | The listing's composite FIGI. Null without one ETF listing. |
| `facts[].missing_inputs` | Published field keys that could not be supplied to the calculation. |
| `facts[].notes` | Explanatory text about the calculation or value. |
| `facts[].null_reason` | Machine-readable reason why a value is null. |
| `facts[].payments_per_year` | Number of regular distributions assumed in the annualized calculation. |
| `facts[].price_date` | The close the yield or beta divides by or ends on. |
| `facts[].reference` | Public citation link when available. |
| `facts[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `facts[].unit` | `pure` for yields and beta (fractions), `USD/shares` for amounts. |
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

#### `metric_history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Sponsor-reported date or the date when the fact was observed. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].note` | Explanation accompanying a null or qualified sponsor observation. |
| `metrics[].note.field` | Field key selected by the request or represented by the record. |
| `metrics[].note.text` | Optional sponsor-supplied explanation of the qualification. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `sec_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–30. Default `30` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–3 items. Each item: `fund_invest_advisor`, `fund_total_assets`, `fund_typ` | Fields. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `facts` | Reported or derived ETF observations for the requested codes. |
| `facts[].accession_number` | SEC accession number for the filing. |
| `facts[].amount` | Fund-level total assets in USD, distinct from net assets. |
| `facts[].as_of_date` | Date to which the reported fund observation applies. |
| `facts[].field` | Field key selected by the request or represented by the record. |
| `facts[].names` | Display names keyed by the requested fact codes. |
| `facts[].not_applicable_reason` | Explanation of why the calculation does not apply to the fund or observation. |
| `facts[].reference` | Public citation link when available. |
| `facts[].reg_cik` | SEC Central Index Key for the fund’s registrant. |
| `facts[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `facts[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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
| `composition` v1 | `lines[].breakdown` | `sector`, `maturity`, `credit_quality`, `geography`, `asset_class` |
| `composition` v1 | `lines[].weight_basis` | `market_value`, `net_assets`, `unstated` |
| `holdings` v1 | `lines[].weight_basis` | `market_value`, `net_assets`, `unstated` |
| `latest_metrics` v1 | `metrics[].date_basis` | `sponsor`, `observed` |
| `latest_metrics` v1 | `metrics[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |
| `market_facts` v1 | `facts[].field` | `dividend_indicated_yield`, `eqy_dvd_cash_net_next`, `eqy_dvd_ind_amt`, `eqy_dvd_yld_ind_net`, `eqy_raw_beta_6m` |
| `market_facts` v1 | `fields` | `dividend_indicated_yield`, `eqy_dvd_cash_net_next`, `eqy_dvd_ind_amt`, `eqy_dvd_yld_ind_net`, `eqy_raw_beta_6m` |
| `metric_history` v1 | `metrics[].date_basis` | `sponsor`, `observed` |
| `metric_history` v1 | `metrics[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |
| `sec_facts` v1 | `facts[].field` | `fund_invest_advisor`, `fund_total_assets`, `fund_typ` |
| `sec_facts` v1 | `fields` | `fund_invest_advisor`, `fund_total_assets`, `fund_typ` |

### Metrics and units

Applies to `latest_metrics` and `metric_history` v1.

| Metric | Meaning | Unit |
| --- | --- | --- |
| `avg_yield_to_maturity` | Portfolio average of the yields implied by bond prices and scheduled payments to maturity. | `fraction` |
| `beta_3y` | Sensitivity of fund returns to benchmark returns, estimated over three years. | `multiple` |
| `closing_price` | Price of one fund share at the end of the reported trading session. | `usd_per_share` |
| `direct_expense_ratio` | Fund-level operating costs relative to net assets, excluding indirect costs of acquired funds. | `fraction` |
| `distribution_per_share` | Cash paid to investors for each fund share for the reported distribution. | `usd_per_share` |
| `distribution_yield` | Fund distributions relative to its share price, using the sponsor’s published measure. | `fraction` |
| `effective_duration` | Estimated price sensitivity to a yield shift that allows cash flows to change, for instance because of prepayment options. | `years` |
| `gross_expense_ratio` | Operating expenses relative to fund assets before fee waivers and reimbursements. | `fraction` |
| `leverage_factor` | Multiple of the benchmark exposure targeted by a leveraged or inverse fund. | `multiple` |
| `market_price_total_return_10y` | Return including distributions, measured using traded share price over ten years. | `fraction` |
| `market_price_total_return_1y` | Return including distributions, measured using traded share price over one year. | `fraction` |
| `market_price_total_return_3y` | Return including distributions, measured using traded share price over three years. | `fraction` |
| `market_price_total_return_5y` | Return including distributions, measured using traded share price over five years. | `fraction` |
| `market_price_total_return_since_inception` | Return including distributions, measured using traded share price over the period since the fund launched. | `fraction` |
| `market_price_total_return_ytd` | Return including distributions, measured using traded share price over the year to date. | `fraction` |
| `median_bid_ask_spread` | Median quoted gap between buying and selling prices, expressed relative to the quote midpoint. | `fraction` |
| `nav` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. | `usd_per_share` |
| `nav_total_return_10y` | Return including distributions, measured using net asset value over ten years. | `fraction` |
| `nav_total_return_1y` | Return including distributions, measured using net asset value over one year. | `fraction` |
| `nav_total_return_3y` | Return including distributions, measured using net asset value over three years. | `fraction` |
| `nav_total_return_5y` | Return including distributions, measured using net asset value over five years. | `fraction` |
| `nav_total_return_since_inception` | Return including distributions, measured using net asset value over the period since the fund launched. | `fraction` |
| `nav_total_return_ytd` | Return including distributions, measured using net asset value over the year to date. | `fraction` |
| `net_assets` | Fund assets remaining after deducting liabilities. | `usd` |
| `net_expense_ratio` | Operating expenses relative to fund assets after applicable waivers and reimbursements. | `fraction` |
| `number_of_holdings` | Count of positions included in the fund’s portfolio snapshot. | `count` |
| `ounces_in_trust` | Quantity of metal held for the fund or trust, measured in ounces. | `troy_ounces` |
| `pb_ratio` | Portfolio valuation multiple comparing equity market prices with accounting book value. | `multiple` |
| `pe_ratio` | Portfolio valuation multiple comparing equity market prices with earnings. | `multiple` |
| `premium_discount` | Difference between the traded share price and net asset value per share, relative to net asset value. | `fraction` |
| `prospectus_total_expense_ratio` | Total annual fund operating costs relative to net assets as disclosed in the prospectus fee table. | `fraction` |
| `sec_yield_30d` | Standardized annualized net investment income based on the preceding 30 days. | `fraction` |
| `sec_yield_30d_unsubsidized` | Standardized annualized yield over 30 days before applying fee waivers and expense reimbursements. | `fraction` |
| `shares_outstanding` | Number of fund shares issued and held by investors as of the observation date. | `shares` |
| `standard_deviation_3y` | Dispersion of fund returns over the trailing three-year period. | `fraction` |
| `trailing_yield_12m` | Distributions over the prior 12 months relative to the applicable share value. | `fraction` |
| `wam_years` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. | `years` |

### Fact codes

| Field or metric | Meaning | Unit |
| --- | --- | --- |
| `dividend_indicated_yield` | Indicated annual distribution divided by the closing price. | `pure` |
| `eqy_dvd_cash_net_next` | Declared cash distribution per share for the earliest future ex-date known as of the cutoff. | `USD/shares` |
| `eqy_dvd_ind_amt` | Indicated annual distribution per share based on the latest regular payment and payment frequency. | `USD/shares` |
| `eqy_dvd_yld_ind_net` | Indicated annual distribution yield. Net and gross values are equal for this field. | `pure` |
| `eqy_raw_beta_6m` | Beta against SPY over 126 aligned daily close returns. | `pure` |
| `fund_invest_advisor` | Investment adviser names. | — |
| `fund_total_assets` | Fund-level total assets in USD. | `USD` |
| `fund_typ` | Fund-type labels reported on Form N-CEN. | — |

Form N-CEN fund types: `Exchange-Traded Fund`, `Exchange-Traded Managed Fund`, `Fund of Funds`, `Index Fund`, `Interval Fund`, `Inverse of a benchmark`, `Master-Feeder Fund`, `Money Market Fund`, `Target Date Fund`, `Underlying fund`.

## Lists that depend on current records

Observe fund and sponsor names in `funds` records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find the SGOV fund

```json
{"scope":"etf_funds","version":1,"request":{"type":"funds","tickers":["SGOV"],"page_size":5}}
```

Illustrative response excerpt.

```json
{
  "funds": [
    {
      "ticker": "SGOV",
      "fund_name": "iShares 0–3 Month Treasury Bond ETF"
    }
  ]
}
```
