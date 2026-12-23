# `company-fundamentals-derived` search scope

[Search guide](../clifton_search.md#public-scope-catalog)

Use this scope to request calculated company financial metrics through `clifton_search`. Clifton calculates the metrics from the underlying facts available at the requested cutoff. Use the [company fundamentals scope](company-fundamentals.md) for filing figures and their catalog.

Account access and the release policy determine which fields and periods appear. Call `catalog` first to see the available fields, their units, supported periods, and methodology.

## Find the available metrics

```json
{
  "scope": "company-fundamentals-derived",
  "version": 1,
  "request": {
    "type": "catalog"
  }
}
```

## Request a calculation

If your catalog lists `gross_margin` for `FY`, this request asks for Microsoft's fiscal 2026 gross margin using facts available through December 14, 2026.

```json
{
  "scope": "company-fundamentals-derived",
  "version": 1,
  "request": {
    "type": "values",
    "ciks": [789019],
    "data_fields": ["gross_margin"],
    "fiscal_years": [2026],
    "fiscal_periods": ["FY"],
    "as_of": "2026-12-14"
  }
}
```

You can identify up to 10 companies by ticker or SEC CIK and ask for up to 50 field keys per request. Use the fiscal labels in the catalog. For a market snapshot such as `pe_ratio_eod`, omit `fiscal_years` and `fiscal_periods`. Use an `as_of` date inside your release window. The snapshot's `price_date` identifies the trading session used. For a trailing twelve-month record, `ttm_through` identifies the closing fiscal quarter and `period_end` gives the exact period end. `cutoff_date` tells you the latest date at which inputs were eligible.

Every returned number includes `methodology_footnote` and `methodology_version`. Check the footnote before comparing results based on different accounting or price conventions. A null result can include `null_reason` and `missing_inputs`. The values response pages by company. Each page contains all requested fields and periods for the companies on that page. Follow `next_cursor` with the same cutoff and selectors to continue.
