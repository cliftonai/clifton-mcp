# `muni` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Municipal bond documents, securities, prices, and spreads. Market requests need bounded selection using CUSIPs, ISINs, states, or issuers as supported by the operation.

Use [bonds](bonds.md) for broader instrument and exchange listing coverage.

## Operations

| Type | Versions |
| --- | --- |
| `documents` | [v1](#documents-v1) |
| `history_prices` | [v1](#history_prices-v1) |
| `history_prices_metadata` | [v1](#history_prices_metadata-v1) |
| `prices` | [v1](#prices-v1) |
| `securities` | [v1](#securities-v1) |
| `spread_changes` | [v1](#spread_changes-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

This scope returns public record fields and citation links when available.

This scope also accepts the alias `muni-bonds`.

#### `documents` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | At most 4096 characters | Continuation token from the previous response. |
| `document_ids` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{1,64}$` | Municipal disclosure document IDs to match. |
| `issuer_nums` | array of integers or null | No | 1–1000 items. Each item: >0 | Issuer nums. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `states` | array of strings or null | No | 1–50 items. Each item: `^[A-Z]{2}$` | States. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^(?:[A-Z0-9]{6}\|[A-Z0-9]{8}[0-9])$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `include_programs` | boolean | No | Default `false` | Include programs. |
| `doc_types` | array of strings or null | No | 1–3 items. Each item: `official_statement`, `continuing_disclosure`, `event_notice` | Doc types. |
| `emma_categories` | array of strings or null | No | 1–100 items. Each item: 1–200 characters | Emma categories. |
| `posted_from` | string or null | No | YYYY-MM-DD | Lower bound for posted. |
| `posted_to` | string or null | No | YYYY-MM-DD | Upper bound for posted. |
| `fiscal_year_end_from` | string or null | No | YYYY-MM-DD | Lower bound for fiscal year end. |
| `fiscal_year_end_to` | string or null | No | YYYY-MM-DD | Upper bound for fiscal year end. |
| `is_preliminary` | boolean or null | No | — | Is preliminary. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `documents` | Disclosure documents associated with municipal securities. |
| `documents[].dated_on` | Date printed on the municipal disclosure document. |
| `documents[].doc_type` | Category assigned to the source document. |
| `documents[].emma_category` | Disclosure category on EMMA. |
| `documents[].emma_description` | Disclosure description on EMMA. |
| `documents[].emma_document_id` | Key used by the municipal disclosure system to identify the published file. |
| `documents[].fiscal_year_end` | End date of the fiscal year covered by the record. |
| `documents[].has_text` | Whether the document has text available. |
| `documents[].is_preliminary` | Whether the disclosure is marked preliminary, for example an initial offering statement. |
| `documents[].issuers` | Municipal issuers associated with the disclosure. |
| `documents[].issuers[].emma_issuer_ids` | Issuer codes under which the municipal disclosure system lists the entity. |
| `documents[].issuers[].is_pass_through` | Whether the linked issuer is a pass-through organization. |
| `documents[].issuers[].issuer_num` | Municipal disclosure issuer identifier used to look up related records. |
| `documents[].issuers[].name` | Name supplied for this record. |
| `documents[].issuers[].state` | US state or territory code of the municipal issuer. |
| `documents[].links` | Connections to the specific issuers, series, or securities covered by a disclosure. |
| `documents[].links[].found_by` | Evidence or matching basis used to connect the disclosure to the referenced security. |
| `documents[].links[].level` | Whether the document applies to an individual bond or to a program. |
| `documents[].posted_on` | Date the disclosure became available through the municipal repository. |
| `documents[].reference` | Public citation link when available. |
| `documents[].series` | Debt offerings covered by the municipal disclosure. |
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

#### `history_prices` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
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
| `records[].analytics.field_units` | Units keyed by returned field. |
| `records[].analytics.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].analytics.g_spread` | Yield spread over a government benchmark. |
| `records[].analytics.g_spread_treasury` | Treasury benchmark used for the government spread. |
| `records[].analytics.i_spread` | Yield spread over the interpolated swap curve. |
| `records[].analytics.oas` | Option-adjusted spread. |
| `records[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `records[].analytics.price_timestamp` | Timestamp of the price observation. |
| `records[].analytics.reference` | Public citation link when available. |
| `records[].analytics.z_spread` | Constant spread over the benchmark zero-coupon curve. |
| `records[].field_units` | Units keyed by returned field. |
| `records[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `records[].price` | Observed municipal bond quote, per 100 units of face value. |
| `records[].price_basis` | Observation basis selected for the price. |
| `records[].price_date` | Trading or valuation day of the underlying quote. |
| `records[].price_timestamp` | Timestamp of the price observation. |
| `records[].reference` | Municipal security reference terms, including issuer, coupon, and maturity. |
| `records[].reference.coupon` | Stated coupon for the debt security. |
| `records[].reference.issuer` | Issuing municipality or public authority named in the security terms. |
| `records[].reference.maturity_date` | Final scheduled date for repayment of principal. |
| `records[].reference.municipal_state` | State or territory associated with the municipal issue. |
| `records[].reference.municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `records[].reference.reference` | Citation URL for the municipal security terms, when available. |
| `records[].treasury_benchmark` | Treasury instrument or tenor used to calculate the quoted municipal spread. |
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

#### `history_prices_metadata` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–32 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–32 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |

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
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `mode` | string | No | `snapshot`, `latest`, `history`. Default `snapshot` | Mode. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `date_from` | string or null | No | YYYY-MM-DD | Earliest date to include. |
| `date_to` | string or null | No | YYYY-MM-DD | Latest date to include. |
| `lookback_days` | integer | No | 1–366. Default `31` | Lookback days. |
| `metric` | string | No | `price`, `yield_to_maturity`, `yield_to_worst`, `g_spread`, `i_spread`, `z_spread`, `oas`. Default `price` | Metric. |
| `metric_min` | number or string or null | No | — | Minimum metric. |
| `metric_max` | number or string or null | No | — | Maximum metric. |
| `sort_by` | string | No | `price`, `yield_to_maturity`, `yield_to_worst`, `g_spread`, `i_spread`, `z_spread`, `oas`, `isin`, `price_timestamp`. Default `isin` | Field used to order results. |
| `sort_direction` | string | No | `asc`, `desc`. Default `asc` | Sort order. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `coverage` | Reported coverage of the requested selection. |
| `coverage.comparable_count` | Securities with both observations needed to calculate the requested change. |
| `coverage.matching_count` | Candidate rows that satisfy the requested price or spread-change predicates. |
| `coverage.metric_value_count` | Observations carrying the requested measure. |
| `coverage.observation_count` | Price records in the selected cohort and interval. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `prices` | Market quotes and any associated security terms or computed measures. |
| `prices[].analytics` | Measures derived from the price and associated security terms. |
| `prices[].analytics.field_units` | Units keyed by returned field. |
| `prices[].analytics.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `prices[].analytics.g_spread` | Yield spread over a government benchmark. |
| `prices[].analytics.g_spread_treasury` | Treasury benchmark used for the government spread. |
| `prices[].analytics.i_spread` | Yield spread over the interpolated swap curve. |
| `prices[].analytics.oas` | Option-adjusted spread. |
| `prices[].analytics.price_date` | Trading or valuation day of the underlying quote. |
| `prices[].analytics.price_timestamp` | Timestamp of the price observation. |
| `prices[].analytics.reference` | Public citation link when available. |
| `prices[].analytics.z_spread` | Constant spread over the benchmark zero-coupon curve. |
| `prices[].field_units` | Units keyed by returned field. |
| `prices[].field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `prices[].price` | Observed municipal bond quote, per 100 units of face value. |
| `prices[].price_basis` | Observation basis selected for the price. |
| `prices[].price_date` | Trading or valuation day of the underlying quote. |
| `prices[].price_timestamp` | Timestamp of the price observation. |
| `prices[].reference` | Municipal security reference terms, including issuer, coupon, and maturity. |
| `prices[].reference.coupon` | Stated coupon for the debt security. |
| `prices[].reference.issuer` | Issuing municipality or public authority named in the security terms. |
| `prices[].reference.maturity_date` | Final scheduled date for repayment of principal. |
| `prices[].reference.municipal_state` | State or territory associated with the municipal issue. |
| `prices[].reference.municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `prices[].reference.reference` | Citation URL for the municipal security terms, when available. |
| `prices[].treasury_benchmark` | Treasury instrument or tenor used to calculate the quoted municipal spread. |
| `prices[].yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `prices[].yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `reference` | Unique public citation URLs on this page. |
| `resolved_price_date` | Price date selected by the query. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

#### `securities` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |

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
| `securities` | Municipal issues with their issuer and principal payment terms. |
| `securities[].coupon` | Stated coupon for the debt security. |
| `securities[].issuer` | Organization obligated to make payments on the debt. |
| `securities[].maturity_date` | Final scheduled date for repayment of principal. |
| `securities[].municipal_state` | State or territory associated with the municipal issue. |
| `securities[].municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `securities[].reference` | Public citation link when available. |

#### `spread_changes` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `cusips` | array of strings or null | No | 1–1000 items. Each item: `^[A-Z0-9]{8}[0-9]$` | Filter by CUSIP identifiers. |
| `isins` | array of strings or null | No | 1–1000 items. Each item: `^US[A-Z0-9]{9}[0-9]$` | Filter by ISIN identifiers. |
| `states` | array of strings or null | No | 1–60 items. Each item: `^[A-Z]{2}$` | States. |
| `issuer_name` | string or null | No | 2–200 characters | Issuer name. |
| `municipal_taxable_federal` | boolean or null | No | — | Municipal taxable federal. |
| `max_results` | integer | No | 1–10000. Default `1000` | Total result limit across pages. |
| `metric` | string | Yes | `g_spread`, `i_spread`, `z_spread`, `oas` | Metric. |
| `price_date` | string or null | No | YYYY-MM-DD | Price date. |
| `comparison` | string | No | `previous_calendar_day`, `previous_available_day`. Default `previous_calendar_day` | Comparison. |
| `lookback_days` | integer | No | 1–31. Default `7` | Lookback days. |
| `minimum_absolute_change_bp` | number or string | No | At least 0.0. Default `1` | Minimum absolute change bp. |
| `direction` | string | No | `either`, `widening`, `tightening`. Default `either` | Direction. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `comparison` | Criteria and time span used to compare municipal spreads. |
| `coverage` | Reported coverage of the requested selection. |
| `coverage.comparable_count` | Securities with both observations needed to calculate the requested change. |
| `coverage.matching_count` | Candidate rows that satisfy the requested price or spread-change predicates. |
| `coverage.metric_value_count` | Observations carrying the requested measure. |
| `coverage.observation_count` | Price records in the selected cohort and interval. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `reference` | Unique public citation URLs on this page. |
| `resolved_price_date` | Price date selected by the query. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |
| `spread_changes` | Municipal price observations paired to show a change in yield spread. |
| `spread_changes[].absolute_change_bp` | Magnitude of the spread movement in basis points, regardless of direction. |
| `spread_changes[].calendar_gap_days` | Calendar days between the compared observations. |
| `spread_changes[].change_bp` | Later spread minus earlier spread, in basis points. |
| `spread_changes[].current` | Municipal price and spread at the later observation used in the comparison. |
| `spread_changes[].current.analytics` | Measures derived from the price and associated security terms. |
| `spread_changes[].current.analytics.field_units` | Units keyed by returned field. |
| `spread_changes[].current.analytics.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `spread_changes[].current.analytics.g_spread` | Yield spread over a government benchmark. |
| `spread_changes[].current.analytics.g_spread_treasury` | Treasury benchmark used for the government spread. |
| `spread_changes[].current.analytics.i_spread` | Yield spread over the interpolated swap curve. |
| `spread_changes[].current.analytics.oas` | Option-adjusted spread. |
| `spread_changes[].current.analytics.price_date` | Trading or valuation day of the underlying quote. |
| `spread_changes[].current.analytics.price_timestamp` | Timestamp of the price observation. |
| `spread_changes[].current.analytics.reference` | Public citation link when available. |
| `spread_changes[].current.analytics.z_spread` | Constant spread over the benchmark zero-coupon curve. |
| `spread_changes[].current.field_units` | Units keyed by returned field. |
| `spread_changes[].current.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `spread_changes[].current.price` | Observed municipal bond quote, per 100 units of face value. |
| `spread_changes[].current.price_basis` | Observation basis selected for the price. |
| `spread_changes[].current.price_date` | Trading or valuation day of the underlying quote. |
| `spread_changes[].current.price_timestamp` | Timestamp of the price observation. |
| `spread_changes[].current.reference` | Municipal security reference terms, including issuer, coupon, and maturity. |
| `spread_changes[].current.reference.coupon` | Stated coupon for the debt security. |
| `spread_changes[].current.reference.issuer` | Issuing municipality or public authority named in the security terms. |
| `spread_changes[].current.reference.maturity_date` | Final scheduled date for repayment of principal. |
| `spread_changes[].current.reference.municipal_state` | State or territory associated with the municipal issue. |
| `spread_changes[].current.reference.municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `spread_changes[].current.reference.reference` | Citation URL for the municipal security terms, when available. |
| `spread_changes[].current.treasury_benchmark` | Treasury instrument or tenor used to calculate the quoted municipal spread. |
| `spread_changes[].current.yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `spread_changes[].current.yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `spread_changes[].metric` | Metric key used to identify this observation. |
| `spread_changes[].previous` | Municipal price and spread at the earlier observation used in the comparison. |
| `spread_changes[].previous.analytics` | Measures derived from the price and associated security terms. |
| `spread_changes[].previous.analytics.field_units` | Units keyed by returned field. |
| `spread_changes[].previous.analytics.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `spread_changes[].previous.analytics.g_spread` | Yield spread over a government benchmark. |
| `spread_changes[].previous.analytics.g_spread_treasury` | Treasury benchmark used for the government spread. |
| `spread_changes[].previous.analytics.i_spread` | Yield spread over the interpolated swap curve. |
| `spread_changes[].previous.analytics.oas` | Option-adjusted spread. |
| `spread_changes[].previous.analytics.price_date` | Trading or valuation day of the underlying quote. |
| `spread_changes[].previous.analytics.price_timestamp` | Timestamp of the price observation. |
| `spread_changes[].previous.analytics.reference` | Public citation link when available. |
| `spread_changes[].previous.analytics.z_spread` | Constant spread over the benchmark zero-coupon curve. |
| `spread_changes[].previous.field_units` | Units keyed by returned field. |
| `spread_changes[].previous.field_units.*` | Entry keyed by the corresponding field or dimension name. |
| `spread_changes[].previous.price` | Observed municipal bond quote, per 100 units of face value. |
| `spread_changes[].previous.price_basis` | Observation basis selected for the price. |
| `spread_changes[].previous.price_date` | Trading or valuation day of the underlying quote. |
| `spread_changes[].previous.price_timestamp` | Timestamp of the price observation. |
| `spread_changes[].previous.reference` | Municipal security reference terms, including issuer, coupon, and maturity. |
| `spread_changes[].previous.reference.coupon` | Stated coupon for the debt security. |
| `spread_changes[].previous.reference.issuer` | Issuing municipality or public authority named in the security terms. |
| `spread_changes[].previous.reference.maturity_date` | Final scheduled date for repayment of principal. |
| `spread_changes[].previous.reference.municipal_state` | State or territory associated with the municipal issue. |
| `spread_changes[].previous.reference.municipal_taxable_federal` | Whether the municipal security is federally taxable. |
| `spread_changes[].previous.reference.reference` | Citation URL for the municipal security terms, when available. |
| `spread_changes[].previous.treasury_benchmark` | Treasury instrument or tenor used to calculate the quoted municipal spread. |
| `spread_changes[].previous.yield_to_maturity` | Yield assuming scheduled payments continue to maturity. |
| `spread_changes[].previous.yield_to_worst` | Lowest yield among the modeled redemption outcomes. |
| `spread_changes[].reference` | Public citation link when available. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `documents` v1 | `documents[].doc_type` | `official_statement`, `continuing_disclosure`, `event_notice` |
| `documents` v1 | `documents[].links[].level` | `bond`, `program` |
| `documents` v1 | `documents[].links[].found_by` | `printed_in_full`, `base_plus_ending`, `base_in_text` |
| `history_prices` v1 | `records[].price_basis` | `stored_mark_unspecified` |
| `history_prices` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `history_prices_metadata` v1 | `series[].time_axis` | `date`, `timestamp` |
| `history_prices_metadata` v1 | `series[].coverage` | `unknown`, `no_data` |
| `history_prices_metadata` v1 | `series[].coordinate_order` | `native_coordinate`, `unordered_ties` |
| `history_prices_metadata` v1 | `series[].consistency` | `capture_cutoff`, `single_page`, `verified_closed_selection_without_capture_clock` |
| `prices` v1 | `prices[].price_basis` | `stored_mark_unspecified` |
| `spread_changes` v1 | `spread_changes[].metric` | `g_spread`, `i_spread`, `z_spread`, `oas` |
| `spread_changes` v1 | `spread_changes[].current.price_basis` | `stored_mark_unspecified` |
| `spread_changes` v1 | `spread_changes[].previous.price_basis` | `stored_mark_unspecified` |
| `spread_changes` v1 | `comparison` | `previous_calendar_day`, `previous_available_day` |

### Price and analytics units

| Field | Unit |
| --- | --- |
| `price` | `per_100_face` |
| `yield_to_maturity` | `annual_percentage_points` |
| `yield_to_worst` | `annual_percentage_points` |
| `g_spread` | `basis_points` |
| `i_spread` | `basis_points` |
| `z_spread` | `basis_points` |
| `oas` | `basis_points` |

## Lists that depend on current records

Observe issuers and state abbreviations in `securities`. Disclosure categories and document names appear in `documents`.

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find a municipal security by CUSIP

```json
{"scope":"muni","version":1,"request":{"type":"securities","cusips":["82650PCU7"],"page_size":5}}
```

Illustrative response excerpt.

```json
{
  "securities": [
    {
      "issuer": "Example Municipal Authority",
      "municipal_state": "NY",
      "coupon": "4.25"
    }
  ]
}
```
