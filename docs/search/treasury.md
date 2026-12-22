# `treasury` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

US Treasury prices, pricing dates, analytics, and the inputs used to calculate them.

Use [economic](economic.md) for published economic series or [bonds](bonds.md) for broader instrument reference.

## Operations

| Type | Versions |
| --- | --- |
| `analytics` | [v1](#analytics-v1) |
| `analytics_dates` | [v1](#analytics_dates-v1) |
| `analytics_inputs` | [v1](#analytics_inputs-v1) |
| `history_analytics` | [v1](#history_analytics-v1) |
| `history_analytics_metadata` | [v1](#history_analytics_metadata-v1) |
| `history_prices` | [v1](#history_prices-v1), [v2](#history_prices-v2) |
| `history_prices_metadata` | [v1](#history_prices_metadata-v1), [v2](#history_prices_metadata-v2) |
| `prices` | [v1](#prices-v1), [v2](#prices-v2) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

This scope also accepts the alias `treasury-bonds`.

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

**Returns**

| Field | Meaning |
| --- | --- |
| `analytics` | Price-derived bond measures for the requested Treasury instruments and dates. |
| `analytics[].accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `analytics[].buy_sell_price_difference` | Difference between the buy and sell price observations. |
| `analytics[].calculation_version` | Method version used to produce the analytics. |
| `analytics[].comparison_dates` | Price dates used for the different lookback windows. |
| `analytics[].comparison_dates.*` | Entry keyed by the corresponding field or dimension name. |
| `analytics[].convexity` | Curvature of the price response to a change in yield. |
| `analytics[].coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `analytics[].current_yield` | Annual coupon income relative to the current price. |
| `analytics[].days_to_maturity` | Number of days until remaining principal comes due. |
| `analytics[].dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `analytics[].dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `analytics[].input_fingerprint` | Fingerprint of the calculation inputs used for this result. |
| `analytics[].input_price` | Price observation used by the calculation. |
| `analytics[].macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `analytics[].modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `analytics[].next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `analytics[].premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `analytics[].previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `analytics[].price_basis` | Observation basis selected for the price. |
| `analytics[].price_change` | Price change by lookback window. |
| `analytics[].price_change.*` | Entry keyed by the corresponding field or dimension name. |
| `analytics[].price_change_pct` | Percentage price change by lookback window. |
| `analytics[].price_change_pct.*` | Entry keyed by the corresponding field or dimension name. |
| `analytics[].price_date` | Trading or valuation day of the underlying quote. |
| `analytics[].principal_factor` | Fraction of original principal still outstanding. |
| `analytics[].reference` | Public citation link when available. |
| `analytics[].remaining_coupon_count` | Number of scheduled coupon payments left. |
| `analytics[].settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `analytics[].yield_change_bp` | Change in yield in basis points by lookback window. |
| `analytics[].yield_change_bp.*` | Entry keyed by the corresponding field or dimension name. |
| `analytics[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `analytics[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `as_of` | Effective time of the service read. |
| `calculation_version` | Method version used to produce the analytics. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `price_basis` | Observation basis selected for the price. |
| `reference` | Unique public citation URLs on this page. |
| `resolved_price_date` | Price date selected by the query. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `analytics_dates` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |
| `after` | string or null | No | YYYY-MM-DD | After. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `date_records` | Treasury quote dates and associated availability details. |
| `date_records[].price_date` | Trading or valuation day of the underlying quote. |
| `date_records[].reference` | Public citation link when available. |
| `dates` | Session dates on which a quote matching the selection is available. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_after` | Date to pass as the lower bound when continuing date discovery. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `analytics_inputs` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings | Yes | 1–50 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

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
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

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
| `records` | Historical observations selected for the requested interval. |
| `records[].accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `records[].buy_sell_price_difference` | Difference between the buy and sell price observations. |
| `records[].calculation_version` | Method version used to produce the analytics. |
| `records[].comparison_dates` | Price dates used for the different lookback windows. |
| `records[].comparison_dates.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].convexity` | Curvature of the price response to a change in yield. |
| `records[].coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `records[].current_yield` | Annual coupon income relative to the current price. |
| `records[].days_to_maturity` | Number of days until remaining principal comes due. |
| `records[].dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `records[].dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `records[].input_fingerprint` | Fingerprint of the calculation inputs used for this result. |
| `records[].input_price` | Price observation used by the calculation. |
| `records[].macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `records[].modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `records[].next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `records[].premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `records[].previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `records[].price_basis` | Observation basis selected for the price. |
| `records[].price_change` | Price change by lookback window. |
| `records[].price_change.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].price_change_pct` | Percentage price change by lookback window. |
| `records[].price_change_pct.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].price_date` | Trading or valuation day of the underlying quote. |
| `records[].principal_factor` | Fraction of original principal still outstanding. |
| `records[].reference` | Public citation link when available. |
| `records[].remaining_coupon_count` | Number of scheduled coupon payments left. |
| `records[].settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `records[].yield_change_bp` | Change in yield in basis points by lookback window. |
| `records[].yield_change_bp.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `records[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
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

#### `history_analytics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |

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
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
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
| `records` | Historical observations selected for the requested interval. |
| `records[].analytics` | Measures derived from the price and associated security terms. |
| `records[].analytics.accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `records[].analytics.buy_sell_price_difference` | Difference between the buy and sell price observations. |
| `records[].analytics.calculation_version` | Method version used to produce the analytics. |
| `records[].analytics.comparison_dates` | Price dates used for the different lookback windows. |
| `records[].analytics.comparison_dates.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].analytics.convexity` | Curvature of the price response to a change in yield. |
| `records[].analytics.coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `records[].analytics.current_yield` | Annual coupon income relative to the current price. |
| `records[].analytics.days_to_maturity` | Number of days until remaining principal comes due. |
| `records[].analytics.dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `records[].analytics.dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `records[].analytics.input_fingerprint` | Fingerprint of the calculation inputs used for this result. |
| `records[].analytics.input_price` | Price observation used by the calculation. |
| `records[].analytics.macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `records[].analytics.modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `records[].analytics.next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `records[].analytics.premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `records[].analytics.previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `records[].analytics.price_basis` | Observation basis selected for the price. |
| `records[].analytics.price_change` | Price change by lookback window. |
| `records[].analytics.price_change.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].analytics.price_change_pct` | Percentage price change by lookback window. |
| `records[].analytics.price_change_pct.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `records[].analytics.principal_factor` | Fraction of original principal still outstanding. |
| `records[].analytics.reference` | Public citation link when available. |
| `records[].analytics.remaining_coupon_count` | Number of scheduled coupon payments left. |
| `records[].analytics.settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `records[].analytics.yield_change_bp` | Change in yield in basis points by lookback window. |
| `records[].analytics.yield_change_bp.*` | Entry keyed by the corresponding field or dimension name. |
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
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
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

#### `history_prices_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | No | `midday`, `close`. Default `midday` | Price observation used for pricing or calculations. |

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

#### `history_prices_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{9}$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `price_basis` | string | Yes | `buy`, `midday`, `close` | Price observation used for pricing or calculations. |
| `calculation_version` | string | No | `ust-v1`. Default `ust-v1` | Calculation version. |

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
| `reference` | Unique public citation URLs on this page. |
| `resolved_price_date` | Price date selected by the query. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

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

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `calculation_version` | Method version used to produce the analytics. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `price_basis` | Observation basis selected for the price. |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].analytics` | Measures derived from the price and associated security terms. |
| `prices[].analytics.accrued_interest_per_100` | Accrued coupon interest per 100 units of face value. |
| `prices[].analytics.buy_sell_price_difference` | Difference between the buy and sell price observations. |
| `prices[].analytics.calculation_version` | Method version used to produce the analytics. |
| `prices[].analytics.comparison_dates` | Price dates used for the different lookback windows. |
| `prices[].analytics.comparison_dates.*` | Entry keyed by the corresponding field or dimension name. |
| `prices[].analytics.convexity` | Curvature of the price response to a change in yield. |
| `prices[].analytics.coupon_payment_per_100` | Scheduled coupon amount per 100 units of face value. |
| `prices[].analytics.current_yield` | Annual coupon income relative to the current price. |
| `prices[].analytics.days_to_maturity` | Number of days until remaining principal comes due. |
| `prices[].analytics.dirty_price_per_100` | Quoted price plus accrued interest, per 100 units of face value. |
| `prices[].analytics.dv01_per_100_face` | Estimated price change per 100 face for a one-basis-point yield move. |
| `prices[].analytics.input_fingerprint` | Fingerprint of the calculation inputs used for this result. |
| `prices[].analytics.input_price` | Price observation used by the calculation. |
| `prices[].analytics.macaulay_duration` | Cash-flow-weighted time to receipt of payments. |
| `prices[].analytics.modified_duration` | Approximate percentage price sensitivity to a change in yield. |
| `prices[].analytics.next_coupon_date` | Scheduled interest payment immediately after the pricing settlement date. |
| `prices[].analytics.premium_discount_per_100` | Difference between price and par per 100 units of face value. |
| `prices[].analytics.previous_coupon_date` | Scheduled interest payment immediately before or on the pricing settlement date. |
| `prices[].analytics.price_basis` | Observation basis selected for the price. |
| `prices[].analytics.price_change` | Price change by lookback window. |
| `prices[].analytics.price_change.*` | Entry keyed by the corresponding field or dimension name. |
| `prices[].analytics.price_change_pct` | Percentage price change by lookback window. |
| `prices[].analytics.price_change_pct.*` | Entry keyed by the corresponding field or dimension name. |
| `prices[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `prices[].analytics.principal_factor` | Fraction of original principal still outstanding. |
| `prices[].analytics.reference` | Public citation link when available. |
| `prices[].analytics.remaining_coupon_count` | Number of scheduled coupon payments left. |
| `prices[].analytics.settlement_date` | Settlement day used to compute accrued interest and remaining cash flows. |
| `prices[].analytics.yield_change_bp` | Change in yield in basis points by lookback window. |
| `prices[].analytics.yield_change_bp.*` | Entry keyed by the corresponding field or dimension name. |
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
| `reference` | Unique public citation URLs on this page. |
| `resolved_price_date` | Price date selected by the query. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `analytics` v1 | `analytics[].price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `analytics[].price_basis` | `buy`, `midday`, `close` |
| `analytics` v1 | `analytics[].comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `analytics` v1 | `price_basis` | `buy`, `midday`, `close` |
| `history_analytics` v1 | `records[].price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `records[].price_basis` | `buy`, `midday`, `close` |
| `history_analytics` v1 | `records[].comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_analytics` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_analytics` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_analytics` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_analytics` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_analytics_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_analytics_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_analytics_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_analytics_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_prices` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_prices` v2 | `records[].analytics.price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `records[].analytics.price_basis` | `buy`, `midday`, `close` |
| `history_prices` v2 | `records[].analytics.comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `history_prices` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_prices_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_prices_metadata` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices_metadata` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices_metadata` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices_metadata` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `prices` v2 | `prices[].analytics.price_change.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.price_change_pct.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.yield_change_bp.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `prices[].analytics.price_basis` | `buy`, `midday`, `close` |
| `prices` v2 | `prices[].analytics.comparison_dates.*` | `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `2y`, `3y` |
| `prices` v2 | `price_basis` | `buy`, `midday`, `close` |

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
