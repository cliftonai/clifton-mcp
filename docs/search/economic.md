# `economic` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Economic datasets, series, geographies, observations, and revision histories from sources including FRED, BLS, BEA, Census, Treasury, and the World Bank.

Treat provider-prefixed `series_key` values as opaque. Copy the full key returned by `series` into `series_keys` for `observations` or into `selection[].series_key` for history operations. Searching by title can return series whose `aliases` list familiar IDs such as `CPIAUCSL`.

Use [Treasury](treasury.md) for pricing or analytics on individual Treasury securities.

## Operations

| Type | Versions |
| --- | --- |
| `datasets` | [v1](#datasets-v1) |
| `geographies` | [v1](#geographies-v1) |
| `history_observations` | [v1](#history_observations-v1) |
| `history_observations_metadata` | [v1](#history_observations_metadata-v1) |
| `history_revisions` | [v1](#history_revisions-v1) |
| `history_revisions_metadata` | [v1](#history_revisions_metadata-v1) |
| `observations` | [v1](#observations-v1) |
| `series` | [v1](#series-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

#### `datasets` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `datasets` | Data collections that group published economic indicators. |
| `datasets[].dataset_id` | Clifton key joining a series to its data collection. |
| `datasets[].description` | Summary of the subject matter and series included in this collection. |
| `datasets[].native_dataset_id` | Collection identifier assigned by the publisher. |
| `datasets[].published_at` | Publication time when known. |
| `datasets[].reference` | Public citation link when available. |
| `datasets[].title` | Publisher’s display name for the data collection. |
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

#### `geographies` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `geography_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Geography keys. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `geographies` | Geographic areas covered by the publisher’s indicators. |
| `geographies[].geography_key` | Clifton identifier for the area measured or described. |
| `geographies[].geography_type` | Kind of geographic area, such as a country or region. |
| `geographies[].iso_code` | International standardized territory code assigned to the area. |
| `geographies[].name` | Name supplied for this record. |
| `geographies[].native_geography_id` | Area identifier in the publisher’s own system. |
| `geographies[].published_at` | Publication time when known. |
| `geographies[].reference` | Public citation link when available. |
| `geographies[].vintage` | Version or reference year of the geographic boundaries in use. |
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

#### `history_observations` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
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
| `records[].footnotes` | Qualifications published alongside the individual observation. |
| `records[].geography_key` | Clifton identifier for the area measured or described. |
| `records[].native_period` | Period code as published by the source, alongside the normalized dates. |
| `records[].native_release_id` | Identifier assigned by the publisher to the release containing this observation. |
| `records[].observation_status` | Status marker accompanying the release, such as a preliminary or revised observation. |
| `records[].period_end` | End date of the reported period. |
| `records[].period_start` | Start date of the reported period. |
| `records[].published_at` | Publication time when known. |
| `records[].published_date` | Day on which the publisher issued this observation or revision. |
| `records[].reference` | Public citation link when available. |
| `records[].revision_id` | Clifton identifier for this particular revision of the series observation. |
| `records[].series_key` | Stable identifier for an observation series. |
| `records[].value` | Value for the associated field in the reported unit. |
| `records[].value_text` | Text supplied for an observation, such as a nonnumeric marker or a source-formatted number. |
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

#### `history_observations_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |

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

#### `history_revisions` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `selection[].period_start` | string | Yes | YYYY-MM-DD | Period start. |
| `selection[].period_end` | string | Yes | YYYY-MM-DD | Period end. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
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
| `records[].footnotes` | Qualifications published alongside the individual observation. |
| `records[].geography_key` | Clifton identifier for the area measured or described. |
| `records[].native_period` | Period code as published by the source, alongside the normalized dates. |
| `records[].native_release_id` | Identifier assigned by the publisher to the release containing this observation. |
| `records[].observation_status` | Status marker accompanying the release, such as a preliminary or revised observation. |
| `records[].period_end` | End date of the reported period. |
| `records[].period_start` | Start date of the reported period. |
| `records[].published_at` | Publication time when known. |
| `records[].published_date` | Day on which the publisher issued this observation or revision. |
| `records[].reference` | Public citation link when available. |
| `records[].revision_id` | Clifton identifier for this particular revision of the series observation. |
| `records[].series_key` | Stable identifier for an observation series. |
| `records[].value` | Value for the associated field in the reported unit. |
| `records[].value_text` | Text supplied for an observation, such as a nonnumeric marker or a source-formatted number. |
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

#### `history_revisions_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `selection` | array of objects | Yes | 1–32 items | Selection. |
| `selection[].series_key` | string | Yes | 1–512 characters. No NUL characters | Series key. |
| `selection[].geography_key` | string | Yes | 1–512 characters. No NUL characters | Geography key. |
| `selection[].period_start` | string | Yes | YYYY-MM-DD | Period start. |
| `selection[].period_end` | string | Yes | YYYY-MM-DD | Period end. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |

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

#### `observations` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `series_keys` | array of strings | Yes | 1–100 items. Each item: 1–512 characters. No NUL characters | Series identifiers to match. |
| `geography_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Geography keys. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `mode` | string | No | `latest`, `history`, `revisions`. Default `history` | Mode. |
| `as_known_at` | string or null | No | RFC 3339 date/time | As known at. |
| `revision_ids` | array of strings or null | No | 1–100 items. Each item: UUID | Revision ids. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `observations` | Published economic values and their associated periods or revisions. |
| `observations[].footnotes` | Qualifications published alongside the individual observation. |
| `observations[].geography_key` | Clifton identifier for the area measured or described. |
| `observations[].native_period` | Period code as published by the source, alongside the normalized dates. |
| `observations[].native_release_id` | Identifier assigned by the publisher to the release containing this observation. |
| `observations[].observation_status` | Status marker accompanying the release, such as a preliminary or revised observation. |
| `observations[].period_end` | End date of the reported period. |
| `observations[].period_start` | Start date of the reported period. |
| `observations[].published_at` | Publication time when known. |
| `observations[].published_date` | Day on which the publisher issued this observation or revision. |
| `observations[].reference` | Public citation link when available. |
| `observations[].revision_id` | Clifton identifier for this particular revision of the series observation. |
| `observations[].series_key` | Stable identifier for an observation series. |
| `observations[].value` | Value for the associated field in the reported unit. |
| `observations[].value_text` | Text supplied for an observation, such as a nonnumeric marker or a source-formatted number. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `series` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `provider` | string or null | No | `bls`, `bea`, `census`, `treasury`, `worldbank`, `frb`, `nyfed`, `fred` | Data provider to match. |
| `dataset_ids` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Dataset identifiers to match. |
| `search` | string or null | No | 1–256 characters. No NUL characters | Text to match against the selected records. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `series_keys` | array of strings or null | No | 1–100 items. Each item: 1–512 characters. No NUL characters | Series identifiers to match. |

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
| `series[].aliases` | Alternate identifiers under which the series can be recognized. |
| `series[].annualization` | Basis used to express the measure at an annual rate. |
| `series[].currency` | Currency in which monetary observations are measured. |
| `series[].dataset_id` | Clifton key joining a series to its data collection. |
| `series[].description` | Publisher’s explanation of what the indicator measures. |
| `series[].dimensions` | Dimensions available for the series or reported item. |
| `series[].dimensions.*` | Entry keyed by the corresponding field or dimension name. |
| `series[].frequency` | Periodicity of observations, such as monthly or quarterly. |
| `series[].native_series_id` | Identifier assigned to the series by its publisher. |
| `series[].price_base` | Reference year or price basis used to express real values or index levels. |
| `series[].published_at` | Publication time when known. |
| `series[].reference` | Public citation link when available. |
| `series[].seasonal_adjustment` | Whether or how recurring seasonal effects were removed by the publisher. |
| `series[].series_key` | Stable identifier for an observation series. |
| `series[].title` | Publisher’s display name for the indicator. |
| `series[].unit_multiplier` | Multiply the reported observation by this factor to convert to base units. For example, 1000 converts thousands to individual units. |
| `series[].units` | Measurement scale published for the series, such as persons, an index, or percent. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `geographies` v1 | `geographies[].geography_type` | `country`, `aggregate`, `state`, `county`, `national` |
| `history_observations` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_observations` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_observations` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_observations` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_observations_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_observations_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_observations_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_observations_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_revisions` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_revisions` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_revisions` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_revisions` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_revisions_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_revisions_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_revisions_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_revisions_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `series` v1 | `series[].frequency` | `daily`, `weekly`, `monthly`, `quarterly`, `annual` |

## Lists that depend on current records

Call `datasets` for dataset IDs and `geographies` for geographic records.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Discover BLS economic datasets

```json
{"scope":"economic","version":1,"request":{"type":"datasets","provider":"bls","page_size":5}}
```

Illustrative response excerpt.

```json
{
  "datasets": [
    {
      "dataset_id": "bls:timeseries",
      "native_dataset_id": "timeseries",
      "title": "Labor, prices and productivity indicators"
    }
  ]
}
```

### Step 1. Find the consumer price index series

```json
{"scope":"economic","version":1,"request":{"type":"series","search":"CPI","page_size":3}}
```

Illustrative response excerpt.

```json
{
  "series": [
    {
      "series_key": "bls:CUSR0000SA0:094f68fa751aafabffb6",
      "dataset_id": "bls:timeseries",
      "native_series_id": "CUSR0000SA0",
      "title": "CPI-U: All Items in U.S. City Average",
      "frequency": "monthly",
      "units": "Index 1982-84=100",
      "aliases": [
        "CPIAUCSL"
      ]
    }
  ]
}
```

### Step 2. Read observations using the returned series key

```json
{"scope":"economic","version":1,"request":{"type":"observations","series_keys":["bls:CUSR0000SA0:094f68fa751aafabffb6"],"date_from":"2026-01-01","date_to":"2026-03-31","page_size":3}}
```

Illustrative response excerpt.

```json
{
  "observations": [
    {
      "series_key": "bls:CUSR0000SA0:094f68fa751aafabffb6",
      "period_start": "2026-01-01",
      "native_period": "M01",
      "value": "326.588"
    },
    {
      "series_key": "bls:CUSR0000SA0:094f68fa751aafabffb6",
      "period_start": "2026-02-01",
      "native_period": "M02",
      "value": "327.460"
    },
    {
      "series_key": "bls:CUSR0000SA0:094f68fa751aafabffb6",
      "period_start": "2026-03-01",
      "native_period": "M03",
      "value": "330.293"
    }
  ]
}
```
