# `etf_funds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

ETF profiles, holdings, metrics, and composition from fund sponsor disclosures, plus facts from SEC fund filings and market data.

Use [ETFs](etfs.md) for instrument identifiers or [funds](funds.md) for SEC fund-report records and prospectuses.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `composition` | [v1](#composition-v1) | Read portfolio weights by sector, geography, or another available breakdown. |
| `funds` | [v1](#funds-v1) | Find ETF profiles using `tickers`, SEC `series_ids`, or `sponsor`. |
| `holdings` | [v1](#holdings-v1) | Read the securities and weights in an ETF portfolio snapshot. |
| `latest_metrics` | [v1](#latest_metrics-v1) | Get the latest available observations for selected ETF metrics. |
| `market_facts` | [v1](#market_facts-v1) | Read calculated distribution facts and beta for `tickers` as of a cutoff. |
| `metric_history` | [v1](#metric_history-v1) | Get dated metric observations for an ETF over a requested interval. |
| `sec_facts` | [v1](#sec_facts-v1) | Read selected SEC-filed fund attributes for `tickers`. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The `instrument_id` in `market_facts` is the same composite FIGI returned by [ETF reference](etfs.md#reference-v1) for the same listing. It is null when the ticker does not resolve to exactly one ETF listing.

See [Metrics and units](#metrics-and-units) for definitions.

### `composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Trading symbol of the single ETF whose portfolio is requested. |
| `breakdown` | string | No | `sector`, `maturity`, `credit_quality`, `geography`, `asset_class`. Default `sector` | Choose how portfolio weights are grouped, such as by sector or country. |
| `as_of` | string or null | No | YYYY-MM-DD | Return the newest allocation snapshot on or before this date. Omit or pass null for the newest snapshot. |

**Returns**

| Field | Meaning |
| --- | --- |
| `lines` | Allocation buckets for the requested breakdown. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].breakdown` | Dimension used to group the allocation, such as sector or geography. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the ETF share class to which the row applies. |
| `lines[].weight` | Share of the stated weight basis, as a fraction. Derivative holdings use their market value for market-value weights. |
| `lines[].weight_basis` | Denominator used for the allocation, such as market value or net assets. The basis may be unstated. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `funds` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `series_ids` | array of strings or null | No | 1–100 items. Each item: `^S[0-9]{9}$` | SEC series identifiers that group share classes of the same fund. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Filter by the fund manager’s key as returned in fund profiles. |
| `actively_collected` | boolean or null | No | — | Filter by whether the share class is scheduled for data updates. |

**Returns**

| Field | Meaning |
| --- | --- |
| `funds` | ETF profiles matching the requested tickers, series or sponsor. |
| `funds[].actively_collected` | Whether the service is configured to collect updates for this share class. |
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
| `funds[].sponsor` | Normalized sponsor key usable in the `sponsor` request filter. |
| `funds[].ticker` | Trading symbol of the ETF share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `holdings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ticker` | string | Yes | — | Trading symbol of the single ETF whose portfolio is requested. |
| `as_of` | string or null | No | YYYY-MM-DD | Return the newest holdings snapshot on or before this date. Omit or pass null for the newest snapshot. |

**Returns**

| Field | Meaning |
| --- | --- |
| `lines` | Portfolio positions in the ETF snapshot. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].asset_class` | Investment type of the holding, such as cash, equity, or debt. |
| `lines[].coupon_rate` | Stated interest rate on the debt position, expressed as a decimal fraction. |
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
| `lines[].ticker` | Trading symbol of the ETF share class to which the row applies. |
| `lines[].weight` | Share of the stated weight basis, as a fraction. Derivative holdings use their market value for market-value weights. |
| `lines[].weight_basis` | Denominator used for the allocation, such as market value or net assets. The basis may be unstated. |
| `lines[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity, expressed as a fraction. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `latest_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Select from [Metrics and units](#metrics-and-units). Omit or pass null to request all listed metrics. |
| `as_of` | string or null | No | YYYY-MM-DD | Return the latest observation for each ticker and metric on or before this date. Omit or pass null for the latest available. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Sponsor-reported date or the date when the fact was observed. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].note` | Explanation accompanying a null or qualified sponsor observation. |
| `metrics[].note.field` | Field key selected by the request or represented by the record. |
| `metrics[].note.text` | Optional sponsor-supplied explanation of the qualification. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the ETF share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `market_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–5 items. Each item: `dividend_indicated_yield`, `eqy_dvd_cash_net_next`, `eqy_dvd_ind_amt`, `eqy_dvd_yld_ind_net`, `eqy_raw_beta_6m` | Select from [Market fact codes](#market-fact-codes). Omit or pass null to request all market fact keys. |
| `as_of` | string or null | No | YYYY-MM-DD | Calculate facts using information available through the end of this date in US Eastern time. Omit or pass null to use today there. |

**Returns**

| Field | Meaning |
| --- | --- |
| `facts` | Reported or derived ETF observations for the requested codes. |
| `facts[].close` | Closing trading price used as the denominator for the applicable calculation. |
| `facts[].ex_dividend_date` | Ex-date of the distribution the value reads. |
| `facts[].field` | Field key selected by the request or represented by the record. |
| `facts[].instrument_id` | Composite FIGI for the listing. Null when the ticker resolves to zero or multiple ETF listings. |
| `facts[].missing_inputs` | Published field keys that could not be supplied to the calculation. |
| `facts[].notes` | Explanatory text about the calculation or value. |
| `facts[].null_reason` | Machine-readable reason why a value is null. |
| `facts[].payments_per_year` | Number of regular distributions assumed in the annualized calculation. |
| `facts[].price_date` | Trading date of the closing price used in the distribution calculation or ending the beta window. |
| `facts[].reference` | Public citation link when available. |
| `facts[].ticker` | Trading symbol of the ETF share class to which the row applies. |
| `facts[].unit` | `pure` for yields and beta (fractions), `USD/shares` for amounts. |
| `facts[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `metric_history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–37 items. Each item: `nav`, `closing_price`, `net_assets`, `shares_outstanding`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `trailing_yield_12m`, `avg_yield_to_maturity`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `direct_expense_ratio`, `prospectus_total_expense_ratio`, `wam_years`, `nav_total_return_ytd`, `nav_total_return_1y`, `nav_total_return_3y`, `nav_total_return_5y`, `nav_total_return_10y`, `nav_total_return_since_inception`, `premium_discount`, `median_bid_ask_spread`, `distribution_yield`, `number_of_holdings`, `pe_ratio`, `pb_ratio`, `beta_3y`, `standard_deviation_3y`, `effective_duration`, `leverage_factor`, `market_price_total_return_ytd`, `market_price_total_return_1y`, `market_price_total_return_3y`, `market_price_total_return_5y`, `market_price_total_return_10y`, `market_price_total_return_since_inception`, `ounces_in_trust` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Sponsor-reported date or the date when the fact was observed. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].note` | Explanation accompanying a null or qualified sponsor observation. |
| `metrics[].note.field` | Field key selected by the request or represented by the record. |
| `metrics[].note.text` | Optional sponsor-supplied explanation of the qualification. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the ETF share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

### `sec_facts` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–30. Default `30` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `fields` | array of strings or null | No | 1–3 items. Each item: `fund_invest_advisor`, `fund_total_assets`, `fund_typ` | Select from [SEC fact codes](#sec-fact-codes). Omit or pass null to request all SEC fact keys. |
| `as_of` | string or null | No | YYYY-MM-DD | Use the latest qualifying fund filings on or before this date. Omit or pass null for the latest available. |

**Returns**

| Field | Meaning |
| --- | --- |
| `facts` | Reported or derived ETF observations for the requested codes. |
| `facts[].accession_number` | SEC accession number for the filing. |
| `facts[].amount` | USD total assets for `fund_total_assets`, distinct from net assets. Null for name-based facts. |
| `facts[].as_of_date` | Date to which the reported fund observation applies. |
| `facts[].field` | Fact code for this row. Match it to the code you requested. |
| `facts[].names` | Array of strings or null. Read this for `fund_invest_advisor` (adviser names) or `fund_typ` (fund-type labels). |
| `facts[].not_applicable_reason` | Explanation supplied when an adviser fact does not apply. |
| `facts[].reference` | Public citation link when available. |
| `facts[].reg_cik` | SEC Central Index Key for the fund’s registrant. |
| `facts[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `facts[].ticker` | Trading symbol of the ETF share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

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
| `ounces_in_trust` | Quantity of metal held for the fund or trust, measured in troy ounces. | `troy_ounces` |
| `pb_ratio` | Portfolio valuation multiple comparing equity market prices with accounting book value. | `multiple` |
| `pe_ratio` | Portfolio valuation multiple comparing equity market prices with earnings. | `multiple` |
| `premium_discount` | Difference between the traded share price and net asset value per share, relative to net asset value. | `fraction` |
| `prospectus_total_expense_ratio` | Total annual fund operating costs relative to net assets as disclosed in the prospectus fee table. | `fraction` |
| `sec_yield_30d` | Standardized annualized yield from net investment income over the preceding 30 days. | `fraction` |
| `sec_yield_30d_unsubsidized` | Standardized annualized yield over 30 days before applying fee waivers and expense reimbursements. | `fraction` |
| `shares_outstanding` | Number of fund shares issued and held by investors as of the observation date. | `shares` |
| `standard_deviation_3y` | Dispersion of fund returns over the trailing three-year period. | `fraction` |
| `trailing_yield_12m` | Distributions over the prior 12 months relative to the applicable share value. | `fraction` |
| `wam_years` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. | `years` |

Unit strings match each operation’s response. A `fraction` or `pure` yield or return of 0.05 represents 5%. Total return observations follow the fund’s published convention.

### Fact codes

Applies to `market_facts` and `sec_facts` v1.

#### Market fact codes

| Field | Operation | Meaning | Unit |
| --- | --- | --- | --- |
| `dividend_indicated_yield` | `market_facts` | Indicated annual distribution divided by the closing price. This is the same calculation and value as `eqy_dvd_yld_ind_net` in ETF market facts. | `pure` |
| `eqy_dvd_cash_net_next` | `market_facts` | Declared cash distribution per share for the earliest future ex-date known as of the cutoff. | `USD/shares` |
| `eqy_dvd_ind_amt` | `market_facts` | Indicated annual distribution per share based on the latest regular payment and payment frequency. | `USD/shares` |
| `eqy_dvd_yld_ind_net` | `market_facts` | Indicated annual distribution yield under the net convention. ETF market facts apply no net adjustment, so this equals `dividend_indicated_yield`. | `pure` |
| `eqy_raw_beta_6m` | `market_facts` | Beta against SPY over 126 aligned daily close returns. | `pure` |

#### SEC fact codes

| Field | Operation | Meaning | Unit |
| --- | --- | --- | --- |
| `fund_invest_advisor` | `sec_facts` | Investment adviser names. | — |
| `fund_total_assets` | `sec_facts` | Fund-level total assets in USD. | `USD` |
| `fund_typ` | `sec_facts` | Fund-type labels reported on Form N-CEN. | — |

Form N-CEN fund types in `fund_typ` are `Exchange-Traded Fund`, `Exchange-Traded Managed Fund`, `Fund of Funds`, `Index Fund`, `Interval Fund`, `Inverse of a benchmark`, `Master-Feeder Fund`, `Money Market Fund`, `Target Date Fund`, `Underlying fund`.

## Lists that depend on current records

Observe fund and sponsor names in `funds` records.

## Worked examples

Serialize the example body as the `request_json` string for `clifton_search`.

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
