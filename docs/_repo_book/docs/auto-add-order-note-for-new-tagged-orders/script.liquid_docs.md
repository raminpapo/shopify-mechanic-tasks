# script.liquid

## File Metadata

- **Path**: `docs/auto-add-order-note-for-new-tagged-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 1020 bytes (39 lines, ~127 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign required_tag_downcased = options.required_order_tag__required | downcase %}

{% if event.preview %}
  {% capture order_json %}
    {
      "note": "An existing order note",
      "name": "#9999",
      "admin_graphql_api_id": "gid:\/\/shopify\/Order\/1234567890",
      "tags": {{ options.required_order_tag__required | json }}
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign tags_downcased = order.tags | downcase | split: ", " %}

{% if tags_downcased contains required_tag_downcased %}
  {% assign note = order.note | append: newline | append: newline | append: options.order_note_to_add__required_multiline | strip %}

  {% action "shopify" %}
    mutation {
      orderUpdate(
        input: {
          id: {{ order.admin_graphql_api_id | json }}
          note: {{ note | json }}
        }
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% else %}
  {% log order_tags: order.tags %}
{% endif %}

```

## High-Level Overview

Source file containing 39 lines of code.

## Detailed Analysis

Detailed analysis varies by file type. See source code above for full content.

## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

Usage depends on the project context. See related files for integration examples.

## Dependencies and Related Files

No explicit dependencies detected.

## Security and Performance Notes

No obvious security concerns detected in automated scan.

## Testing and Validation

Testing should be performed according to project standards.
