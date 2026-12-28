# `treasury` search scope

> Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

US Treasury prices, pricing dates, analytics, and the inputs used to calculate them.

Use [economic](economic.md) for published economic series or [bonds](bonds.md) for broader instrument reference.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `analytics` | [v1](#analytics-v1), [v2](#analytics-v2) | Read calculated Treasury yields, duration, and related price measures. |
| `analytics_dates` | [v1](#analytics_dates-v1) | Find dates for which Treasury calculations are available. |
| `analytics_inputs` | [v1](#analytics_inputs-v1) | Read the price and security terms used as inputs to Treasury calculations. |
| `history_analytics` | [v1](#history_analytics-v1) | Sample history of calculated Treasury yields, duration, and price measures. |
| `history_analytics_metadata` | [v1](#history_analytics_metadata-v1) | Check coverage dates for selected Treasury analytics series. |
| `history_prices` | [v1](#history_prices-v1), [v2](#history_prices-v2) | Sample dated Treasury prices. Use v2 to include analytics alongside prices. |
| `history_prices_metadata` | [v1](#history_prices_metadata-v1), [v2](#history_prices_metadata-v2) | Check historical price coverage. Choose v2 for price histories that include analytics. |
| `prices` | [v1](#prices-v1), [v2](#prices-v2), [v3](#prices-v3) | Read Treasury price observations, with calculated measures and analytics filters in v2 and v3. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

Use [`prices` v3](#prices-v3) for prices paired with analytics and [`analytics` v2](#analytics-v2) for calculated measures. Both default to `ust-v2` and accept `ust-v1` in `calculation_version`. Choose a `price_basis` when requesting analytics. `prices` v2 and `analytics` v1 use `ust-v1`. Use `prices` v1 for price-only data.

In an analytics record, `comparison_dates["1m"]` gives the comparison date for `price_change["1m"]`, `price_change_pct["1m"]`, and `yield_change_bp["1m"]`.

This scope also accepts the alias `treasury-bonds`.

#### `analytics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Use snapshot for a common pricing date, latest for each selected security’s newest price, or history for a date range. |
| `price_date` | string or null | No | YYYY-MM-DD | Date of the common snapshot. Omit for the most recent available snapshot. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Filter by the Treasury instrument categories listed in the allowed values. |
| `coupon_min` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or above this many percentage points. |
| `coupon_max` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or below this many percentage points. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Keep observations at or above this price per 100 face value, using the selected price basis. |
| `price_max` | number or string or null | No | At least 0.0 | Keep observations at or below this price per 100 face value, using the selected price basis. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Earliest date on which the principal is due for matching securities. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Latest date on which the principal is due for matching securities. |
| `call_from` | string or null | No | YYYY-MM-DD | Earliest scheduled call date to include for securities with one. |
| `call_to` | string or null | No | YYYY-MM-DD | Latest scheduled call date to include for securities with one. |
| `has_call_date` | boolean or null | No | — | Match securities by whether a scheduled redemption date is recorded. |
| `has_close` | boolean or null | No | — | Match observations by whether an end-of-day price is present. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | In history mode, return every observation or one per security: newest, highest price, or lowest price. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |
| `yield_min` | number or string or null | No | — | Keep rows with yield to maturity at or above this many annual percentage points. |
| `yield_max` | number or string or null | No | — | Keep rows with yield to maturity at or below this many annual percentage points. |
| `duration_min` | number or string or null | No | — | Keep rows with modified duration at or above this many years. |
| `duration_max` | number or string or null | No | — | Keep rows with modified duration at or below this many years. |

**Returns**

| Field | Meaning |
| --- | --- |
| `analytics` | Price-derived bond measures for the requested Treasury instruments and dates. |
| `analytics[].accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `analytics[].buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `analytics[].calculation_version` | Method version used to produce the analytics. |
| `analytics[].comparison_dates` | Price dates used for the different lookback windows. |
| `analytics[].comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `analytics[].convexity` | Curvature of the price response to a change in yield. |
| `analytics[].coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `analytics[].current_yield` | Annual coupon income relative to the current price. |
| `analytics[].days_to_maturity` | Number of days until remaining principal comes due. |
| `analytics[].dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `analytics[].dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `analytics[].input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `analytics[].input_price` | Price observation used by the calculation. |
| `analytics[].macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `analytics[].modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `analytics[].next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `analytics[].premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `analytics[].previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `analytics[].price_basis` | Observation basis selected for the price. |
| `analytics[].price_change` | Price change by lookback window. |
| `analytics[].price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `analytics[].price_change_pct` | Percentage price change by lookback window. |
| `analytics[].price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `analytics[].price_date` | Trading or valuation day of the underlying quote. |
| `analytics[].principal_factor` | Fraction of original principal still outstanding. |
| `analytics[].reference` | Public citation link when available. |
| `analytics[].remaining_coupon_count` | Number of scheduled coupon payments left. |
| `analytics[].settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `analytics[].yield_change_bp` | Change in yield in basis points by lookback window. |
| `analytics[].yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `analytics[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `analytics[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `calculation_version` | Method version used to produce the analytics. |
| `price_basis` | Observation basis selected for the price. |
| `resolved_price_date` | Price date selected by the query. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `analytics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Use snapshot for a common pricing date, latest for each selected security’s newest price, or history for a date range. |
| `price_date` | string or null | No | YYYY-MM-DD | Date of the common snapshot. Omit for the most recent available snapshot. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Filter by the Treasury instrument categories listed in the allowed values. |
| `coupon_min` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or above this many percentage points. |
| `coupon_max` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or below this many percentage points. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Keep observations at or above this price per 100 face value, using the selected price basis. |
| `price_max` | number or string or null | No | At least 0.0 | Keep observations at or below this price per 100 face value, using the selected price basis. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Earliest date on which the principal is due for matching securities. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Latest date on which the principal is due for matching securities. |
| `call_from` | string or null | No | YYYY-MM-DD | Earliest scheduled call date to include for securities with one. |
| `call_to` | string or null | No | YYYY-MM-DD | Latest scheduled call date to include for securities with one. |
| `has_call_date` | boolean or null | No | — | Match securities by whether a scheduled redemption date is recorded. |
| `has_close` | boolean or null | No | — | Match observations by whether an end-of-day price is present. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | In history mode, return every observation or one per security: newest, highest price, or lowest price. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`, `change`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`, `ust-v2`. Default `ust-v2` | Version of the Treasury price-to-yield and duration calculations to use. |
| `yield_min` | number or string or null | No | — | Keep rows with yield to maturity at or above this many annual percentage points. |
| `yield_max` | number or string or null | No | — | Keep rows with yield to maturity at or below this many annual percentage points. |
| `duration_min` | number or string or null | No | — | Keep rows with modified duration at or above this many years. |
| `duration_max` | number or string or null | No | — | Keep rows with modified duration at or below this many years. |
| `change_metric` | string or null | No | `price_change`, `price_change_pct`, `yield_change_bp` | Price or yield change to filter or sort by. Supply both `change_metric` and `change_window` to filter by change or use `change` in `sort_by`. |
| `change_window` | string or null | No | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` | Lookback window for measuring the selected price or yield change. |
| `change_min` | number or string or null | No | — | Keep rows with change at or above this value, in the selected metric’s units. |
| `change_max` | number or string or null | No | — | Keep rows with change at or below this value, in the selected metric’s units. |

**Returns**

| Field | Meaning |
| --- | --- |
| `analytics` | Price-derived bond measures for the requested Treasury instruments and dates. |
| `analytics[].accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `analytics[].buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `analytics[].calculation_version` | Method version used to produce the analytics. |
| `analytics[].comparison_dates` | Price dates used for the different lookback windows. |
| `analytics[].comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `analytics[].convexity` | Curvature of the price response to a change in yield. |
| `analytics[].coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `analytics[].current_yield` | Annual coupon income relative to the current price. |
| `analytics[].days_to_maturity` | Number of days until remaining principal comes due. |
| `analytics[].dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `analytics[].dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `analytics[].input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `analytics[].input_price` | Price observation used by the calculation. |
| `analytics[].macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `analytics[].modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `analytics[].next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `analytics[].premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `analytics[].previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `analytics[].price_basis` | Observation basis selected for the price. |
| `analytics[].price_change` | Price change by lookback window. |
| `analytics[].price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `analytics[].price_change_pct` | Percentage price change by lookback window. |
| `analytics[].price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `analytics[].price_date` | Trading or valuation day of the underlying quote. |
| `analytics[].principal_factor` | Fraction of original principal still outstanding. |
| `analytics[].reference` | Public citation link when available. |
| `analytics[].remaining_coupon_count` | Number of scheduled coupon payments left. |
| `analytics[].settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `analytics[].yield_change_bp` | Change in yield in basis points by lookback window. |
| `analytics[].yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `analytics[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `analytics[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `calculation_version` | Method version used to produce the analytics. |
| `change_metric` | Price or yield change metric selected for the query, or null if none was selected. |
| `change_window` | Lookback window selected for the change query, or null if none was selected. |
| `methodology` | Notes on the selected calculation method, keyed by topic. |
| `methodology.*` | Calculation conventions, assumptions, or limitations for this topic. |
| `price_basis` | Observation basis selected for the price. |
| `resolved_price_date` | Price date selected by the query. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `analytics_dates` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |
| `after` | string or null | No | YYYY-MM-DD | Return pricing dates strictly later than this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `date_records` | Treasury quote dates and associated availability details. |
| `date_records[].price_date` | Trading or valuation day of the underlying quote. |
| `date_records[].reference` | Public citation link when available. |
| `dates` | Session dates on which a quote matching the selection is available. |
| `next_after` | For date-based continuation, pass this date as `request.after` with the same date range. Null marks the end. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `analytics_inputs` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings | Yes | 1–50 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `prices[].coupon` | Stated coupon for the debt security. |
| `prices[].maturity_date` | Final scheduled date for repayment of principal. |
| `prices[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `prices[].price_close` | End-of-day quote per 100 units of face amount. |
| `prices[].price_date` | Trading or valuation day of the underlying quote. |
| `prices[].price_midday` | Midday quote per 100 units of face amount. |
| `prices[].reference` | Public citation link when available. |
| `prices[].security_type` | Instrument classification associated with the listing or price. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_analytics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `records[].buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `records[].calculation_version` | Method version used to produce the analytics. |
| `records[].comparison_dates` | Price dates used for the different lookback windows. |
| `records[].comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `records[].convexity` | Curvature of the price response to a change in yield. |
| `records[].coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `records[].current_yield` | Annual coupon income relative to the current price. |
| `records[].days_to_maturity` | Number of days until remaining principal comes due. |
| `records[].dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `records[].dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `records[].input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `records[].input_price` | Price observation used by the calculation. |
| `records[].macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `records[].modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `records[].next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `records[].premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `records[].previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `records[].price_basis` | Observation basis selected for the price. |
| `records[].price_change` | Price change by lookback window. |
| `records[].price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `records[].price_change_pct` | Percentage price change by lookback window. |
| `records[].price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `records[].price_date` | Trading or valuation day of the underlying quote. |
| `records[].principal_factor` | Fraction of original principal still outstanding. |
| `records[].reference` | Public citation link when available. |
| `records[].remaining_coupon_count` | Number of scheduled coupon payments left. |
| `records[].settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `records[].yield_change_bp` | Change in yield in basis points by lookback window. |
| `records[].yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `records[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `records[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_analytics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |

**Returns**

| Field | Meaning |
| --- | --- |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `records[].coupon` | Stated coupon for the debt security. |
| `records[].maturity_date` | Final scheduled date for repayment of principal. |
| `records[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `records[].price_close` | End-of-day quote per 100 units of face amount. |
| `records[].price_date` | Trading or valuation day of the underlying quote. |
| `records[].price_midday` | Midday quote per 100 units of face amount. |
| `records[].reference` | Public citation link when available. |
| `records[].security_type` | Instrument classification associated with the listing or price. |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_prices` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].analytics` | Measures derived from the price and associated security terms. |
| `records[].analytics.accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `records[].analytics.buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `records[].analytics.calculation_version` | Method version used to produce the analytics. |
| `records[].analytics.comparison_dates` | Price dates used for the different lookback windows. |
| `records[].analytics.comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `records[].analytics.convexity` | Curvature of the price response to a change in yield. |
| `records[].analytics.coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `records[].analytics.current_yield` | Annual coupon income relative to the current price. |
| `records[].analytics.days_to_maturity` | Number of days until remaining principal comes due. |
| `records[].analytics.dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `records[].analytics.dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `records[].analytics.input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `records[].analytics.input_price` | Price observation used by the calculation. |
| `records[].analytics.macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `records[].analytics.modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `records[].analytics.next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `records[].analytics.premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `records[].analytics.previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `records[].analytics.price_basis` | Observation basis selected for the price. |
| `records[].analytics.price_change` | Price change by lookback window. |
| `records[].analytics.price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `records[].analytics.price_change_pct` | Percentage price change by lookback window. |
| `records[].analytics.price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `records[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `records[].analytics.principal_factor` | Fraction of original principal still outstanding. |
| `records[].analytics.reference` | Public citation link when available. |
| `records[].analytics.remaining_coupon_count` | Number of scheduled coupon payments left. |
| `records[].analytics.settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `records[].analytics.yield_change_bp` | Change in yield in basis points by lookback window. |
| `records[].analytics.yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `records[].analytics.yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `records[].analytics.yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `records[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `records[].coupon` | Stated coupon for the debt security. |
| `records[].maturity_date` | Final scheduled date for repayment of principal. |
| `records[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `records[].price_close` | End-of-day quote per 100 units of face amount. |
| `records[].price_date` | Trading or valuation day of the underlying quote. |
| `records[].price_midday` | Midday quote per 100 units of face amount. |
| `records[].reference` | Public citation link when available. |
| `records[].security_type` | Instrument classification associated with the listing or price. |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_prices_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |

**Returns**

| Field | Meaning |
| --- | --- |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_prices_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | 1–4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |

**Returns**

| Field | Meaning |
| --- | --- |
| `series` | Observation series and their coverage or selection metadata. |
| `series[].actual_end` | Latest observation coordinate in the resolved selection. |
| `series[].actual_start` | Earliest observation coordinate in the resolved selection. |
| `series[].available_count` | Observations eligible within the resolved interval before sampling. |
| `series[].calendar` | Calendar used to interpret the dates of observations. |
| `series[].consistency` | Consistency guarantee for the selected data across pages. |
| `series[].coordinate_order` | Ordering guarantee for records sharing a time coordinate. |
| `series[].coverage` | Reported coverage of the requested selection. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].earliest_available` | First coordinate with a stored observation for this series. |
| `series[].field_units` | Units keyed by returned field. |
| `series[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].latest_available` | Last coordinate with a stored observation for this series. |
| `series[].native_frequency` | Frequency at which the source stores or publishes the observations. |
| `series[].null_policy` | How null values participate in observation selection. |
| `series[].reference` | Public citation link when available. |
| `series[].requested_end` | Upper time bound supplied by the client. |
| `series[].requested_start` | Lower time bound supplied by the client. |
| `series[].requested_ticks` | Maximum observations requested per series for a sampled read. |
| `series[].retention_end` | Upper boundary of the known retained data interval, if reported. |
| `series[].retention_start` | Lower boundary of the known retained data interval, if reported. |
| `series[].returned_count` | Number of records counted in the response page. |
| `series[].sampled` | Whether selection retained fewer observations than were available. |
| `series[].selected_count` | Observations retained for this series across the selected result. |
| `series[].selection_method` | How observations are selected when an interval is sampled. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].time_axis` | Whether observation coordinates use dates or timestamps. |
| `series[].unit` | Unit of the reported value. |
| `snapshot_cutoff` | Latest record capture time allowed in the history selection. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Use snapshot for a common pricing date, latest for each selected security’s newest price, or history for a date range. |
| `price_date` | string or null | No | YYYY-MM-DD | Date of the common snapshot. Omit for the most recent available snapshot. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Filter by the Treasury instrument categories listed in the allowed values. |
| `coupon_min` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or above this many percentage points. |
| `coupon_max` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or below this many percentage points. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Keep observations at or above this price per 100 face value, using the selected price basis. |
| `price_max` | number or string or null | No | At least 0.0 | Keep observations at or below this price per 100 face value, using the selected price basis. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Earliest date on which the principal is due for matching securities. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Latest date on which the principal is due for matching securities. |
| `call_from` | string or null | No | YYYY-MM-DD | Earliest scheduled call date to include for securities with one. |
| `call_to` | string or null | No | YYYY-MM-DD | Latest scheduled call date to include for securities with one. |
| `has_call_date` | boolean or null | No | — | Match securities by whether a scheduled redemption date is recorded. |
| `has_close` | boolean or null | No | — | Match observations by whether an end-of-day price is present. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | In history mode, return every observation or one per security: newest, highest price, or lowest price. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `prices[].coupon` | Stated coupon for the debt security. |
| `prices[].maturity_date` | Final scheduled date for repayment of principal. |
| `prices[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `prices[].price_close` | End-of-day quote per 100 units of face amount. |
| `prices[].price_date` | Trading or valuation day of the underlying quote. |
| `prices[].price_midday` | Midday quote per 100 units of face amount. |
| `prices[].reference` | Public citation link when available. |
| `prices[].security_type` | Instrument classification associated with the listing or price. |
| `resolved_price_date` | Price date selected by the query. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `prices` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Use snapshot for a common pricing date, latest for each selected security’s newest price, or history for a date range. |
| `price_date` | string or null | No | YYYY-MM-DD | Date of the common snapshot. Omit for the most recent available snapshot. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Filter by the Treasury instrument categories listed in the allowed values. |
| `coupon_min` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or above this many percentage points. |
| `coupon_max` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or below this many percentage points. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Keep observations at or above this price per 100 face value, using the selected price basis. |
| `price_max` | number or string or null | No | At least 0.0 | Keep observations at or below this price per 100 face value, using the selected price basis. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Earliest date on which the principal is due for matching securities. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Latest date on which the principal is due for matching securities. |
| `call_from` | string or null | No | YYYY-MM-DD | Earliest scheduled call date to include for securities with one. |
| `call_to` | string or null | No | YYYY-MM-DD | Latest scheduled call date to include for securities with one. |
| `has_call_date` | boolean or null | No | — | Match securities by whether a scheduled redemption date is recorded. |
| `has_close` | boolean or null | No | — | Match observations by whether an end-of-day price is present. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | In history mode, return every observation or one per security: newest, highest price, or lowest price. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Version of the Treasury price-to-yield and duration calculations to use. |
| `yield_min` | number or string or null | No | — | Keep rows with yield to maturity at or above this many annual percentage points. |
| `yield_max` | number or string or null | No | — | Keep rows with yield to maturity at or below this many annual percentage points. |
| `duration_min` | number or string or null | No | — | Keep rows with modified duration at or above this many years. |
| `duration_max` | number or string or null | No | — | Keep rows with modified duration at or below this many years. |

**Returns**

| Field | Meaning |
| --- | --- |
| `calculation_version` | Method version used to produce the analytics. |
| `price_basis` | Observation basis selected for the price. |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].analytics` | Measures derived from the price and associated security terms. |
| `prices[].analytics.accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `prices[].analytics.buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `prices[].analytics.calculation_version` | Method version used to produce the analytics. |
| `prices[].analytics.comparison_dates` | Price dates used for the different lookback windows. |
| `prices[].analytics.comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `prices[].analytics.convexity` | Curvature of the price response to a change in yield. |
| `prices[].analytics.coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `prices[].analytics.current_yield` | Annual coupon income relative to the current price. |
| `prices[].analytics.days_to_maturity` | Number of days until remaining principal comes due. |
| `prices[].analytics.dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `prices[].analytics.dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `prices[].analytics.input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `prices[].analytics.input_price` | Price observation used by the calculation. |
| `prices[].analytics.macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `prices[].analytics.modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `prices[].analytics.next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `prices[].analytics.premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `prices[].analytics.previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `prices[].analytics.price_basis` | Observation basis selected for the price. |
| `prices[].analytics.price_change` | Price change by lookback window. |
| `prices[].analytics.price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `prices[].analytics.price_change_pct` | Percentage price change by lookback window. |
| `prices[].analytics.price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `prices[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `prices[].analytics.principal_factor` | Fraction of original principal still outstanding. |
| `prices[].analytics.reference` | Public citation link when available. |
| `prices[].analytics.remaining_coupon_count` | Number of scheduled coupon payments left. |
| `prices[].analytics.settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `prices[].analytics.yield_change_bp` | Change in yield in basis points by lookback window. |
| `prices[].analytics.yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `prices[].analytics.yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `prices[].analytics.yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `prices[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `prices[].coupon` | Stated coupon for the debt security. |
| `prices[].maturity_date` | Final scheduled date for repayment of principal. |
| `prices[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `prices[].price_close` | End-of-day quote per 100 units of face amount. |
| `prices[].price_date` | Trading or valuation day of the underlying quote. |
| `prices[].price_midday` | Midday quote per 100 units of face amount. |
| `prices[].reference` | Public citation link when available. |
| `prices[].security_type` | Instrument classification associated with the listing or price. |
| `resolved_price_date` | Price date selected by the query. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `prices` (v3)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null or string | No | At most 4096 characters or `^cc[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Continuation token from the previous response. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Use snapshot for a common pricing date, latest for each selected security’s newest price, or history for a date range. |
| `price_date` | string or null | No | YYYY-MM-DD | Date of the common snapshot. Omit for the most recent available snapshot. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{9}$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` or `^cb[1-9][0-9]{0,8}_[A-Za-z0-9_-]+$` | Filter by ISIN identifiers. |
| `security_types` | array of strings or null | No | 1–5 items. Each item: `MARKET BASED BILL`, `MARKET BASED NOTE`, `MARKET BASED BOND`, `TIPS`, `MARKET BASED FRN` | Filter by the Treasury instrument categories listed in the allowed values. |
| `coupon_min` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or above this many percentage points. |
| `coupon_max` | number or string or null | No | At least 0.0 | Keep securities with annual coupon rates at or below this many percentage points. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `price_min` | number or string or null | No | At least 0.0 | Keep observations at or above this price per 100 face value, using the selected price basis. |
| `price_max` | number or string or null | No | At least 0.0 | Keep observations at or below this price per 100 face value, using the selected price basis. |
| `maturity_from` | string or null | No | YYYY-MM-DD | Earliest date on which the principal is due for matching securities. |
| `maturity_to` | string or null | No | YYYY-MM-DD | Latest date on which the principal is due for matching securities. |
| `call_from` | string or null | No | YYYY-MM-DD | Earliest scheduled call date to include for securities with one. |
| `call_to` | string or null | No | YYYY-MM-DD | Latest scheduled call date to include for securities with one. |
| `has_call_date` | boolean or null | No | — | Match securities by whether a scheduled redemption date is recorded. |
| `has_close` | boolean or null | No | — | Match observations by whether an end-of-day price is present. |
| `selection` | string | No | `observations`, `latest`, `max_price`, `min_price`. Default `observations` | In history mode, return every observation or one per security: newest, highest price, or lowest price. |
| `sort_by` | string | No | `cusip`, `price_date`, `price`, `coupon`, `maturity_date`, `call_date`, `yield_to_maturity`, `yield_to_worst`, `current_yield`, `modified_duration`, `macaulay_duration`, `convexity`, `dv01_per_100_face`, `days_to_maturity`, `change`. Default `cusip` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |
| `max_results` | integer | No | 1–100000. Default `1000` | Total result limit across pages. |
| `calculation_version` | string | No | `ust-v1`, `ust-v2`. Default `ust-v2` | Version of the Treasury price-to-yield and duration calculations to use. |
| `yield_min` | number or string or null | No | — | Keep rows with yield to maturity at or above this many annual percentage points. |
| `yield_max` | number or string or null | No | — | Keep rows with yield to maturity at or below this many annual percentage points. |
| `duration_min` | number or string or null | No | — | Keep rows with modified duration at or above this many years. |
| `duration_max` | number or string or null | No | — | Keep rows with modified duration at or below this many years. |
| `change_metric` | string or null | No | `price_change`, `price_change_pct`, `yield_change_bp` | Price or yield change to filter or sort by. Supply both `change_metric` and `change_window` to filter by change or use `change` in `sort_by`. |
| `change_window` | string or null | No | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` | Lookback window for measuring the selected price or yield change. |
| `change_min` | number or string or null | No | — | Keep rows with change at or above this value, in the selected metric’s units. |
| `change_max` | number or string or null | No | — | Keep rows with change at or below this value, in the selected metric’s units. |

**Returns**

| Field | Meaning |
| --- | --- |
| `calculation_version` | Method version used to produce the analytics. |
| `change_metric` | Price or yield change metric selected for the query, or null if none was selected. |
| `change_window` | Lookback window selected for the change query, or null if none was selected. |
| `methodology` | Notes on the selected calculation method, keyed by topic. |
| `methodology.*` | Calculation conventions, assumptions, or limitations for this topic. |
| `price_basis` | Observation basis selected for the price. |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].analytics` | Measures derived from the price and associated security terms. |
| `prices[].analytics.accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `prices[].analytics.buy_sell_price_difference` | Buy quote minus midday quote (`price_buy` minus `price_midday`), per 100 units of face amount. |
| `prices[].analytics.calculation_version` | Method version used to produce the analytics. |
| `prices[].analytics.comparison_dates` | Price dates used for the different lookback windows. |
| `prices[].analytics.comparison_dates.*` | Date of the comparison price for this lookback window, or null when no price comparison is available. |
| `prices[].analytics.convexity` | Curvature of the price response to a change in yield. |
| `prices[].analytics.coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `prices[].analytics.current_yield` | Annual coupon income relative to the current price. |
| `prices[].analytics.days_to_maturity` | Number of days until remaining principal comes due. |
| `prices[].analytics.dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `prices[].analytics.dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `prices[].analytics.input_fingerprint` | Identifier for the combination of inputs used to calculate this result. |
| `prices[].analytics.input_price` | Price observation used by the calculation. |
| `prices[].analytics.macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `prices[].analytics.modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `prices[].analytics.next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `prices[].analytics.premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `prices[].analytics.previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `prices[].analytics.price_basis` | Observation basis selected for the price. |
| `prices[].analytics.price_change` | Price change by lookback window. |
| `prices[].analytics.price_change.*` | Change from the comparison price per 100 of face value for this lookback window. |
| `prices[].analytics.price_change_pct` | Percentage price change by lookback window. |
| `prices[].analytics.price_change_pct.*` | Percentage change from the comparison price for this lookback window. |
| `prices[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `prices[].analytics.principal_factor` | Fraction of original principal still outstanding. |
| `prices[].analytics.reference` | Public citation link when available. |
| `prices[].analytics.remaining_coupon_count` | Number of scheduled coupon payments left. |
| `prices[].analytics.settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `prices[].analytics.yield_change_bp` | Change in yield in basis points by lookback window. |
| `prices[].analytics.yield_change_bp.*` | Change from the comparison yield in basis points for this lookback window. |
| `prices[].analytics.yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `prices[].analytics.yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `prices[].call_date` | Day on which the issuer can redeem the debt before maturity. |
| `prices[].coupon` | Stated coupon for the debt security. |
| `prices[].maturity_date` | Final scheduled date for repayment of principal. |
| `prices[].price_buy` | Treasury buy-side quote per 100 units of face amount. |
| `prices[].price_close` | End-of-day quote per 100 units of face amount. |
| `prices[].price_date` | Trading or valuation day of the underlying quote. |
| `prices[].price_midday` | Midday quote per 100 units of face amount. |
| `prices[].reference` | Public citation link when available. |
| `prices[].security_type` | Instrument classification associated with the listing or price. |
| `resolved_price_date` | Price date selected by the query. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

See [History series metadata](../clifton_search.md#history-series-metadata) for shared enum values.

| Operation | Field | Values |
| --- | --- | --- |
| `analytics` v1 | `analytics[].price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].price_basis` | `buy`, `midday`, `close` |
| `analytics` v1 | `analytics[].comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `price_basis` | `buy`, `midday`, `close` |
| `analytics` v2 | `change_metric` | `price_change`, `price_change_pct`, `yield_change_bp` |
| `analytics` v2 | `change_window` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v2 | `analytics[].price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v2 | `analytics[].price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v2 | `analytics[].yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v2 | `analytics[].price_basis` | `buy`, `midday`, `close` |
| `analytics` v2 | `analytics[].comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v2 | `price_basis` | `buy`, `midday`, `close` |
| `history_analytics` v1 | `records[].price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].price_basis` | `buy`, `midday`, `close` |
| `history_analytics` v1 | `records[].comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.price_basis` | `buy`, `midday`, `close` |
| `history_prices` v2 | `records[].analytics.comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.price_basis` | `buy`, `midday`, `close` |
| `prices` v2 | `prices[].analytics.comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `price_basis` | `buy`, `midday`, `close` |
| `prices` v3 | `change_metric` | `price_change`, `price_change_pct`, `yield_change_bp` |
| `prices` v3 | `change_window` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v3 | `prices[].analytics.price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v3 | `prices[].analytics.price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v3 | `prices[].analytics.yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v3 | `prices[].analytics.price_basis` | `buy`, `midday`, `close` |
| `prices` v3 | `prices[].analytics.comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v3 | `price_basis` | `buy`, `midday`, `close` |

### Price and analytics units

| Field | Unit |
| --- | --- |
| `price_midday` | `per_100_face` |
| `price_buy` | `per_100_face` |
| `price_close` | `per_100_face` |
| `coupon` | `annual_percentage_points` |
| `yield_to_maturity` | `annual_percentage_points` |
| `yield_to_worst` | `annual_percentage_points` |
| `current_yield` | `annual_percentage_points` |
| `modified_duration` | `years` |
| `macaulay_duration` | `years` |
| `accrued_interest_per_100` | `per_100_face` |
| `dirty_price_per_100` | `per_100_face` |
| `yield_change_bp` | `basis_points` |
| `price_change` | `per_100_face` |
| `price_change_pct` | `percent` |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find the latest Treasury closing price

```json
{"scope":"treasury","version":2,"request":{"type":"prices","mode":"latest","cusips":["91282CJC6"],"price_basis":"close","max_results":10}}
```

Illustrative response excerpt.

```json
{
  "prices": [
    {
      "price_date": "2026-10-14",
      "price_close": "100.000000"
    }
  ]
}
```

### Check availability for Treasury price history

```json
{"scope":"treasury","version":1,"request":{"type":"history_prices_metadata","cusips":["91282CJC6"],"price_basis":"close"}}
```

Illustrative response excerpt.

```json
{
  "series": [
    {
      "native_frequency": "daily",
      "earliest_available": "2023-10-16",
      "latest_available": "2026-10-14"
    }
  ]
}
```
