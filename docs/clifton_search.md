# `clifton_search`

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

## Contents

- [Public scope catalog](#public-scope-catalog)
- [Choosing a scope](#choosing-a-scope)
- [Company financials](#company-financials)
- [Metric index](#metric-index)
- [How to call it](#how-to-call-it)
- [Worked examples](#worked-examples)
- [Reading results and errors](#reading-results-and-errors)

## Public scope catalog

| Scope | Data it holds | Typical questions | Operations | Reference |
| --- | --- | --- | --- | --- |
| `bankruptcy` | US business Chapter 11 and Chapter 7 cases, docket entries, available documents, case events, court filing listings, and links across cases and to SEC filers. | Which businesses filed Chapter 11? Which docket entries and documents are available? | `case_events` · Find selected milestones in bankruptcy cases.<br>`case_links` · Look up relationships between bankruptcy cases.<br>`cases` · Find bankruptcy cases by `docket_ids`, debtor name, or SEC filer `ciks`. Use `court_ids`, `filed_from`, and `filed_to` to search by court and filing date.<br>`court_filings` · List court filing records and document availability for the supplied `docket_ids`.<br>`docket_entries` · Read the docket descriptions and dates of filings in a case.<br>`documents` · Locate documents and available PDFs for bankruptcy dockets.<br>`issuer_links` · Connect bankruptcy cases to SEC issuers. | [Scope reference](search/bankruptcy.md) |
| `bonds` | Bond instruments, reference data, and call schedules, plus exchange-listed notes with issuers, parties, documents, and announcements. | What are the terms of a bond? Which notes, notices, or documents does an exchange list? | `announcements` · Find notices and other announcements from a bond exchange.<br>`call_schedule` · Read corporate bond redemption dates, prices, and types for the supplied `isins`.<br>`documents` · Find exchange documents by `document_ids` or by `linked_kind` and `linked_ids`.<br>`instruments` · List tracked instruments in a `cohort` with their instrument IDs.<br>`issuers` · Find issuers listed by a bond exchange.<br>`links` · Follow relationships between exchange documents, announcements, and listings.<br>`parties` · Find parties associated with exchange-listed securities.<br>`reference` · Look up coupon, maturity, and other bond terms using `tickers` or an `issuer` name.<br>`securities` · Find exchange listings using exchange-assigned `security_ids` or the security name. | [Scope reference](search/bonds.md) |
| `branding` | Company logos and brand colors by Clifton entity ID. | What logo and colors should I use for this entity? | `logos` · Get logo variants and brand colors for Clifton `entity_ids`. | [Scope reference](search/branding.md) |
| `companies` | Company identities and listings, including tickers by SEC CIK and listed-market reference data. | What tickers and listings belong to this SEC filer? | `companies` · Get company directory records with issuer identifiers, names, and tickers.<br>`listings` · Find listing records and exchange details using `tickers` or `isins`.<br>`tickers` · Map SEC `ciks` to ticker symbols using the selected directory `source`.<br>`universe` · List securities filtered by `types` or `active` status. Returns ticker, name, security type, CIK, primary exchange and active status. | [Scope reference](search/companies.md) |
| `company-fundamentals` | Released fiscal balance-sheet figures and price-dated snapshots for market capitalization and price-to-book, plus 8-K dividend, split, and debt issuance events. | What were this issuer’s reported assets? When did it announce a dividend? | `catalog` · List financial fields, units, and fiscal periods available to your account.<br>`events` · Find dividends, splits, and debt issuance disclosed in SEC filings.<br>`values` · Read released filing figures or price-dated snapshots using `tickers` or SEC `ciks`. | [Scope reference](search/company-fundamentals.md) |
| `company-fundamentals-derived` | Company financial metrics calculated at request time, with methodology footnotes. | What was this company’s full-year gross margin or end-of-day P/E? | `catalog` · List the fields, units, periods, and methodology available to your account.<br>`values` · Calculate metrics for companies identified by ticker or SEC CIK. | [Scope reference](search/company-fundamentals-derived.md) |
| `corp-bonds` | Corporate bond instruments, reference records, and call schedules. | What are the terms and call dates of this company’s bonds? | `call_schedule` · Read corporate bond redemption dates, prices, and types for the supplied `isins`.<br>`instruments` · List tracked instruments in a `cohort` with their instrument IDs.<br>`reference` · Look up coupon, maturity, and other bond terms using `tickers` or an `issuer` name. | [Scope reference](search/corp-bonds.md) |
| `earnings_metrics` | Issuer-reported adjusted margins from earnings disclosures. | What adjusted operating or gross margin did the issuer report? | `adjusted_margins` · Read issuer-reported adjusted margins, with optional fiscal period date bounds. | [Scope reference](search/earnings_metrics.md) |
| `economic` | Economic datasets, series, geographies, observations, and revision histories from sources including FRED, BLS, BEA, Census, Treasury, and the World Bank. | What is the latest series observation? How was it revised? | `datasets` · List datasets and their published identifiers.<br>`geographies` · Find the areas covered by the economic datasets.<br>`history_observations` · Sample a date range of reported values for a series and geography.<br>`history_observations_metadata` · Check coverage for observation history before requesting values.<br>`history_revisions` · Trace revisions over time for an exact observation period.<br>`history_revisions_metadata` · Check coverage for revisions to an exact observation period.<br>`observations` · Get current, historical, or revised values using `series_keys` and other filters.<br>`series` · Find economic series by `dataset_ids`, keyword `search`, or `series_keys`. | [Scope reference](search/economic.md) |
| `entities` | Public identities and identifier bindings for companies, funds, issuers, economic series, and other entities. | Which entity matches this name, ticker, domain, or other identifier? | `lookup` · Resolve name `query` text, `domains`, or `identifiers` to structured Clifton entity records. | [Scope reference](search/entities.md) |
| `equities` | Equity instruments and reference data, including listing identifiers. | What are the instrument IDs and listing attributes for this equity? | `instruments` · List tracked instruments in a `cohort` with their instrument IDs.<br>`reference` · Look up listing attributes using trading `symbols`, composite FIGIs in `instrument_ids`, or the listing name. | [Scope reference](search/equities.md) |
| `etf_funds` | ETF profiles, holdings, metrics, and composition from fund sponsor disclosures, plus facts from SEC fund filings and market data. | What are this ETF’s holdings, expenses, or indicated distribution yield? | `composition` · Read portfolio weights by sector, geography, or another available breakdown.<br>`funds` · Find ETF profiles using `tickers`, SEC `series_ids`, or `sponsor`.<br>`holdings` · Read the securities and weights in an ETF portfolio snapshot.<br>`latest_metrics` · Get the latest available observations for selected ETF metrics.<br>`market_facts` · Read calculated distribution facts and beta for `tickers` as of a cutoff.<br>`metric_history` · Get dated metric observations for an ETF over a requested interval.<br>`sec_facts` · Read selected SEC-filed fund attributes for `tickers`. | [Scope reference](search/etf_funds.md) |
| `etfs` | ETF instrument identifiers and reference data. | What are the instrument IDs and listing attributes for this ETF? | `instruments` · List tracked instruments in a `cohort` with their instrument IDs.<br>`reference` · Look up listing attributes using trading `symbols`, composite FIGIs in `instrument_ids`, or the listing name. | [Scope reference](search/etfs.md) |
| `events` | Earnings release dates and call times. | When is the issuer’s earnings release or call? | `earnings` · Find earnings release dates and call times. Use v2 for exchange and issuer CIK. | [Scope reference](search/events.md) |
| `funds` | SEC fund profiles, screening, reports, metrics, holdings, holders, service providers, portfolio exposure, and prospectuses. | What does the fund report about its holdings, providers, or strategy? | `exposure` · Aggregate reported holdings in selected issuers or repo dealers across funds.<br>`holders` · Find funds holding a given security in their SEC reports.<br>`holdings` · Read a fund’s reported portfolio holdings at a reporting date.<br>`metrics` · Read dated figures from SEC fund reports.<br>`profile` · Get each selected fund’s latest Form N-CEN profile.<br>`prospectus` · Get published fund prospectus records and filing details.<br>`providers` · Find firms serving funds and the roles they perform.<br>`reports` · List fund portfolio reports from Forms N-PORT and N-MFP3.<br>`screen` · Find fund profiles using reported `fund_types`, operating characteristics, or `min_avg_net_assets`. | [Scope reference](search/funds.md) |
| `insiders` | Disclosed insider trades, activity, positions, and planned sales from Forms 4 and 144. | What transactions, positions, or planned sales did insiders disclose? | `activity` · Summarize reported insider buying and selling by issuer.<br>`planned_sales` · Find notices of intended securities sales filed on Form 144.<br>`positions` · Read ownership balances reported by insiders after transactions.<br>`trades` · Read individual transactions disclosed by insiders on Form 4. | [Scope reference](search/insiders.md) |
| `muni` | Municipal bond documents, securities, prices, and spreads. | What disclosures, terms, prices, or spreads are available for these municipal bonds? | `documents` · Find official statements and other public municipal disclosures.<br>`history_prices` · Read sampled municipal price and spread history for selected bonds.<br>`history_prices_metadata` · Check available history dates for selected municipal bonds.<br>`prices` · Read municipal price, yield, and spread observations.<br>`securities` · Read municipal issuer, coupon, tax, and maturity terms.<br>`spread_changes` · Compare municipal bond spreads between two observation dates. | [Scope reference](search/muni.md) |
| `mutual_funds` | Money market and ultra-short bond mutual fund share classes, with ratings, composition, net asset value (NAV), yields, and expenses. | What are the yields, NAV, ratings, or holdings breakdown for a fund share class? | `composition` · Read portfolio breakdowns for a share class. Use v2 for filing-based rows as well.<br>`history_composition` · Sample dated portfolio breakdowns. Use v2 to include filing-based series.<br>`history_composition_metadata` · Check portfolio breakdown coverage. Use v2 to check filing-based series.<br>`history_metrics` · Sample dated metric observations. Use v2 for the filing date basis and distribution date types on returned rows.<br>`history_metrics_metadata` · Check metric coverage. Use v2 to include the filing basis in `date_bases`.<br>`history_ratings` · Track how a fund share class’s ratings changed over time.<br>`history_ratings_metadata` · Check coverage for the selected share class ratings.<br>`latest_metrics` · Read the latest fund metrics. V2 rows can use the filing date basis and identify distribution date types.<br>`metric_history` · Read dated fund metric rows directly. V2 rows can use the filing date basis and identify distribution date types.<br>`ratings` · Get current ratings assigned to selected fund share classes.<br>`share_classes` · Find share classes by `tickers` or `sponsor`. Use v2 for update status and its filter. | [Scope reference](search/mutual_funds.md) |
| `ownership` | Beneficial ownership holders, holdings, and history disclosed in Schedules 13D and 13G. | Who reported a stake in this issuer and how has it changed? | `history` · Follow reported stakes in selected issuers over time using `issuer_ciks`, optionally narrowed by `filer_ciks`.<br>`holders` · Find beneficial owners who report stakes in the selected issuers.<br>`holdings` · Find the most recently reported stakes of selected beneficial-ownership filers. | [Scope reference](search/ownership.md) |
| `sec` | SEC filing metadata such as accession numbers, filing dates, and primary documents. | When did the issuer file its 10-K, and what is the primary document? | `filings` · Find SEC filings with filing dates, accession numbers, and public document links. | [Scope reference](search/sec.md) |
| `stocks` | US-listed stock instruments and reference records, plus screens by the latest closing price, company identifiers and tickers, and sector and industry classifications. | Which US-listed companies meet price or classification criteria? | `instruments` · List tracked instruments in a `cohort` with their instrument IDs.<br>`reference` · Look up listing attributes using trading `symbols`, composite FIGIs in `instrument_ids`, or the listing name.<br>`scan` · Screen US-listed companies with `filter_by` or return `data_fields` for specified `tickers`.<br>`scan_field_values` · List observed labels for a released classification `field`.<br>`scan_fields` · List scan field definitions with their output, filter, and sort capabilities. Some listed definitions can be unavailable for the latest session; the stocks reference lists the fields you can use. | [Scope reference](search/stocks.md) |
| `treasury` | US Treasury prices, pricing dates, analytics, and the inputs used to calculate them. | What was the Treasury’s closing price, yield, or duration? | `analytics` · Read calculated Treasury yields, duration, and related price measures.<br>`analytics_dates` · Find dates for which Treasury calculations are available.<br>`analytics_inputs` · Read the price and security terms used as inputs to Treasury calculations.<br>`history_analytics` · Sample history of calculated Treasury yields, duration, and price measures.<br>`history_analytics_metadata` · Check coverage dates for selected Treasury analytics series.<br>`history_prices` · Sample dated Treasury prices. Use v2 to include analytics alongside prices.<br>`history_prices_metadata` · Check historical price coverage. Choose v2 for price histories that include analytics.<br>`prices` · Read Treasury price observations. Use v2 for calculated measures and analytics filters. | [Scope reference](search/treasury.md) |

**Scope aliases**

- `muni-bonds` is an alias for `muni`.
- `treasury-bonds` is an alias for `treasury`.
- `mutual-funds` is an alias for `mutual_funds`.

## Choosing a scope

Use `clifton_search` for specific financial figures and structured records. It can return released fiscal balance-sheet figures, price-dated snapshots, SEC filing lists, fund holdings, bond terms, economic observations, earnings dates, and identifiers such as CIKs. The `branding` scope returns company logos and brand colors. The `ownership` scope covers Schedule 13D/13G beneficial ownership, and `insiders` covers insider activity from Forms 4 and 144. It also screens US-listed stocks using the latest closing price, company identifiers and tickers, and sector and industry classifications. Search covers published fund performance and daily fund values. Its stock data does not include intraday prices or price and return histories. News, earnings call transcripts, analyst ratings and targets, short interest, and account details are outside its coverage.

**If `clifton_search` does not return the data you need and it could appear in SEC filing or other document text, try [`clifton_retrieve`](clifton_retrieve.md) before concluding Clifton lacks it.** Retrieve can find the filing passage that gives a figure context or explains a change.

| I need | Scope |
| --- | --- |
| Company directory rows, tickers by CIK, or exchange listings | [Companies](search/companies.md) |
| To resolve a name or identifier to a Clifton entity | [Entities](search/entities.md) |
| Equity security records with instrument IDs and exchange attributes | [Equities](search/equities.md) |
| To screen US-listed companies by closing price or classification name | [Stocks](search/stocks.md) |
| Bond reference terms across cohorts, or exchange-listed notes with their documents and announcements | [Bonds](search/bonds.md) |
| Corporate bond instruments, terms, and call schedules | [Corporate bonds](search/corp-bonds.md) |
| US Treasury prices, yields, and price-derived analytics | [Treasury](search/treasury.md) |
| Municipal disclosures, security terms, and market spreads | [Municipal bonds](search/muni.md) |
| ETF instrument identifiers and listing attributes | [ETFs](search/etfs.md) |
| ETF NAV, expenses, composition, and holdings by ticker | [ETF funds](search/etf_funds.md) |
| SEC-filed fund reports, holdings, advisers, prospectuses, and exposure | [Funds](search/funds.md) |
| Money market or ultra-short bond mutual fund share classes, yields, and ratings | [Mutual funds](search/mutual_funds.md) |
| SEC filing dates, accession numbers, and document links | [SEC filing index](search/sec.md) |
| Released fiscal balance-sheet figures and price-dated snapshots for market capitalization and price-to-book | [Company fundamentals](search/company-fundamentals.md) |
| Calculated company metrics with methodology footnotes | [Derived company fundamentals](search/company-fundamentals-derived.md) |
| Adjusted margins reported in earnings materials | [Earnings metrics](search/earnings_metrics.md) |
| Passages from the filing itself | [Retrieve](clifton_retrieve.md#edgar) |
| Insider trades, positions, or planned sales reported on Forms 4 and 144 | [Insiders](search/insiders.md) |
| Beneficial ownership stakes from Schedules 13D and 13G | [Ownership](search/ownership.md) |
| Published economic indicators and revisions | [Economic data](search/economic.md) |
| Bankruptcy cases, docket entries, and court documents | [Bankruptcy](search/bankruptcy.md) |
| Company logos and brand colors | [Branding](search/branding.md) |
| Earnings release dates and related call times | [Earnings events](search/events.md) |
| Announced dividends, splits, or debt issuance | [Company fundamentals](search/company-fundamentals.md) with the `events` operation |

## Company financials

As of 2026-12-21, every organization gets these 10 released fields. The window for fiscal period ends and snapshot price dates is **2025-12-15 through 2026-12-14, inclusive**.

- Fiscal figures in `company-fundamentals/values`: `total_assets`, `total_current_assets`, `total_current_liabilities`, `cash_and_cash_equivalents`, `stockholders_equity`.
- Price-dated snapshots in `company-fundamentals/values`: `market_cap`, `pb_ratio`.
- Current names in stock scans: `industry_group_name`, `industry_name`, `sector_name`. Under this release, both fundamentals `catalog` and `values` return 422 when asked for these names.

Only accounts with full fundamentals access can use the broader catalog of 335 reported measures, plus calculated ratios. The reported measures cover balance sheet (64), banks (9), cash flow (69), cover page and identity (19), debt detail (28), equity changes and comprehensive income (22), income statement (88), insurers (6), REITs (5), segments (5), shares, dividends and leases (20). The release can change. Call [`catalog`](search/company-fundamentals.md#catalog-v1) to see the financial fields and fiscal periods for your account.

A period listed by `catalog` is available to request for that field. Filing availability varies by company and cutoff. Call `values` for the company and period and check `null_reason` on any null result. For example, `not_reported` means the figure could not be found in the filings through the cutoff. For filing dates, use SEC filing search.

Under this release, an explicit `as_of` outside the window returns 422 for fiscal figures and price snapshots. Omit it or use a date from 2025-12-15 through 2026-12-14, inclusive.

## Metric index

This index covers fixed metric and fact keys, including the released stock classification names. The linked scope pages list every returned field. The [company fundamentals reference](search/company-fundamentals.md#what-it-covers) also describes the broader catalog by category.

The fundamentals catalog uses `currency` for currency-denominated fields. `values` reports the unit for the returned figure, such as `USD`.

A fraction or decimal ratio of 0.04 represents 4% for a yield. Percentage-point values use 4 for 4%. For seven-day net yield, `mutual_funds/latest_metrics` reports `sec_yield_7d` in fractions, and `funds/metrics` reports `seven_day_net_yield_pct` in percentage points.

Company fundamentals price-to-book divides company market capitalization by parent stockholders’ equity. ETF price-to-book describes the fund’s underlying holdings.

| Metric or fact key | Scope and operations | Unit | Meaning and availability |
| --- | --- | --- | --- |
| `accrued_interest_per_100` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `per_100_face` | Coupon interest accrued through settlement per 100 units of face value. |
| `avg_yield_to_maturity` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Portfolio average of the yields implied by bond prices and scheduled payments to maturity. |
| `beta_3y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `multiple` | Sensitivity of fund returns to benchmark returns, estimated over three years. |
| `brokerage_commissions_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Amount the fund paid to brokers to execute trades. |
| `cash_and_cash_equivalents` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Cash balances and highly liquid short-term investments readily convertible to cash. |
| `close` | [`stocks`](search/stocks.md) · `scan` | `USD` | Closing price per share. Can be null even for the latest completed session. |
| `closing_price` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `usd_per_share` | Price of one fund share at the end of the reported trading session. |
| `convexity` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | — | Curvature of the price response to a change in yield. |
| `coupon` | [`treasury`](search/treasury.md) · `analytics_inputs v1`, `history_prices v1`, `history_prices v2`, `prices v1`, `prices v2` | `annual_percentage_points` | Annual interest rate stated in the security terms. |
| `current_yield` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `annual_percentage_points` | Annual coupon income relative to the current price. |
| `daily_avg_net_assets_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Mean of the fund’s daily assets minus liabilities over the reported period. |
| `daily_dividend_factor` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `usd_per_share_per_day` | Cash income attributable to one share for a single day. |
| `daily_liquid_assets_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Percentage of assets meeting the money market fund’s daily liquidity criteria. |
| `daily_liquid_assets_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Dollar amount of assets meeting the money market fund’s daily liquidity criteria. |
| `days_to_maturity` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `days` | Days until the remaining principal is due. |
| `direct_expense_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Fund-level operating costs relative to net assets, excluding indirect costs of acquired funds. |
| `dirty_price_per_100` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `per_100_face` | Quoted price plus accrued interest per 100 units of face value. |
| `distribution_per_share` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `usd_per_share` | Cash paid to investors for each fund share for the reported distribution. |
| `distribution_per_share` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `usd_per_share` | Cash paid to investors for each fund share for the reported distribution. |
| `distribution_yield` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Fund distributions relative to its share price, using the sponsor’s published measure. |
| `dividend_indicated_yield` | [`etf_funds`](search/etf_funds.md) · `market_facts` | `pure` | Indicated annual distribution divided by the closing price. This is the same calculation and value as `eqy_dvd_yld_ind_net` in ETF market facts. |
| `dv01_per_100_face` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `per_100_face` | Estimated price change per 100 units of face value for a one-basis-point move in yield. |
| `effective_duration` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `years` | Estimated price sensitivity to a yield shift that allows cash flows to change, for instance because of prepayment options. |
| `eqy_dvd_cash_net_next` | [`etf_funds`](search/etf_funds.md) · `market_facts` | `USD/shares` | Declared cash distribution per share for the earliest future ex-date known as of the cutoff. |
| `eqy_dvd_ind_amt` | [`etf_funds`](search/etf_funds.md) · `market_facts` | `USD/shares` | Indicated annual distribution per share based on the latest regular payment and payment frequency. |
| `eqy_dvd_yld_ind_net` | [`etf_funds`](search/etf_funds.md) · `market_facts` | `pure` | Indicated annual distribution yield under the net convention. ETF market facts apply no net adjustment, so this equals `dividend_indicated_yield`. |
| `eqy_raw_beta_6m` | [`etf_funds`](search/etf_funds.md) · `market_facts` | `pure` | Beta against SPY over 126 aligned daily close returns. |
| `fund_invest_advisor` | [`etf_funds`](search/etf_funds.md) · `sec_facts` | — | Investment adviser names. |
| `fund_total_assets` | [`etf_funds`](search/etf_funds.md) · `sec_facts` | `USD` | Fund-level total assets in USD. |
| `fund_typ` | [`etf_funds`](search/etf_funds.md) · `sec_facts` | — | Fund-type labels reported on Form N-CEN. |
| `g_spread` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `basis_points` | Difference between the bond’s yield and the government benchmark yield. |
| `gross_expense_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Operating expenses relative to fund assets before fee waivers and reimbursements. |
| `gross_expense_ratio` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Operating expenses relative to fund assets before fee waivers and reimbursements. |
| `gross_margin_adjusted` | [`earnings_metrics`](search/earnings_metrics.md) · `adjusted_margins` | `ratio` | Issuer-reported adjusted gross margin. |
| `gross_redemptions_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Gross daily share redemptions reported on Form N-MFP3, in US dollars. |
| `gross_subscriptions_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Gross daily share subscriptions reported on Form N-MFP3, in US dollars. |
| `i_spread` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `basis_points` | Difference between the bond’s yield and the interpolated swap yield at the same maturity. |
| `industry_group_name` | [`stocks`](search/stocks.md) · `scan`, `scan_field_values` | — | Group of related industries within the sector. Returned as a text label. |
| `industry_name` | [`stocks`](search/stocks.md) · `scan`, `scan_field_values` | — | Industry classification within the group. Returned as a text label. |
| `is_adj_operating_margin` | [`earnings_metrics`](search/earnings_metrics.md) · `adjusted_margins` | `ratio` | Issuer-reported adjusted operating margin. |
| `leverage_factor` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `multiple` | Multiple of the benchmark exposure targeted by a leveraged or inverse fund. |
| `macaulay_duration` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `years` | Average time to receive payments, weighted by their present value. |
| `management_fee_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Adviser compensation expressed as a percentage of the fund’s asset base. |
| `market_cap` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Market value of the company’s outstanding shares. |
| `market_price_per_share` | [`funds`](search/funds.md) · `metrics` | `usd_per_share` | Price of one fund share at the end of the reported trading session. |
| `market_price_total_return_10y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over ten years. |
| `market_price_total_return_1y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over one year. |
| `market_price_total_return_3y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over three years. |
| `market_price_total_return_5y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over five years. |
| `market_price_total_return_since_inception` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over the period since the fund launched. |
| `market_price_total_return_ytd` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using traded share price over the year to date. |
| `median_bid_ask_spread` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Median quoted gap between buying and selling prices, expressed relative to the quote midpoint. |
| `modified_duration` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `years` | Approximate percentage price sensitivity to a change in yield. |
| `monthly_avg_net_assets_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Mean of the fund’s net asset observations over the reported month. |
| `nav_per_share` | [`funds`](search/funds.md) · `metrics` | `usd_per_share` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. |
| `nav_total_return_10y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over ten years. |
| `nav_total_return_1y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over one year. |
| `nav_total_return_3y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over three years. |
| `nav_total_return_5y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over five years. |
| `nav_total_return_since_inception` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over the period since the fund launched. |
| `nav_total_return_ytd` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Return including distributions, measured using net asset value over the year to date. |
| `nav` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `usd_per_share` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. |
| `nav` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `usd_per_share` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. |
| `net_assets_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Fund assets remaining after deducting liabilities. |
| `net_assets` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `usd` | Fund assets remaining after deducting liabilities. |
| `net_assets` | [`funds`](search/funds.md) · `reports` | `USD` | Fund assets remaining after deducting liabilities. |
| `net_assets` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `usd` | Fund assets remaining after deducting liabilities. |
| `net_expense_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Operating expenses relative to fund assets after applicable waivers and reimbursements. |
| `net_expense_ratio` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Operating expenses relative to fund assets after applicable waivers and reimbursements. |
| `net_operating_expenses_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Operating expenses relative to fund assets after applicable waivers and reimbursements. |
| `number_of_holdings` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `count` | Count of positions included in the fund’s portfolio snapshot. |
| `oas` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `basis_points` | Option-adjusted spread over a benchmark curve after accounting for embedded options such as calls. |
| `ounces_in_trust` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `troy_ounces` | Quantity of metal held for the fund or trust, measured in troy ounces. |
| `pb_ratio` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `pure` | Market capitalization divided by parent stockholders’ equity. |
| `pb_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `multiple` | Portfolio valuation multiple comparing equity market prices with accounting book value. |
| `pe_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `multiple` | Portfolio valuation multiple comparing equity market prices with earnings. |
| `premium_discount` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Difference between the traded share price and net asset value per share, relative to net asset value. |
| `price_buy` | [`treasury`](search/treasury.md) · `analytics_inputs v1`, `history_prices v1`, `history_prices v2`, `prices v1`, `prices v2` | `per_100_face` | Treasury buy-side quote per 100 units of face value. |
| `price_change_pct` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `percent` | Percentage change from an earlier price, by lookback window. |
| `price_change` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `per_100_face` | Change from an earlier price per 100 units of face value, by lookback window. |
| `price_close` | [`treasury`](search/treasury.md) · `analytics_inputs v1`, `history_prices v1`, `history_prices v2`, `prices v1`, `prices v2` | `per_100_face` | End-of-day quote per 100 units of face value. |
| `price_midday` | [`treasury`](search/treasury.md) · `analytics_inputs v1`, `history_prices v1`, `history_prices v2`, `prices v1`, `prices v2` | `per_100_face` | Midday quote per 100 units of face value. |
| `price` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `per_100_face` | Observed municipal bond quote per 100 units of face value. |
| `principal_transactions_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Amount of trades in which a dealer acted as counterparty for its own account. |
| `prospectus_total_expense_ratio` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Total annual fund operating costs relative to net assets as disclosed in the prospectus fee table. |
| `realized_gain_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Net gains or losses recognized on positions closed during the reporting period. |
| `redemptions_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Monthly share redemptions reported on Form N-PORT, in US dollars. |
| `reinvestments_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Cash distributions used to acquire additional shares during the period. |
| `sales_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Monthly share sales reported on Form N-PORT, in US dollars. |
| `sec_yield_30d_effective` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Compounded annualized yield based on the disclosed 30-day income period. |
| `sec_yield_30d_unsubsidized` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Standardized 30-day SEC yield calculated before fee waivers and expense reimbursements. |
| `sec_yield_30d_unsubsidized` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Standardized 30-day SEC yield calculated before fee waivers and expense reimbursements. |
| `sec_yield_30d` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Standardized SEC yield that annualizes net investment income over the preceding 30 days. |
| `sec_yield_30d` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Standardized SEC yield that annualizes net investment income over the preceding 30 days. |
| `sec_yield_7d_effective` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Seven-day net investment income expressed as a compounded annual rate. |
| `sec_yield_7d_unsubsidized` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Annualized seven-day yield before applying fee waivers and expense reimbursements. |
| `sec_yield_7d` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Annualized investment income over seven days after expenses, using the disclosed fund yield. |
| `sector_name` | [`stocks`](search/stocks.md) · `scan`, `scan_field_values` | — | Broadest industry classification assigned to the company. Returned as a text label. |
| `securities_lending_income_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Amount earned from temporarily lending portfolio securities. |
| `seven_day_gross_yield_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Annualized income over seven days before fund operating expenses. |
| `seven_day_net_yield_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Annualized investment income over seven days after expenses, using the disclosed fund yield. |
| `shadow_nav` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `usd_per_share` | Market-based assets minus liabilities per share, used to compare with a stable dealing price. |
| `shares_outstanding` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `shares` | Number of fund shares issued and held by investors as of the observation date. |
| `shares_outstanding` | [`funds`](search/funds.md) · `metrics` | `shares` | Number of fund shares issued and held by investors as of the observation date. |
| `shares_outstanding` | [`funds`](search/funds.md) · `reports` | `shares` | Number of fund shares issued and held by investors as of the observation date. |
| `standard_deviation_3y` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Dispersion of fund returns over the trailing three-year period. |
| `stockholders_equity` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Net assets attributable to shareholders of the parent company. |
| `total_assets` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Carrying value of all recognized resources at period end. |
| `total_assets` | [`funds`](search/funds.md) · `reports` | `USD` | Value of the fund’s reported assets before subtracting liabilities. |
| `total_current_assets` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Assets expected to turn into cash or be used within a year or the operating cycle. |
| `total_current_liabilities` | [`company-fundamentals`](search/company-fundamentals.md) · `values` | `currency` | Obligations due within a year or the operating cycle. |
| `total_return_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Change in investment value, including distributions, expressed as a percentage. |
| `trailing_yield_12m` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `fraction` | Distributions over the prior 12 months relative to the applicable share value. |
| `unrealized_appreciation_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Change in the value of positions still held, before disposal. |
| `wal_days` | [`funds`](search/funds.md) · `reports` | `days` | Weighted average life, using time until final principal repayment for the portfolio positions. |
| `wal_days` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `days` | Weighted average life, using time until final principal repayment for the portfolio positions. |
| `wam_days` | [`funds`](search/funds.md) · `reports` | `days` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. |
| `wam_days` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `days` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. |
| `wam_years` | [`etf_funds`](search/etf_funds.md) · `latest_metrics`, `metric_history` | `years` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. |
| `weekly_liquid_assets_pct` | [`funds`](search/funds.md) · `metrics` | `pct` | Percentage of assets meeting the money market fund’s weekly liquidity criteria. |
| `weekly_liquid_assets_usd` | [`funds`](search/funds.md) · `metrics` | `usd` | Dollar amount of assets meeting the money market fund’s weekly liquidity criteria. |
| `yield_30d_unsubsidized` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Sponsor-reported 30-day yield before expense reimbursements or fee waivers. |
| `yield_30d` | [`mutual_funds`](search/mutual_funds.md) · `latest_metrics`, `metric_history`, `history_metrics` | `fraction` | Sponsor-reported yield based on the preceding 30 days. |
| `yield_change_bp` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `basis_points` | Change from an earlier yield in basis points, by lookback window. |
| `yield_to_maturity` | [`etf_funds`](search/etf_funds.md) · `holdings` | `fraction` | Yield assuming scheduled payments continue to maturity. |
| `yield_to_maturity` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `annual_percentage_points` | Yield assuming scheduled payments continue to maturity. |
| `yield_to_maturity` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `annual_percentage_points` | Yield assuming scheduled payments continue to maturity. |
| `yield_to_worst` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `annual_percentage_points` | Lowest yield among the modeled redemption outcomes. |
| `yield_to_worst` | [`treasury`](search/treasury.md) · `analytics v1`, `history_analytics v1`, `history_prices v2`, `prices v2` | `annual_percentage_points` | Lowest yield among the modeled redemption outcomes. |
| `z_spread` | [`muni`](search/muni.md) · `history_prices`, `prices`, `spread_changes` | `basis_points` | Constant spread added to the benchmark zero-coupon curve to match the bond’s price. |

## How to call it

Pass one argument, `request_json`, containing the serialized JSON body as a string. Preserve the digits of numeric literals when passing the string through your client.

1. Pass `{}` as the string value to list your scopes in `error.scopes`.
2. Pick a scope and pass `{"scope":"<scope>"}`, with the returned name in place of `<scope>`, to get its `error.schemas` entries. A successful probe has `isError: false`, `http_status: 422`, and `discovery: true`. Choose the entry for your operation.
3. Set `request.type` to `entry.type`, the sibling of `entry.request` (not the JSON Schema `type` keyword inside `entry.request`).

Set `scope` and `version` from that entry at the root. Add the fields defined by `entry.request` inside `request`.

Use the exact case of scope names and use the same tool for discovery and data. Send only documented fields for the chosen operation. A successful data call has `isError: false`, a 2xx status, and no discovery flag. See [connection and authentication](../API.md#authentication).

## Worked examples

These complete tool arguments list your scopes and then the operations for `sec`. Both return 422 with `discovery: true` and `isError: false`.

```json
{
  "request_json": "{}"
}
```

```json
{
  "request_json": "{\"scope\":\"sec\"}"
}
```

For a data call, serialize this request body as the `request_json` string.

### Get Apple total assets within the released window

```json
{"scope":"company-fundamentals","version":1,"request":{"type":"values","tickers":["AAPL"],"data_fields":["total_assets"],"fiscal_periods":["FY"],"as_of":"2026-12-14"}}
```

Illustrative response excerpt.

```json
{
  "values": [
    {
      "data_field": "total_assets",
      "kind": "metric",
      "fiscal_period": "FY",
      "value": "345000000000",
      "unit": "USD"
    }
  ]
}
```

See the [scope references](#public-scope-catalog) for more examples.

## Reading results and errors

A record with a publishable source usually carries a citation URL in `reference`.

- **Municipal prices and price history.** In `muni/prices` and `muni/history_prices`, each price row holds security terms at `reference` and a citation URL at `reference.reference` when available.
- **Municipal spread changes.** Each spread-change row holds its own citation URL at `reference` when available. The current and previous security terms are at `current.reference` and `previous.reference`, with their own citation URLs at `current.reference.reference` and `previous.reference.reference` when available.

The root `reference` array lists unique public URLs for the page and is empty when there are none. Use those links to cite the records.

Responses omit dedicated CUSIP and ISIN fields. Supply identifiers from your own data when filtering by them. Both `bonds/call_schedule` and `corp-bonds/call_schedule` require `isins`.

Search is free of usage charges and subject to rate limits.

### Pagination

The public cap on `page_size` is 100, with lower limits on some operations. See the request table for what the operation counts. Read `pagination.next_cursor` when the `pagination` object is present. If the object is absent or null, read top-level `next_cursor` if supplied. The standard page envelope provides both forms with the same value. Pass a non-null token unchanged as `request.cursor` with the same request settings. For cursor-based continuation, a null or absent token marks the end. [`treasury/analytics_dates`](search/treasury.md#analytics_dates-v1) also supports date-based continuation via `next_after`. Where supported, `max_results` caps the total across pages. History operations can use `start_date`, `end_date`, and `ticks` as shown in each scope reference. Use live discovery for the exact controls of your operation.

- **Entity lookup.** Pass its continuation token unchanged in `request.cursor`. Keep the query or identifiers, matching mode, and date and binding filters the same.
- **Company fundamentals.** `values` keeps only records inside the release window, so a page may contain few or zero rows even when there is a continuation token. A changed release can invalidate a `catalog` cursor. If it returns 422 with `error.kind` set to `invalid_input` and `error.field` set to `request.cursor`, restart without a cursor.
- **Stock scans.** Keep the request settings fixed. The cursor carries the original session. If the underlying scan data changes, the service returns 409 with `error.kind` set to `conflict`. If the cursor no longer matches the request, the service returns 422 with `error.kind` set to `invalid_input`. In either case, start again without a cursor.

### Shared response fields

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the read. |
| `reference` | Unique public citation URLs for the page. An empty array means there are no citations. |
| `pagination` | Page information. This can be null when the operation has no page information to report. |
| `pagination.next_cursor` | Continuation token for the same query. Null marks the end. |
| `pagination.returned_count` | Number of records counted on this page. |
| `pagination.max_results` | Maximum total records across pages, when the operation supports a cap. |
| `pagination.result_limit_reached` | Whether the total result cap stopped pagination. |
| `next_cursor` | Top-level continuation token supplied by some operations. |
| `returned_count` | Top-level page record count supplied by some operations. |
| `max_results` | Top-level total result cap supplied by some operations. |
| `result_limit_reached` | Top-level result-cap indicator supplied by some operations. |

### History series metadata

`series[].coverage` has two values, `unknown` and `no_data`.

| Field | Value | Meaning |
| --- | --- | --- |
| `series[].time_axis` | `date` | Calendar dates. |
| `series[].time_axis` | `timestamp` | Precise times, such as revision timestamps. |
| `series[].coverage` | `unknown` | Some observations exist. Coverage may have gaps. |
| `series[].coverage` | `no_data` | No observations are available for this series selection. |
| `series[].coordinate_order` | `native_coordinate` | Observations are ordered by date or timestamp. |
| `series[].coordinate_order` | `unordered_ties` | Observations at the same date or timestamp have no guaranteed order. |
| `series[].consistency` | `capture_cutoff` | Pages only include observations recorded by the first page’s cutoff. |
| `series[].consistency` | `single_page` | Read this result as one page without assuming a consistent view across multiple requests. |
| `series[].consistency` | `verified_closed_selection_without_capture_clock` | For a completed historical interval, the service checks for changes on continuation. A change returns 409 with `error.kind` set to `conflict`. Restart without the cursor. |

### Status and errors

Use `structuredContent.http_status` and parse `structuredContent.response_json`. If your host only shows content blocks, the first contains the body and the second gives status metadata.

- **Discovery.** A successful probe has `isError: false` and reports `http_status: 422` and `discovery: true` in the tool result's `structuredContent`. In the parsed `response_json`, read `error.scopes` for scopes or choose an operation from `error.schemas` entries. Rely on those entries even when `error.operations` is absent.
- **Data.** A successful data call has `isError: false`, a 2xx status, a complete response body, and no discovery flag. A validation error has `isError: true` and omits `discovery`, even if its body includes discovery help.

Public errors have an `error` object with `kind` and `message`, and usually a `request_id` at the root. Errors may include `error.field` or up to 50 entries in `error.errors`. If there are more, `error.errors_truncated` is true. MCP delivery errors have `isError: true`. Parse the first content block for `error.code` and `error.message`.

| Status | Service kind or MCP code | What to do |
| --- | --- | --- |
| 401 | `unauthorized` | Check the credentials used to connect. |
| 403 | `not_allowed` | Check organization eligibility and operation access. |
| 409 | `conflict` | The data behind a stock scan or history cursor changed. Start again without a cursor. |
| 413 | `invalid_input` | Reduce the request size or narrow the query to fit the service limits. |
| 415 | `invalid_input` | When calling the underlying HTTP API, use `Content-Type: application/json`. |
| 422 | `invalid_input` | For a data call, check the indicated fields and the live schema. Unsupported selectors, including fields outside the current release, can cause this error. |
| 429 | `rate_limited` | Wait for `Retry-After`. When supplied, the delay in seconds appears in `structuredContent.retry_after` and in the second content block. |
| 502, 503, 504 | `unavailable` | Back off before retrying only a confirmed service error with `error.kind` set to `unavailable`. |
| 504 (MCP) | `data_read_outcome_unknown` | Never automatically retry. Keep the request ID for support. |
| Original service status (MCP) | `data_response_too_large` | Narrow the query or request a smaller page where supported. |
| Other 5xx | `internal` | Keep the request ID for support. |

The limit for `request_json` is 256 KiB in UTF-8. The complete encoded MCP response, including framing and the body in both `content` and `structuredContent`, must fit in 1 MiB. Overflow returns `data_response_too_large` in the first content block with the original `http_status` when available. Reaching the 45-second delivery deadline during data access returns `data_read_outcome_unknown` with `http_status: 504`. **Never automatically retry `data_read_outcome_unknown`**, even if it carries status 504. Dispatched work may still finish. Keep the request ID for support.
