# `insiders` search scope

> Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Disclosed insider trades, activity, positions, and planned sales from Forms 4 and 144.

Use [ownership](ownership.md) for stakes reported on Schedules 13D and 13G.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `activity` | [v1](#activity-v1) | Summarize reported insider buying and selling by issuer. |
| `planned_sales` | [v1](#planned_sales-v1) | Find notices of intended securities sales filed on Form 144. |
| `positions` | [v1](#positions-v1) | Read ownership balances reported by insiders after transactions. |
| `trades` | [v1](#trades-v1) | Read individual transactions disclosed by insiders on Form 4. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

Send issuer, reporting-owner, and seller CIKs as JSON integers.

#### `activity` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |
| `min_buyers` | integer or null | No | 1–1000 | Only companies where at least this many insiders bought. |
| `min_sellers` | integer or null | No | 1–1000 | Return issuer activity only if at least this many distinct sellers are counted. |
| `order` | string | No | `net_buying`, `net_selling`. Default `net_buying` | Largest net buying first, or largest net selling first. |

**Returns**

| Field | Meaning |
| --- | --- |
| `activity` | Per-issuer totals of qualifying insider transactions. |
| `activity[].buy_trades` | Number of purchase transactions included in the activity summary. |
| `activity[].buyers` | Number of distinct reporting owners with a qualifying purchase (code P). |
| `activity[].first_trade_date` | Earliest date of the qualifying transactions included in the issuer’s totals. |
| `activity[].issuer_cik` | SEC Central Index Key of the issuer. |
| `activity[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `activity[].last_trade_date` | Latest date of the qualifying transactions included in the issuer’s totals. |
| `activity[].net_value_usd` | Total US dollar value of purchases minus total US dollar value of sales. |
| `activity[].reference` | Public citation link when available. |
| `activity[].sell_trades` | Number of sale transactions included in the activity summary. |
| `activity[].sellers` | Number of distinct reporting owners with a qualifying sale (code S). |
| `activity[].shares_bought` | Sum of share quantities reported as purchases. |
| `activity[].shares_sold` | Sum of share quantities reported as sales. |
| `activity[].ticker_as_filed` | Ticker as identified in the filing records. |
| `activity[].value_bought_usd` | Total US dollar value of purchases, excluding lines whose price is flagged. |
| `activity[].value_sold_usd` | Total US dollar value of sales, excluding lines whose price is flagged. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `planned_sales` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `seller_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys of the sellers named in the notices, supplied as integers. |
| `filed_from` | string or null | No | YYYY-MM-DD | Earliest filing date to include. |
| `filed_to` | string or null | No | YYYY-MM-DD | Latest filing date to include. |
| `min_value_usd` | number or string or null | No | At least 0.0 | Lower bound in USD for the market value of the planned sale reported on Form 144. |
| `include_superseded` | boolean | No | Default `false` | Also return Form 144 notices replaced by later amendments. |
| `order` | string | No | `filed_date`, `notice_date`. Default `filed_date` | Newest filing date first, or newest notice date first (notices with no notice date last). |

**Returns**

| Field | Meaning |
| --- | --- |
| `planned_sales` | Proposed transactions reported on SEC Form 144. |
| `planned_sales[].accession_number` | SEC accession number for the filing. |
| `planned_sales[].acquisitions` | How the securities to be sold were acquired, as the notice's filing stores them (security_title, acquired_date, nature, acquired_from, is_gift, donor_acquired_date, amount, payment_date, nature_of_payment). Empty when none are stored. |
| `planned_sales[].approx_sale_date` | Estimated execution date given by the selling party. |
| `planned_sales[].broker_name` | Intermediary named to handle the potential trade. |
| `planned_sales[].current` | Whether the filing is the current version of the reported disclosure. |
| `planned_sales[].exchange` | Exchange named for the proposed sale of the security. |
| `planned_sales[].filed_date` | Day the reporting person submitted the disclosure to the SEC. |
| `planned_sales[].form_type` | SEC form type as reported by the filing. |
| `planned_sales[].issuer_cik` | SEC Central Index Key of the issuer. |
| `planned_sales[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `planned_sales[].line_no` | Line number of the item in its filing or report. |
| `planned_sales[].market_value_usd` | Market value in US dollars. |
| `planned_sales[].nothing_sold_past_3_months` | The notice states the seller sold no securities of the issuer in the past 3 months. Null when its filing stores no answer. |
| `planned_sales[].notice_date` | The date on the notice. Null when its filing stores none. |
| `planned_sales[].past_3_month_sales` | The seller's sales of the issuer's securities in the past 3 months, as the notice's filing stores them (seller_name, security_title, sale_date, amount, gross_proceeds_usd). Empty when none are stored. |
| `planned_sales[].pct_of_outstanding` | Proposed sale quantity as a percentage of the issuer’s outstanding shares. |
| `planned_sales[].plan_adoption_dates` | Dates on which the relevant trading plans were adopted. |
| `planned_sales[].reference` | Public citation link when available. |
| `planned_sales[].relationships` | Relationships of the seller to the issuer as declared on Form 144. |
| `planned_sales[].security_title` | Designation of the instrument as it appears on the form. |
| `planned_sales[].seller_cik` | SEC Central Index Key of the reporting seller. |
| `planned_sales[].seller_name` | Person or organization that proposes the disposition. |
| `planned_sales[].shares_outstanding` | Number of issued shares held by investors for the period or security class. |
| `planned_sales[].shares_to_sell` | Number of shares proposed for sale in the disclosure. |
| `planned_sales[].sold_shares_90d` | Shares the seller reported selling (Form 4, code S) at the issuer within 90 days of the notice. Empty when the seller has no CIK. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `positions` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `owner_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys of the reporting owners, supplied as integers. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `include_closed` | boolean | No | Default `false` | Also return positions whose last line left 0 shares. |

**Returns**

| Field | Meaning |
| --- | --- |
| `positions` | Post-transaction holdings attributed to each reporting owner. |
| `positions[].accession_number` | SEC accession number for the filing. |
| `positions[].as_of_date` | The line's transaction date, or the filing's period date. |
| `positions[].direct_indirect` | Whether the security is held directly or through another party. |
| `positions[].is_derivative` | True when the record concerns a derivative security or contract. |
| `positions[].is_director` | True when the owner checked Director on the Form 4. |
| `positions[].is_officer` | True when the owner checked Officer on the Form 4. |
| `positions[].is_other` | True when the owner checked Other on the Form 4. |
| `positions[].is_ten_percent_owner` | True when the owner checked 10% Owner on the Form 4. |
| `positions[].issuer_cik` | SEC Central Index Key of the issuer. |
| `positions[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `positions[].line_no` | Line number of the item in its filing or report. |
| `positions[].nature_of_ownership` | How an indirect holding is held, such as 'By Trust'. |
| `positions[].officer_title` | Officer title as written on the Form 4, when Officer is checked. |
| `positions[].other_text` | Relationship written beside Other on the Form 4. |
| `positions[].owner_cik` | SEC Central Index Key of the reporting holder. |
| `positions[].owner_name` | Person or organization with the disclosed position. |
| `positions[].reference` | Public citation link when available. |
| `positions[].role` | Single role of the owner on the filing of the position's line, chosen from the checked boxes and officer title. |
| `positions[].security_title` | Designation of the instrument as it appears on the form. |
| `positions[].shares_after` | Quantity beneficially owned following the transaction. |
| `positions[].value_after` | Reported monetary value of the position after the transaction, when supplied. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `trades` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `issuer_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys for the issuers. |
| `owner_ciks` | array of integers or null | No | 1–100 items. Each item: At most 9999999999. >0 | SEC Central Index Keys of the reporting owners, supplied as integers. |
| `accession_numbers` | array of strings or null | No | 1–100 items. Each item: `^[0-9]{10}-[0-9]{2}-[0-9]{6}$` | SEC filing accession numbers to match. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `transaction_codes` | array of strings or null | No | 1–26 items. Each item: `^[A-Z]$` | Form 4 transaction categories. P covers open-market or private purchases and S covers open-market or private sales. |
| `roles` | array of strings or null | No | At least 1 item. Each item: `ceo`, `cfo`, `coo`, `president`, `chair`, `general_counsel`, `other_officer`, `director`, `ten_percent_owner`, `other` | Only filings with a reporting owner in one of these roles. |
| `open_market_only` | boolean | No | Default `false` | Limit trades to Form 4 purchase and sale codes P and S, which can include private transactions. |
| `min_value_usd` | number or string or null | No | At least 0.0 | Lower bound in USD for the transaction value based on shares and price. |
| `include_superseded` | boolean | No | Default `false` | Also return Form 4 transactions from filings replaced by later amendments. |
| `acquired_disposed` | string or null | No | `A`, `D` | Keep only lines the filing marks as acquired (`A`) or disposed of (`D`). |
| `is_derivative` | boolean or null | No | — | Keep only derivative lines (options, RSUs, warrants) when true, or only lines in the stock itself when false. |
| `relationships` | array of strings or null | No | 1–4 items. Each item: `director`, `officer`, `ten_percent_owner`, `other` | Keep filings with a reporting owner who checked one of these Form 4 boxes. Officers on the board check both director and officer. |

**Returns**

| Field | Meaning |
| --- | --- |
| `trades` | Transactions and reporting persons disclosed on SEC Form 4. |
| `trades[].accession_number` | SEC accession number for the filing. |
| `trades[].acquired_disposed` | Whether the transaction acquired or disposed of securities. |
| `trades[].conversion_price` | Price specified for conversion into the underlying security. |
| `trades[].current` | Whether the filing is the current version of the reported disclosure. |
| `trades[].date_after_filing` | True when the transaction date as filed is after the day the filing reached the SEC, a filer's typo; null when the acceptance time is unknown. |
| `trades[].deemed_execution_date` | Effective execution date deemed under SEC reporting rules, if provided separately. |
| `trades[].direct_indirect` | Whether the security is held directly or through another party. |
| `trades[].equity_swap` | Whether the filed transaction involved an equity swap. |
| `trades[].exercise_date` | Date on which the derivative first becomes exercisable. |
| `trades[].expiration_date` | Date on which the derivative right terminates. |
| `trades[].footnote_ids` | Footnote labels attached to the filing line. |
| `trades[].form_type` | SEC form type as reported by the filing. |
| `trades[].is_derivative` | True when the record concerns a derivative security or contract. |
| `trades[].is_open_market` | For Form 4 transactions, true for purchase and sale codes P and S. The flag does not distinguish exchange trades from private transactions. |
| `trades[].is_planned` | Made under a Rule 10b5-1 plan. |
| `trades[].is_sell_to_cover` | True when the transaction was classified as a sale to cover an obligation such as taxes. |
| `trades[].issuer_cik` | SEC Central Index Key of the issuer. |
| `trades[].issuer_name` | Name of the company whose securities the disclosure concerns. |
| `trades[].line_no` | Line number of the item in its filing or report. |
| `trades[].nature_of_ownership` | Filer’s description of how the security is held. |
| `trades[].price` | Reported transaction amount per share, when supplied. |
| `trades[].price_flag` | Set when the price is unreliable. `value_usd` is then null. |
| `trades[].reference` | Public citation link when available. |
| `trades[].reporters` | Reporting persons associated with the Form 4 transaction. |
| `trades[].reporters[].cik` | SEC Central Index Key. |
| `trades[].reporters[].is_director` | True when the owner checked Director on the Form 4. |
| `trades[].reporters[].is_officer` | True when the owner checked Officer on the Form 4. |
| `trades[].reporters[].is_other` | True when the owner checked Other on the Form 4. |
| `trades[].reporters[].is_ten_percent_owner` | True when the owner checked 10% Owner on the Form 4. |
| `trades[].reporters[].name` | Name supplied for this record. |
| `trades[].reporters[].officer_title` | Officer title as written on the Form 4, when Officer is checked. |
| `trades[].reporters[].other_text` | Relationship written beside Other on the Form 4. |
| `trades[].reporters[].role` | Relationship or role of the filer reported on the form. |
| `trades[].security_title` | Designation of the instrument as it appears on the form. |
| `trades[].shares` | Number of shares acquired or disposed of in the transaction. |
| `trades[].shares_after` | Quantity beneficially owned following the transaction. |
| `trades[].ticker_as_filed` | Ticker as identified in the filing records. |
| `trades[].timeliness` | Early or late reporting flag as filed. |
| `trades[].transaction_code` | Form 4 code identifying the nature of the reported action. |
| `trades[].transaction_date` | Date on which the acquisition, disposition, or other action occurred, as filed. |
| `trades[].underlying_shares` | Number of shares of the underlying security associated with the contract. |
| `trades[].underlying_title` | Designation of the instrument deliverable upon exercise or conversion. |
| `trades[].value_after` | Reported monetary value of the position after the transaction, when supplied. |
| `trades[].value_usd` | Value in US dollars. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

### Form 4 codes

| Operation | Response field | Values |
| --- | --- | --- |
| `trades` v1 | `acquired_disposed` | `A`, `D` |
| `trades` v1 and `positions` v1 | `direct_indirect` | `D`, `I` |
| `trades` v1 | `timeliness` | `E`, `L` |
| `trades` v1 | `price_flag` | `total_in_price`, `far_from_close`, `footnote_only` |

`A` means acquired and `D` means disposed in `acquired_disposed`. In `direct_indirect`, `D` means direct and `I` means indirect ownership. In `timeliness`, `E` means early and `L` means late. Transaction codes come from the filing. `P` means open-market or private purchase, and `S` means open-market or private sale. `open_market_only` selects Form 4 purchases and sales coded `P` or `S`, including possible private transactions.

- `total_in_price` indicates the reported price appears to be the transaction total.
- `far_from_close` indicates an implausible trade value or a price far from the market close.
- `footnote_only` indicates the filing supplies a footnote in place of a numeric price.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find reported Nvidia insider trades

```json
{"scope":"insiders","version":1,"request":{"type":"trades","issuer_ciks":[1045810],"date_from":"2026-01-01","date_to":"2026-12-31"}}
```

Illustrative response excerpt.

```json
{
  "trades": [
    {
      "issuer_cik": 1045810,
      "transaction_code": "S",
      "transaction_date": "2026-06-15",
      "shares": "100",
      "price": "125.50"
    }
  ]
}
```
