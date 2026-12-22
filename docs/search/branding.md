# `branding` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Company logos and brand colors by Clifton entity ID.

Use [entity lookup](entities.md) to resolve a company name, ticker, or domain to the ID required here.

## Operations

| Type | Versions |
| --- | --- |
| `logos` | [v1](#logos-v1) |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

The branding policy returns image variants and colors for active records. Withdrawn records carry only the entity ID and suppression flag.

#### `logos` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Requested page size. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `entity_ids` | array of strings | Yes | 1–100 items. Each item: UUID | Clifton entity IDs to match. |
| `include_withdrawn` | boolean | No | Default `false` | Withdrawals always return as `{entity_id, suppressed:true}`, regardless of this value. |

**Returns**

| Field | Meaning |
| --- | --- |
| `as_of` | Effective time of the service read. |
| `expires_at` | Time at which the returned logo URLs expire. |
| `logos` | Branding records with available image variants for the requested entities. |
| `logos[].accent_hex` | Accent brand color in hexadecimal when available. |
| `logos[].color_method` | Method used to select the brand colors. |
| `logos[].entity_id` | Clifton identifier for the entity. |
| `logos[].observed_at` | Time this fact was observed. |
| `logos[].primary_hex` | Primary brand color in hexadecimal when available. |
| `logos[].suppressed` | True for a withdrawn logo. Only the entity ID accompanies this flag. |
| `logos[].variants` | Available logo images by size. |
| `logos[].variants[].height` | Image height in pixels. |
| `logos[].variants[].size` | Variant key denoting which image dimensions are available. |
| `logos[].variants[].url` | Temporary URL for this logo size. |
| `logos[].variants[].width` | Image width in pixels. |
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

## Vocabularies

| Operation | Field | Values |
| --- | --- | --- |
| `logos` v1 | `logos[].variants[].size` | `low`, `medium`, `high` |

## Worked examples

Serialize each example body as the `request_json` string for `clifton_search`.

### Fetch Apple's logo and brand colors

```json
{"scope":"branding","version":1,"request":{"type":"logos","entity_ids":["3d7817a3-cbe2-5809-ab0d-17bfe440d374"]}}
```

Illustrative response excerpt. Each active record can include colors, and each image variant has a temporary URL.

```json
{
  "logos": [
    {
      "entity_id": "3d7817a3-cbe2-5809-ab0d-17bfe440d374",
      "variants": [
        {
          "size": "low",
          "width": 1,
          "height": 1
        },
        {
          "size": "medium",
          "width": 1,
          "height": 1
        },
        {
          "size": "high",
          "width": 1,
          "height": 1
        }
      ]
    }
  ]
}
```

If the logo is withdrawn, the record instead has this shape.

```json
{
  "logos": [
    {
      "entity_id": "3d7817a3-cbe2-5809-ab0d-17bfe440d374",
      "suppressed": true
    }
  ]
}
```
