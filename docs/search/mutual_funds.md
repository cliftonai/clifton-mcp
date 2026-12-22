# `mutual_funds` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Money market and ultra-short bond mutual fund share classes, with ratings, composition, net asset value (NAV), yields, and expenses.

Use [funds](funds.md) for SEC fund filings and [ETF funds](etf_funds.md) for exchange-traded fund series.

## Operations

| Type | Versions |
| --- | --- |
| `composition` | [v1](#composition-v1), [v2](#composition-v2) |
| `history_composition` | [v1](#history_composition-v1), [v2](#history_composition-v2) |
| `history_composition_metadata` | [v1](#history_composition_metadata-v1), [v2](#history_composition_metadata-v2) |
| `history_metrics` | [v1](#history_metrics-v1), [v2](#history_metrics-v2) |
| `history_metrics_metadata` | [v1](#history_metrics_metadata-v1), [v2](#history_metrics_metadata-v2) |
| `history_ratings` | [v1](#history_ratings-v1) |
| `history_ratings_metadata` | [v1](#history_ratings_metadata-v1) |
| `latest_metrics` | [v1](#latest_metrics-v1), [v2](#latest_metrics-v2) |
| `metric_history` | [v1](#metric_history-v1), [v2](#metric_history-v2) |
| `ratings` | [v1](#ratings-v1) |
| `share_classes` | [v1](#share_classes-v1), [v2](#share_classes-v2) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

This scope also accepts the alias `mutual-funds`.

See [Metrics and units](#metrics-and-units) for definitions.

`metric_history` returns dated metric rows directly. `history_metrics` can sample those observations and returns series metadata alongside them.

#### `composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `lines` | Allocation components reported for the mutual fund. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `composition` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `lines` | Allocation components reported for the mutual fund. |
| `lines[].as_of_date` | Date to which the reported fund observation applies. |
| `lines[].category` | Normalized allocation bucket for the underlying holdings. |
| `lines[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `lines[].line_number` | Line number of the item in its source report. |
| `lines[].pct_of_net_assets` | Portion of fund net assets allocated to the line, as a fraction. For example, 0.25 represents 25%. |
| `lines[].reference` | Public citation link when available. |
| `lines[].sponsor_label` | Sponsor’s original label for the position or allocation. |
| `lines[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `history_composition` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Date bases. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum history observations returned for the requested interval. |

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

#### `history_composition` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Date bases. |
| `start_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | Start of the history interval. |
| `end_date` | string | Yes | YYYY-MM-DD or RFC 3339 date/time | End of the history interval. |
| `ticks` | integer | No | 1–100. Default `50` | Maximum history observations returned for the requested interval. |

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

#### `history_composition_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1 item. Each item: `sponsor` | Date bases. |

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

#### `history_composition_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–3 items | Filter by ticker symbols. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `filing` | Date bases. |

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

#### `history_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |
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
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `records[].metric` | Metric key used to identify this observation. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].unit` | Unit of the reported value. |
| `records[].value` | Value for the associated field in the reported unit. |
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

#### `history_metrics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |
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
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `records[].distribution_date_type` | Kind of date used to report the distribution. |
| `records[].metric` | Metric key used to identify this observation. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `records[].unit` | Unit of the reported value. |
| `records[].value` | Value for the associated field in the reported unit. |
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

#### `history_metrics_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–2 items. Each item: `sponsor`, `observed` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |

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

#### `history_metrics_metadata` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_bases` | array of strings or null | No | 1–3 items. Each item: `sponsor`, `observed`, `filing` | Date bases. |
| `distribution_date_types` | array of (string or null) or null | No | 1–5 items. Each item: `record`, `ex_distribution`, `payable`, `unknown` | Distribution date types. |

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

#### `history_ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Agencies. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating types. |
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
| `records[].agency` | Agency that assigned the rating. |
| `records[].as_of_date` | Date to which the reported fund observation applies. |
| `records[].rating` | Grade or score assigned by the specified rating agency. |
| `records[].rating_type` | Agency-specific assessment category, such as fund credit quality. |
| `records[].reference` | Public citation link when available. |
| `records[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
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

#### `history_ratings_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `agencies` | array of strings or null | No | 1–3 items. Each item: `sp`, `moody`, `fitch` | Agencies. |
| `rating_types` | array of strings or null | No | 1–3 items. Each item: `money_market`, `fund_credit_quality`, `market_risk_sensitivity` | Rating types. |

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

#### `latest_metrics` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `metrics[].metric` | Metric key used to identify this observation. |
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

#### `latest_metrics` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings or null | No | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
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

#### `metric_history` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `metrics[].metric` | Metric key used to identify this observation. |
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

#### `metric_history` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `metrics` | array of strings | Yes | 1–17 items. Each item: `nav`, `shadow_nav`, `net_assets`, `sec_yield_7d`, `sec_yield_7d_unsubsidized`, `sec_yield_7d_effective`, `sec_yield_30d`, `sec_yield_30d_unsubsidized`, `sec_yield_30d_effective`, `wam_days`, `wal_days`, `daily_dividend_factor`, `distribution_per_share`, `net_expense_ratio`, `gross_expense_ratio`, `yield_30d`, `yield_30d_unsubsidized` | Metric keys to return. |
| `date_from` | string | Yes | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string | Yes | YYYY-MM-DD | Latest date to include. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `metrics` | Dated measures for the requested fund and metric selectors. |
| `metrics[].as_of_date` | Date to which the reported fund observation applies. |
| `metrics[].date_basis` | Whether the observation date comes from the sponsor, a collection date, or a filing, depending on the operation. |
| `metrics[].distribution_date_type` | Kind of date used to report the distribution. |
| `metrics[].metric` | Metric key used to identify this observation. |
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

#### `ratings` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–50. Default `50` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings | Yes | 1–10 items | Filter by ticker symbols. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |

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
| `ratings` | Current rating observations by share class and rating agency. |
| `ratings[].agency` | Agency that assigned the rating. |
| `ratings[].as_of_date` | Date to which the reported fund observation applies. |
| `ratings[].rating` | Grade or score assigned by the specified rating agency. |
| `ratings[].rating_type` | Agency-specific assessment category, such as fund credit quality. |
| `ratings[].reference` | Public citation link when available. |
| `ratings[].ticker` | Trading symbol of the company or fund share class to which the row applies. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `share_classes` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |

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

#### `share_classes` (v2)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `tickers` | array of strings or null | No | 1–500 items | Filter by ticker symbols. |
| `sponsor` | string or null | No | `^[a-z][a-z_]{1,39}$` | Sponsor. |
| `actively_collected` | boolean or null | No | — | Actively collected. |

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
| `share_classes` | Mutual fund classes with distinct securities, symbols, or expense arrangements. |
| `share_classes[].actively_collected` | Whether updates are collected for this share class. |
| `share_classes[].cik` | SEC Central Index Key. |
| `share_classes[].class_id` | SEC identifier for the individual share class. |
| `share_classes[].fund_category` | Classification of the investment mandate or assets held. |
| `share_classes[].fund_name` | Name of the investment pool to which the class belongs. |
| `share_classes[].reference` | Public citation link when available. |
| `share_classes[].series_id` | SEC identifier for the investment series to which the share class belongs. |
| `share_classes[].share_class_name` | Name that distinguishes the class within its investment series. |
| `share_classes[].sponsor` | Organization that offers the fund. |
| `share_classes[].ticker` | Trading symbol of the company or fund share class to which the row applies. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `composition` v2 | `lines[].date_basis` | `sponsor`, `filing` |
| `history_composition` v1 | `records[].date_basis` | `sponsor` |
| `history_composition` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_composition` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_composition` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_composition` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_composition` v2 | `records[].date_basis` | `sponsor`, `filing` |
| `history_composition` v2 | `records[].lines[].date_basis` | `sponsor`, `filing` |
| `history_composition` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_composition` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_composition` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_composition` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_composition_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_composition_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_composition_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_composition_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_composition_metadata` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_composition_metadata` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_composition_metadata` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_composition_metadata` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_metrics` v1 | `records[].date_basis` | `sponsor`, `observed` |
| `history_metrics` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_metrics` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_metrics` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_metrics` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_metrics` v2 | `records[].date_basis` | `sponsor`, `observed`, `filing` |
| `history_metrics` v2 | `records[].distribution_date_type` | `record`, `ex_distribution`, `payable`, `unknown` |
| `history_metrics` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_metrics` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_metrics` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_metrics` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_metrics_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_metrics_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_metrics_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_metrics_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_metrics_metadata` v2 | `series[].time_axis` | `date`, `timestamp` |
| `history_metrics_metadata` v2 | `series[].coverage` | `unknown`, `no_data` |
| `history_metrics_metadata` v2 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_metrics_metadata` v2 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_ratings` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_ratings` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_ratings` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_ratings` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_ratings_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_ratings_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_ratings_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_ratings_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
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
| `sec_yield_30d` | Standardized annualized net investment income based on the preceding 30 days. | `fraction` |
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
