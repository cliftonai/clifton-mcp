# `mutual_funds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Money market and ultra-short bond mutual fund share classes, with ratings, composition, net asset value (NAV), yields, and expenses.

Use [funds](funds.md) for SEC fund filings and [ETF funds](etf_funds.md) for exchange-traded fund series.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `composition` | [v1](#composition-v1), [v2](#composition-v2) | Read portfolio breakdowns for a share class. Use v2 for filing-based rows as well. |
| `history_composition` | [v1](#history_composition-v1), [v2](#history_composition-v2) | Sample dated portfolio breakdowns. Use v2 to include filing-based series. |
| `history_composition_metadata` | [v1](#history_composition_metadata-v1), [v2](#history_composition_metadata-v2) | Check portfolio breakdown coverage. Use v2 to check filing-based series. |
| `history_metrics` | [v1](#history_metrics-v1), [v2](#history_metrics-v2) | Sample dated metric observations. Use v2 for the filing date basis and distribution date types on returned rows. |
| `history_metrics_metadata` | [v1](#history_metrics_metadata-v1), [v2](#history_metrics_metadata-v2) | Check metric coverage. Use v2 to include the filing basis in `date_bases`. |
| `history_ratings` | [v1](#history_ratings-v1) | Track how a fund share class’s ratings changed over time. |
| `history_ratings_metadata` | [v1](#history_ratings_metadata-v1) | Check coverage for the selected share class ratings. |
| `latest_metrics` | [v1](#latest_metrics-v1), [v2](#latest_metrics-v2) | Read the latest fund metrics. V2 rows can use the filing date basis and identify distribution date types. |
| `metric_history` | [v1](#metric_history-v1), [v2](#metric_history-v2) | Read dated fund metric rows directly. V2 rows can use the filing date basis and identify distribution date types. |
| `ratings` | [v1](#ratings-v1) | Get current ratings assigned to selected fund share classes. |
| `share_classes` | [v1](#share_classes-v1), [v2](#share_classes-v2) | Find share classes by `tickers` or `sponsor`. Use v2 for update status and its filter. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

Use v2 for filing-based composition or to include the filing basis in metric history coverage. V2 metric rows from `history_metrics`, `latest_metrics`, and `metric_history` can use the filing date basis and include `distribution_date_type`. Both versions of `history_metrics` and `history_metrics_metadata` accept `distribution_date_types`. V2 share-class results include update status.

This scope also accepts the alias `mutual-funds`.

See [Metrics and units](#metrics-and-units) for definitions.

`metric_history` returns dated metric rows directly. `history_metrics` can sample those observations and returns series metadata alongside them.

#### `composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `lines` | Allocation components reported for the mutual fund. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `composition` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `lines` | Allocation components reported for the mutual fund. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].date_basis` | Whether the allocation date comes from the sponsor or the filing. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `history_composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Use `sponsor` for allocations dated by the sponsor. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Always `sponsor`. The sponsor supplied the allocation date. |
| `records[].lines` | Individual allocation buckets belonging to the same fund composition observation. |
| `records[].lines[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `records[].lines[].line_number` | Line number of the item in its source report. |
| `records[].lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `records[].lines[].reference` | Public citation link when available. |
| `records[].lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `records[].lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `history_composition` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Select allocations dated by the sponsor (`sponsor`) or based on a filing (`filing`). |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Whether the allocation date comes from the sponsor or the filing. |
| `records[].lines` | Individual allocation buckets belonging to the same fund composition observation. |
| `records[].lines[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `records[].lines[].date_basis` | Whether the allocation date comes from the sponsor or the filing. |
| `records[].lines[].line_number` | Line number of the item in its source report. |
| `records[].lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `records[].lines[].reference` | Public citation link when available. |
| `records[].lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `records[].lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `history_composition_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Use `sponsor` for allocations dated by the sponsor. |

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

#### `history_composition_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Select allocations dated by the sponsor (`sponsor`) or based on a filing (`filing`). |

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

#### `history_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Select metric dates supplied by the sponsor (`sponsor`) or recorded by observation (`observed`). |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Match observations with any selected distribution date type. A null list item matches observations with no distribution date type. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Whether the metric date comes from the sponsor or was recorded by observation. |
| `records[].metric` | Metric key used to identify this observation. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].unit` | Unit of the reported value. |
| `records[].value` | Value for the associated field in the reported unit. |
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

#### `history_metrics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Select metric dates supplied by the sponsor (`sponsor`), recorded by observation (`observed`), or based on a filing (`filing`). |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Match observations with any selected distribution date type. A null list item matches observations with no distribution date type. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Whether the metric date comes from the sponsor, was recorded by observation, or is based on a filing. |
| `records[].distribution_date_type` | Kind of date used to report the distribution. |
| `records[].metric` | Metric key used to identify this observation. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].unit` | Unit of the reported value. |
| `records[].value` | Value for the associated field in the reported unit. |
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

#### `history_metrics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Select metric dates supplied by the sponsor (`sponsor`) or recorded by observation (`observed`). |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Match observations with any selected distribution date type. A null list item matches observations with no distribution date type. |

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

#### `history_metrics_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Select metric dates supplied by the sponsor (`sponsor`), recorded by observation (`observed`), or based on a filing (`filing`). |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Match observations with any selected distribution date type. A null list item matches observations with no distribution date type. |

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

#### `history_ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Rating organizations whose observations to include in the history selection. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating categories to request from the selected agencies. See Ratings by agency for valid combinations. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–2000. Default `500` | Maximum observations per series over the requested interval for a sampled read. |

**Returns**

| Field | Meaning |
| --- | --- |
| `records` | Historical observations selected for the requested interval. |
| `records[].agency` | Agency that assigned the rating. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].rating` | Grade or score assigned by the specified rating agency. |
| `records[].rating_type` | Agency-specific assessment category, such as fund credit quality. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `history_ratings_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Rating organizations whose observations to include in the history selection. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating categories to request from the selected agencies. See Ratings by agency for valid combinations. |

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

#### `latest_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the metric date comes from the sponsor or was recorded by observation. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `latest_metrics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the metric date comes from the sponsor, was recorded by observation, or is based on a filing. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `metric_history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the metric date comes from the sponsor or was recorded by observation. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `metric_history` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the metric date comes from the sponsor, was recorded by observation, or is based on a filing. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
| `metrics[].reference` | Public citation link when available. |
| `metrics[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `metrics[].unit` | Unit of the reported value. |
| `metrics[].value` | Value for the associated field in the reported unit. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `ratings` | Current rating observations by share class and rating agency. |
| `ratings[].agency` | Agency that assigned the rating. |
| `ratings[].as_of_date` | Date to which the reported fund observation applies. |
| `ratings[].rating` | Grade or score assigned by the specified rating agency. |
| `ratings[].rating_type` | Agency-specific assessment category, such as fund credit quality. |
| `ratings[].reference` | Public citation link when available. |
| `ratings[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `share_classes` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Filter by the fund manager’s key as returned in share class records. |

**Returns**

| Field | Meaning |
| --- | --- |
| `share_classes` | Mutual fund classes with distinct securities, symbols, or expense arrangements. |
| `share_classes[].cik` | SEC Central Index Key. |
| `share_classes[].class_id` | SEC identifier for the individual share class. |
| `share_classes[].fund_category` | Classification of the investment mandate or assets held. |
| `share_classes[].fund_name` | Name of the investment pool to which the class belongs. |
| `share_classes[].reference` | Public citation link when available. |
| `share_classes[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `share_classes[].share_class_name` | Name that distinguishes the class within its investment series. |
| `share_classes[].sponsor` | Organization that offers the fund. |
| `share_classes[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

#### `share_classes` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Filter by the fund manager’s key as returned in share class records. |
| `actively_collected` | boolean or null | No | — | Filter by whether the share class is scheduled for data updates. |

**Returns**

| Field | Meaning |
| --- | --- |
| `share_classes` | Mutual fund classes with distinct securities, symbols, or expense arrangements. |
| `share_classes[].actively_collected` | Whether the service is configured to collect updates for this share class. |
| `share_classes[].cik` | SEC Central Index Key. |
| `share_classes[].class_id` | SEC identifier for the individual share class. |
| `share_classes[].fund_category` | Classification of the investment mandate or assets held. |
| `share_classes[].fund_name` | Name of the investment pool to which the class belongs. |
| `share_classes[].reference` | Public citation link when available. |
| `share_classes[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `share_classes[].share_class_name` | Name that distinguishes the class within its investment series. |
| `share_classes[].sponsor` | Organization that offers the fund. |
| `share_classes[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

## Vocabularies

See [History series metadata](../clifton_search.md#history-series-metadata) for shared enum values.

| Operation | Field | Values |
| --- | --- | --- |
| `composition` v2 | `lines[].date_basis` | `sponsor`, `filing` |
| `history_composition` v1 | `records[].date_basis` | `sponsor` |
| `history_composition` v2 | `records[].date_basis` | `sponsor`, `filing` |
| `history_composition` v2 | `records[].lines[].date_basis` | `sponsor`, `filing` |
| `history_metrics` v1 | `records[].date_basis` | `sponsor`, `observed` |
| `history_metrics` v2 | `records[].date_basis` | `sponsor`, `observed`, `filing` |
| `history_metrics` v2 | `records[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |
| `latest_metrics` v1 | `metrics[].date_basis` | `sponsor`, `observed` |
| `latest_metrics` v2 | `metrics[].date_basis` | `sponsor`, `observed`, `filing` |
| `latest_metrics` v2 | `metrics[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |
| `metric_history` v1 | `metrics[].date_basis` | `sponsor`, `observed` |
| `metric_history` v2 | `metrics[].date_basis` | `sponsor`, `observed`, `filing` |
| `metric_history` v2 | `metrics[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |

### Metrics and units

Applies to `latest_metrics`, `metric_history`, and `history_metrics` v1 and v2.

| Metric | Meaning | Unit |
| --- | --- | --- |
| `daily_dividend_factor` | Cash income attributable to one share for a single day. | `usd_per_share_per_day` |
| `distribution_per_share` | Cash paid to investors for each fund share for the reported distribution. | `usd_per_share` |
| `gross_expense_ratio` | Operating expenses relative to fund assets before fee waivers and reimbursements. | `fraction` |
| `nav` | Net asset value per share, calculated from assets minus liabilities divided by shares outstanding. | `usd_per_share` |
| `net_assets` | Fund assets remaining after deducting liabilities. | `usd` |
| `net_expense_ratio` | Operating expenses relative to fund assets after applicable waivers and reimbursements. | `fraction` |
| `sec_yield_30d` | Standardized annualized yield from net investment income over the preceding 30 days. | `fraction` |
| `sec_yield_30d_effective` | Compounded annualized yield based on the disclosed 30-day income period. | `fraction` |
| `sec_yield_30d_unsubsidized` | Standardized annualized yield over 30 days before applying fee waivers and expense reimbursements. | `fraction` |
| `sec_yield_7d` | Annualized investment income over seven days after expenses, using the disclosed fund yield. | `fraction` |
| `sec_yield_7d_effective` | Seven-day net investment income expressed as a compounded annual rate. | `fraction` |
| `sec_yield_7d_unsubsidized` | Annualized seven-day yield before applying fee waivers and expense reimbursements. | `fraction` |
| `shadow_nav` | Market-based assets minus liabilities per share, used to compare with a stable dealing price. | `usd_per_share` |
| `wal_days` | Weighted average life, using time until final principal repayment for the portfolio positions. | `days` |
| `wam_days` | Weighted average maturity, using eligible interest-rate reset dates for some floating-rate holdings. | `days` |
| `yield_30d` | Sponsor-reported yield based on the preceding 30 days. | `fraction` |
| `yield_30d_unsubsidized` | Sponsor-reported 30-day yield before expense reimbursements or fee waivers. | `fraction` |

### Ratings by agency

These combinations apply to `ratings`, `history_ratings`, and `history_ratings_metadata` v1.

| Agency | Rating types |
| --- | --- |
| `sp` | `money_market` |
| `moody` | `money_market` |
| `fitch` | `fund_credit_quality`, `market_risk_sensitivity`, `money_market` |

## Lists that depend on current records

Observe sponsor names, available tickers, and share classes in `share_classes`.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find recent VUSXX metrics

```json
{"scope":"mutual_funds","version":1,"request":{"type":"latest_metrics","tickers":["VUSXX"],"metrics":["nav","sec_yield_7d"]}}
```

Illustrative response excerpt.

```json
{
  "metrics": [
    {
      "ticker": "VUSXX",
      "metric": "nav",
      "as_of_date": "2026-12-14",
      "value": "1.00",
      "unit": "usd_per_share"
    }
  ]
}
```
