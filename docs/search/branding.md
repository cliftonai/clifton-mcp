# `branding` search scope

> Last verified: 2026-12-21. Live discovery is authoritative: if this page and a discovery response disagree, follow discovery. Your account may see fewer scopes.

[Search guide](../clifton_search.md#public-scope-catalog)

## What it covers

Company logos and brand colors by Clifton entity ID.

Use [entity lookup](entities.md) to resolve a company name, ticker, or domain to the ID required here.

## Operations

| Type | Versions | Purpose |
| --- | --- | --- |
| `logos` | [v1](#logos-v1) | Get logo variants and brand colors for Clifton `entity_ids`. |

Request paths are relative to `request`. Returns paths are relative to the response root. `[]` marks array elements and `*` marks a key that varies with the record.

Active records can include image variants and colors. Withdrawn records carry only the entity ID and suppression flag.

#### `logos` (v1)

| Field | Type | Required | Allowed values or limits | Meaning |
| --- | --- | --- | --- | --- |
| `page_size` | integer | No | 1–100. Default `100` | Maximum number of records to return in one response. |
| `cursor` | string or null | No | 1–4096 characters | Continuation token from the previous response. |
| `entity_ids` | array of strings | Yes | 1–100 items. Each item: UUID | Clifton entity IDs to match. |
| `include_withdrawn` | boolean | No | Default `false` | Withdrawals always return as `{entity_id, suppressed:true}`, regardless of this value. |

**Returns**

| Field | Meaning |
| --- | --- |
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

[Shared response fields](../clifton_search.md#shared-response-fields) for this operation include `as_of`, `max_results`, `next_cursor`, `pagination`, `pagination.max_results`, `pagination.next_cursor`, `pagination.result_limit_reached`, `pagination.returned_count`, `reference`, `result_limit_reached`, `returned_count`.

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
