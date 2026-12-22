# `clifton_search`

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

## Contents

- [Public scope catalog](#public-scope-catalog)
- [Choosing a scope](#choosing-a-scope)
- [How to call it](#how-to-call-it)
- [Worked examples](#worked-examples)
- [Reading results and errors](#reading-results-and-errors)

## Public scope catalog

| Scope | Data it holds | Typical questions | Operations | Reference |
| --- | --- | --- | --- | --- |
| `bankruptcy` | US business Chapter 11 and Chapter 7 cases, docket entries, available documents, case events, court filing listings, and links across cases and to SEC filers. | Which businesses filed Chapter 11? Which docket entries and documents are available? | `case_events`, `case_links`, `cases`, `court_filings`, `docket_entries`, `documents`, `issuer_links` | [Scope reference](search/bankruptcy.md) |
| `bonds` | Bond instruments, reference data, and call schedules. | What are the terms of a bond? Which notes, notices, or documents does an exchange list? | `announcements`, `call_schedule`, `documents`, `instruments`, `issuers`, `links`, `parties`, `reference`, `securities` | [Scope reference](search/bonds.md) |
| `branding` | Company logos and brand colors by Clifton entity ID. | What logo and colors should I use for this entity? | `logos` | [Scope reference](search/branding.md) |
| `companies` | Company identities and listings, including tickers by SEC CIK and listed-market reference data. | What tickers and listings belong to this SEC filer? | `companies`, `listings`, `tickers`, `universe` | [Scope reference](search/companies.md) |
| `company-fundamentals` | Released fiscal balance-sheet figures and date-limited price snapshots for market capitalization and price-to-book. A separate `events` operation returns 8-K disclosures about dividends, splits, and debt issuance. | What were this issuer’s reported assets? When did it announce a dividend? | `catalog`, `events`, `values` | [Scope reference](search/company-fundamentals.md) |
| `corp-bonds` | Corporate bond instruments, reference records, and call schedules. | What are the terms and call dates of this company’s bonds? | `call_schedule`, `instruments`, `reference` | [Scope reference](search/corp-bonds.md) |
| `earnings_metrics` | Issuer-reported adjusted margins from earnings disclosures. | What adjusted operating or gross margin did the issuer report? | `adjusted_margins` | [Scope reference](search/earnings_metrics.md) |
| `economic` | Economic datasets, series, geographies, observations, and revision histories from sources including FRED, BLS, BEA, Census, Treasury, and the World Bank. | What is the latest series observation? How was it revised? | `datasets`, `geographies`, `history_observations`, `history_observations_metadata`, `history_revisions`, `history_revisions_metadata`, `observations`, `series` | [Scope reference](search/economic.md) |
| `entities` | Public identities and identifier bindings for companies, funds, issuers, economic series, and other entities. | Which entity matches this name, ticker, domain, or other identifier? | `lookup` | [Scope reference](search/entities.md) |
| `equities` | Equity instruments and reference data, including listing identifiers. | What are the instrument IDs and listing attributes for this equity? | `instruments`, `reference` | [Scope reference](search/equities.md) |
| `etf_funds` | ETF profiles, holdings, metrics, composition, and facts from company filings and market data. | What are this ETF’s holdings, expenses, or indicated distribution yield? | `composition`, `funds`, `holdings`, `latest_metrics`, `market_facts`, `metric_history`, `sec_facts` | [Scope reference](search/etf_funds.md) |
| `etfs` | ETF instrument identifiers and reference data. | What are the instrument IDs and listing attributes for this ETF? | `instruments`, `reference` | [Scope reference](search/etfs.md) |
| `events` | Earnings release dates and call times. | When is the issuer’s earnings release or call? | `earnings` | [Scope reference](search/events.md) |
| `funds` | SEC fund profiles, screening, reports, metrics, holdings, holders, service providers, portfolio exposure, and prospectuses. | What does the fund report about its holdings, providers, or strategy? | `exposure`, `holders`, `holdings`, `metrics`, `profile`, `prospectus`, `providers`, `reports`, `screen` | [Scope reference](search/funds.md) |
| `insiders` | Disclosed insider trades, activity, positions, and planned sales from Forms 4 and 144. | What transactions, positions, or planned sales did insiders disclose? | `activity`, `planned_sales`, `positions`, `trades` | [Scope reference](search/insiders.md) |
| `muni` | Municipal bond documents, securities, prices, and spreads. | What disclosures, terms, prices, or spreads are available for these municipal bonds? | `documents`, `history_prices`, `history_prices_metadata`, `prices`, `securities`, `spread_changes` | [Scope reference](search/muni.md) |
| `mutual_funds` | Money market and ultra-short bond mutual fund share classes, with ratings, composition, net asset value (NAV), yields, and expenses. | What are the yields, NAV, ratings, or holdings breakdown for a fund share class? | `composition`, `history_composition`, `history_composition_metadata`, `history_metrics`, `history_metrics_metadata`, `history_ratings`, `history_ratings_metadata`, `latest_metrics`, `metric_history`, `ratings`, `share_classes` | [Scope reference](search/mutual_funds.md) |
| `ownership` | Beneficial ownership holders, holdings, and history disclosed in Schedules 13D and 13G. | Who reported a stake in this issuer and how has it changed? | `history`, `holders`, `holdings` | [Scope reference](search/ownership.md) |
| `sec` | SEC filing metadata such as accession numbers, filing dates, and primary documents. | When did the issuer file its 10-K, and what is the primary document? | `filings` | [Scope reference](search/sec.md) |
| `stocks` | US-listed stock instruments and reference data, plus screening by the latest close and other available fields. | Which US-listed companies meet price or classification criteria? | `instruments`, `reference`, `scan`, `scan_field_values`, `scan_fields` | [Scope reference](search/stocks.md) |
| `treasury` | US Treasury prices, pricing dates, analytics, and the inputs used to calculate them. | What was the Treasury’s closing price, yield, or duration? | `analytics`, `analytics_dates`, `analytics_inputs`, `history_analytics`, `history_analytics_metadata`, `history_prices`, `history_prices_metadata`, `prices` | [Scope reference](search/treasury.md) |

**Scope aliases**

- `muni-bonds` is an alias for `muni`.
- `treasury-bonds` is an alias for `treasury`.
- `mutual-funds` is an alias for `mutual_funds`.

## Choosing a scope

Use `clifton_search` for specific financial figures and structured records. It can return company metrics by fiscal period, SEC filing lists, fund holdings, bond terms, economic observations, earnings dates, and identifiers such as CIKs. The `branding` scope returns company logos and brand colors. The `ownership` scope covers Schedule 13D/13G beneficial ownership, and `insiders` covers insider activity from Forms 4 and 144. It also screens US-listed stocks using the latest available close and other available fields. Search covers published fund performance and daily fund values. Its stock data does not include intraday prices or price and return histories. News, earnings call transcripts, analyst ratings and targets, short interest, and account details are outside its coverage.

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
| Released fiscal balance-sheet figures and date-limited market capitalization or price-to-book snapshots | [Company fundamentals](search/company-fundamentals.md) |
| Adjusted margins reported in earnings materials | [Earnings metrics](search/earnings_metrics.md) |
| Passages from the filing itself | [Retrieve](clifton_retrieve.md#edgar) |
| Insider trades, positions, or planned sales reported on Forms 4 and 144 | [Insiders](search/insiders.md) |
| Beneficial ownership stakes from Schedules 13D and 13G | [Ownership](search/ownership.md) |
| Published economic indicators and revisions | [Economic data](search/economic.md) |
| Bankruptcy cases, docket entries, and court documents | [Bankruptcy](search/bankruptcy.md) |
| Company logos and brand colors | [Branding](search/branding.md) |
| Earnings release dates and related call times | [Earnings events](search/events.md) |
| Announced dividends, splits, or debt issuance | [Company fundamentals](search/company-fundamentals.md) with the `events` operation |

## How to call it

Pass one argument, `request_json`, containing the serialized JSON body as a string. Preserve the digits of numeric literals when passing the string through your client.

1. Pass `{}` as the string value to list your scopes in `error.scopes`.
2. Pick a scope and pass `{"scope":"<scope>"}`, with the returned name in place of `<scope>`, to get its `error.schemas` entries. A successful probe has `isError: false`, `http_status: 422`, and `discovery: true`. Choose the entry for your operation.
3. Set `request.type` to `entry.type`, the sibling of `entry.request` (not the JSON Schema `type` keyword inside `entry.request`).

Set `scope` and `version` from that entry at the root. Add the fields defined by `entry.request` inside `request`.

Use the exact case of scope names and use the same tool for discovery and data. Send only documented fields for the chosen operation. Data success has a 2xx status and no discovery flag. See [connection and authentication](../API.md#authentication).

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

For data requests and response examples, open a [scope reference](#public-scope-catalog).

## Reading results and errors

A record with a publishable source usually carries a citation URL in `reference`.

- **Municipal prices.** Each price row holds security terms at `reference` and a citation URL at `reference.reference` when available.
- **Municipal spread changes.** Each spread-change row holds its own citation URL at `reference` when available. The current and previous security terms are at `current.reference` and `previous.reference`, with their own citation URLs at `current.reference.reference` and `previous.reference.reference` when available.

The root `reference` array lists unique public URLs for the page and is empty when there are none. Use those links to cite the records. CUSIP and ISIN fields are stripped from the response. You can still filter by them where the request schema supports it. Search is not billed and is subject to rate limits.

### Pagination

For operations that accept `page_size`, the public cap is 100 records per page. When `pagination.next_cursor` is non-null, pass it unchanged as `request.cursor` with the same request settings. A null cursor marks the end. Where supported, `max_results` caps the total across pages. History operations can use `start_date`, `end_date`, and `ticks` as shown in each scope reference. Use live discovery for the exact controls of your operation.

- **Entity lookup.** Continue with the lookup cursor and keep the query or identifiers, matching mode, and date and binding filters the same.
- **Company fundamentals.** The `values` release window can leave a page with fewer public rows or no rows. Continue whenever `pagination.next_cursor` is present, including after an empty page. The `catalog` cursor is tied to the release in effect when you started paging. Start again if a policy change invalidates it.
- **Stock scans.** Keep the request settings fixed. The cursor carries the original session. If the underlying scan data changes, the service returns 409 with `error.kind` set to `conflict`. If the cursor no longer matches the request, the service returns 422 with `error.kind` set to `invalid_input`. In either case, start again without a cursor.

### Status and errors

Use `structuredContent.http_status` and parse `structuredContent.response_json`. If your host only shows content blocks, the first contains the body and the second gives status metadata.

- **Discovery.** A successful probe has `isError: false` and reports `http_status: 422` and `discovery: true` in the tool result's `structuredContent`. In the parsed `response_json`, read `error.scopes` for scopes or choose an operation from `error.schemas` entries. Rely on those entries even when `error.operations` is absent.
- **Data.** A successful data call has a 2xx status, a complete response body, and no discovery flag. An actual validation error is still an error when it includes discovery help.

Public errors have an `error` object with `kind` and `message`, and usually a `request_id` at the root. Errors may include `error.field` or up to 50 entries in `error.errors`. If there are more, `error.errors_truncated` is true. MCP delivery errors use `error.code` and `error.message` in a content block.

| Status | Kind | What to do |
| --- | --- | --- |
| 401 | `unauthorized` | Check the credentials used to connect. |
| 403 | `not_allowed` | Check organization eligibility and operation access. |
| 409 | `conflict` | For a stock scan with a stale data snapshot, start again without a cursor. |
| 413 | `invalid_input` | Reduce the request size or narrow the query to fit the service limits. |
| 415 | `invalid_input` | When calling the underlying HTTP API, use `Content-Type: application/json`. |
| 422 | `invalid_input` | For a data call, check the indicated fields and the live schema. Account-specific selectors can also cause this error. |
| 429 | `rate_limited` | Wait for `Retry-After`. MCP exposes the delay in seconds as `retry_after` when supplied. |
| 502, 503, 504 | `unavailable` | Back off before retrying a confirmed service-unavailable error. Apply the unknown-outcome rule below. |
| Other 5xx | `internal` | Keep the request ID for support. |

The limit for `request_json` is 256 KiB in UTF-8. The complete encoded MCP response, including framing and both body copies, must fit in 1 MiB. If it would exceed that limit, narrow the query or request a smaller page where supported. Delivery ends within 45 seconds. **Never automatically retry `data_read_outcome_unknown`**, even if it carries status 504. Dispatched work may still finish. Keep the request ID for support.
