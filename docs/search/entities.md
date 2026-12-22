# `entities` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Public identities and identifier bindings for companies, funds, issuers, economic series, and other entities. Supply a nonempty selector using `query`, `ids`, `identifiers`, or `domains`. A domain-only lookup is supported. Use `domains` and `open_bindings_only` for current data and leave out `as_of` when using either.

Use [companies](companies.md) for listed-company directories and [retrieve](../clifton_retrieve.md#entities) for ranked entity alias cards.

## Operations

| Type | Versions |
| --- | --- |
| `lookup` | [v1](#lookup-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The identity policy projects entity facts, identifier bindings, and match details into the public lookup shape.

#### `lookup` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `ids` | array of strings or null | No | 1–100 items. Each item: UUID | Clifton entity IDs to match. |
| `as_of` | string or null | No | YYYY-MM-DD | Find records effective on this date. |
| `include_withdrawn` | boolean | No | Default `false` | Include withdrawn records. |
| `entity_kinds` | array of strings or null | No | 1–20 items. Each item: `company`, `fund`, `issuer`, `fund_series`, `government`, `agency`, `central_bank`, `municipality`, `index`, `currency`, `commodity`, `economic_series`, `source_issuer`, `security`, `digital_asset` | Entity types to include. |
| `query` | string or null | No | 1–512 characters. No NUL characters | Text to match. |
| `identifiers` | array of objects or null | No | 1–100 items | Qualified identifiers to look up. |
| `identifiers[].kind` | string | Yes | `ticker`, `cik`, `isin`, `cusip`, `series_id`, `class_id`, `registrant_cik`, `lei`, `figi`, `composite_figi`, `share_class_figi`, `sedol`, `economic_series_id`, `currency_code`, `asset_id`, `bond_reference_issuer_key`, `muni_documents_issuer_num`, `fred:series_id`, `FRED:series_id`, `bls:series_id`, `BLS:series_id`, `bea:series_id`, `BEA:series_id`, `census:series_id`, `CENSUS:series_id`, `treasury:series_id`, `TREASURY:series_id`, `worldbank:series_id`, `WORLDBANK:series_id`. 1–512 characters. No NUL characters | Identifier namespace or kind. |
| `identifiers[].value` | string | Yes | 1–512 characters. No NUL characters | Identifier value in the chosen namespace. |
| `identifiers[].exchange` | string or null | No | 1–512 characters. No NUL characters | Exchange to qualify a security identifier. |
| `domains` | array of strings or null | No | 1–100 items. Each item: At most 253 characters | Website hostnames to match to entities. |
| `mode` | string | No | `exact`, `prefix`, `ranked`. Default `prefix` | Name matching strategy. Use exact, prefix, or ranked matching. |
| `open_bindings_only` | boolean | No | Default `false` | Limit results to open identifier bindings. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `matching` | How matches were obtained and scored. |
| `matching.matches` | Match details corresponding to lookup results. |
| `matching.matches[].entity_id` | Clifton identifier for the entity. |
| `matching.matches[].match_kind` | Whether the match was exact, by prefix, or similar. |
| `matching.matches[].similarity` | Similarity score assigned by the lookup. |
| `matching.method` | Search procedure used to resolve the supplied identifiers, domains, or name. |
| `max_results` | Requested total result limit across pages, when applicable. |
| `next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination` | Page continuation and cumulative allowance. Unknown legacy state is null. |
| `pagination.max_results` | Requested total result limit across pages, when applicable. |
| `pagination.next_cursor` | Opaque continuation token for the same query. Null marks the end. |
| `pagination.result_limit_reached` | Whether the result limit stopped pagination. |
| `pagination.returned_count` | Number of records counted in the response page. |
| `records` | Entities resolved from the supplied names or identifiers. |
| `records[].binding_previews` | Sample qualified identifier bindings for the entity. |
| `records[].binding_previews[].currency` | Currency qualifier of the specific identifier binding. |
| `records[].binding_previews[].effective_from` | Start of the validity interval. |
| `records[].binding_previews[].effective_to` | Exclusive end of the validity interval when known. |
| `records[].binding_previews[].entity_id` | Clifton identifier for the entity. |
| `records[].binding_previews[].exchange` | Exchange qualifier of the specific identifier binding. |
| `records[].binding_previews[].identifiers` | Identifier values keyed by namespace. Available keys depend on the entity or binding. |
| `records[].binding_previews[].identifiers.BEA:series_id` | Observed BEA economic series identifier. |
| `records[].binding_previews[].identifiers.BLS:series_id` | Observed BLS economic series identifier. |
| `records[].binding_previews[].identifiers.CENSUS:series_id` | Observed CENSUS economic series identifier. |
| `records[].binding_previews[].identifiers.FRED:series_id` | Observed FRED economic series identifier. |
| `records[].binding_previews[].identifiers.TREASURY:series_id` | Observed TREASURY economic series identifier. |
| `records[].binding_previews[].identifiers.WORLDBANK:series_id` | Observed WORLDBANK economic series identifier. |
| `records[].binding_previews[].identifiers.asset_id` | Identifier for the referenced asset. |
| `records[].binding_previews[].identifiers.bea:series_id` | Observed BEA economic series identifier. |
| `records[].binding_previews[].identifiers.bls:series_id` | Observed BLS economic series identifier. |
| `records[].binding_previews[].identifiers.bond_reference_issuer_key` | Issuer key for a bond reference record. |
| `records[].binding_previews[].identifiers.census:series_id` | Observed CENSUS economic series identifier. |
| `records[].binding_previews[].identifiers.cik` | SEC Central Index Key. |
| `records[].binding_previews[].identifiers.class_id` | SEC share class identifier. |
| `records[].binding_previews[].identifiers.composite_figi` | Composite Financial Instrument Global Identifier. |
| `records[].binding_previews[].identifiers.currency_code` | Standard code identifying a currency associated with the entity or binding. |
| `records[].binding_previews[].identifiers.economic_series_id` | Key usable with the economic series lookup for the associated indicator. |
| `records[].binding_previews[].identifiers.figi` | Financial Instrument Global Identifier. |
| `records[].binding_previews[].identifiers.fred:series_id` | Observed FRED economic series identifier. |
| `records[].binding_previews[].identifiers.lei` | Legal Entity Identifier. |
| `records[].binding_previews[].identifiers.muni_documents_issuer_num` | Issuer number used for municipal disclosure documents. |
| `records[].binding_previews[].identifiers.registrant_cik` | SEC Central Index Key of the fund registrant. |
| `records[].binding_previews[].identifiers.sedol` | Stock Exchange Daily Official List identifier. |
| `records[].binding_previews[].identifiers.series_id` | SEC series identifier. |
| `records[].binding_previews[].identifiers.share_class_figi` | Share class Financial Instrument Global Identifier. |
| `records[].binding_previews[].identifiers.ticker` | Trading symbol. |
| `records[].binding_previews[].identifiers.treasury:series_id` | Observed TREASURY economic series identifier. |
| `records[].binding_previews[].identifiers.worldbank:series_id` | Observed WORLDBANK economic series identifier. |
| `records[].binding_previews[].label` | Display label of the recorded classification or fact. |
| `records[].binding_previews[].observed_at` | Time this fact was observed. |
| `records[].binding_previews[].security_kind` | Kind of financial instrument covered by the binding. |
| `records[].binding_previews[].share_class` | Share designation that qualifies the identifier. |
| `records[].binding_previews[].temporal_scope` | Whether the binding is valid over time or tied to a snapshot. |
| `records[].binding_previews[].withdrawn_at` | Time the previously published identity information was withdrawn. |
| `records[].bindings_complete` | Whether the binding previews include every relevant binding. |
| `records[].country` | Country recorded for the matched entity. |
| `records[].display_name` | Name chosen for use in client displays. |
| `records[].effective_from` | Start of the validity interval. |
| `records[].effective_to` | Exclusive end of the validity interval when known. |
| `records[].entity_id` | Clifton identifier for the entity. |
| `records[].entity_kind` | Type of entity such as a company, fund, or agency. |
| `records[].identifiers` | Identifier values keyed by namespace. Available keys depend on the entity or binding. |
| `records[].identifiers.BEA:series_id` | Observed BEA economic series identifier. |
| `records[].identifiers.BLS:series_id` | Observed BLS economic series identifier. |
| `records[].identifiers.CENSUS:series_id` | Observed CENSUS economic series identifier. |
| `records[].identifiers.FRED:series_id` | Observed FRED economic series identifier. |
| `records[].identifiers.TREASURY:series_id` | Observed TREASURY economic series identifier. |
| `records[].identifiers.WORLDBANK:series_id` | Observed WORLDBANK economic series identifier. |
| `records[].identifiers.asset_id` | Identifier for the referenced asset. |
| `records[].identifiers.bea:series_id` | Observed BEA economic series identifier. |
| `records[].identifiers.bls:series_id` | Observed BLS economic series identifier. |
| `records[].identifiers.bond_reference_issuer_key` | Issuer key for a bond reference record. |
| `records[].identifiers.census:series_id` | Observed CENSUS economic series identifier. |
| `records[].identifiers.cik` | SEC Central Index Key. |
| `records[].identifiers.class_id` | SEC share class identifier. |
| `records[].identifiers.composite_figi` | Composite Financial Instrument Global Identifier. |
| `records[].identifiers.currency_code` | Standard code identifying a currency associated with the entity or binding. |
| `records[].identifiers.economic_series_id` | Key usable with the economic series lookup for the associated indicator. |
| `records[].identifiers.figi` | Financial Instrument Global Identifier. |
| `records[].identifiers.fred:series_id` | Observed FRED economic series identifier. |
| `records[].identifiers.lei` | Legal Entity Identifier. |
| `records[].identifiers.muni_documents_issuer_num` | Issuer number used for municipal disclosure documents. |
| `records[].identifiers.registrant_cik` | SEC Central Index Key of the fund registrant. |
| `records[].identifiers.sedol` | Stock Exchange Daily Official List identifier. |
| `records[].identifiers.series_id` | SEC series identifier. |
| `records[].identifiers.share_class_figi` | Share class Financial Instrument Global Identifier. |
| `records[].identifiers.ticker` | Trading symbol. |
| `records[].identifiers.treasury:series_id` | Observed TREASURY economic series identifier. |
| `records[].identifiers.worldbank:series_id` | Observed WORLDBANK economic series identifier. |
| `records[].legal_name` | Registered name of the organization. |
| `records[].matched_name` | Name or identifier that accounted for the identity match. |
| `records[].matched_name_fact` | Name fact that accounts for the match. |
| `records[].matched_name_fact.effective_from` | Start of the validity interval. |
| `records[].matched_name_fact.effective_to` | Exclusive end of the validity interval when known. |
| `records[].matched_name_fact.name` | Name supplied for this record. |
| `records[].matched_name_fact.withdrawn_at` | Time the previously published identity information was withdrawn. |
| `records[].withdrawn_at` | Time the previously published identity information was withdrawn. |
| `reference` | Unique public citation URLs on this page. |
| `result_limit_reached` | Whether the result limit stopped pagination. |
| `returned_count` | Number of records counted in the response page. |

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `lookup` v1 | `records[].entity_kind` | `company`, `fund`, `issuer`, `fund_series`, `government`, `agency`, `central_bank`, `municipality`, `index`, `currency`, `commodity`, `economic_series`, `source_issuer`, `security`, `digital_asset` |
| `lookup` v1 | `records[].binding_previews[].security_kind` | `equity`, `bond`, `fund_class`, `other` |
| `lookup` v1 | `records[].binding_previews[].temporal_scope` | `effective`, `current` |
| `lookup` v1 | `matching.method` | `entity_lexical/v1` |
| `lookup` v1 | `matching.matches[].match_kind` | `exact`, `prefix`, `similar` |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Find Apple's Clifton entity ID by ticker

```json
{"scope":"entities","version":1,"request":{"type":"lookup","identifiers":[{"kind":"ticker","value":"AAPL"}],"open_bindings_only":true,"page_size":1}}
```

Illustrative response excerpt.

```json
{
  "records": [
    {
      "entity_id": "3d7817a3-cbe2-5809-ab0d-17bfe440d374",
      "entity_kind": "company",
      "display_name": "Apple Inc."
    }
  ]
}
```

### Find companies and issuers whose names start with Apple

```json
{"scope":"entities","version":1,"request":{"type":"lookup","query":"Apple","mode":"prefix","page_size":3}}
```

Illustrative response excerpt.

```json
{
  "records": [
    {
      "entity_id": "3d7817a3-cbe2-5809-ab0d-17bfe440d374",
      "entity_kind": "company",
      "display_name": "Apple Inc."
    }
  ]
}
```

### Look up an entity by CIK

```json
{"scope":"entities","version":1,"request":{"type":"lookup","identifiers":[{"kind":"cik","value":"320193"}]}}
```

Illustrative response excerpt.

```json
{
  "records": [
    {
      "entity_id": "3d7817a3-cbe2-5809-ab0d-17bfe440d374",
      "entity_kind": "company",
      "display_name": "Apple Inc."
    }
  ]
}
```
