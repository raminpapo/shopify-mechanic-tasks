# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-created-from-drafts/script.liquid`
- **Type**: Liquid Template
- **Size**: 1530 bytes (66 lines, ~206 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign order_qualifies = false %}

{% if order.source_name == "shopify_draft_order" %}
  {% assign order_qualifies = true %}
{% elsif order.source_name == "1830279" %}
  {% comment %}
    1830279 is the ID of the "Shopify Web" app. If we're seeing it here, it means that
    the order was created via the /admin area.
  {% endcomment %}

  {% capture query %}
    query {
      order(id: {{ order.admin_graphql_api_id | json }}) {
        app {
          name
        }
      }
    }
  {% endcapture %}

  {% assign result = query | shopify %}

  {% if event.preview %}
    {% capture result_json %}
      {
        "data": {
          "order": {
            "app": {
              "name": "Draft Orders"
            }
          }
        }
      }
    {% endcapture %}

    {% assign result = result_json | parse_json %}
  {% endif %}

  {% if result.data.order.app.name == "Draft Orders" %}
    {% assign order_qualifies = true %}
  {% else %}
    {% log message: "Order does not qualify",
        order_source_name: order.source_name,
        order_app_name: result.data.order.app.name %}
  {% endif %}
{% else %}
  {% log message: "Order does not qualify",
      order_source_name: order.source_name %}
{% endif %}

{% if order_qualifies %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ order.admin_graphql_api_id | json }}
        tags: {{ options.tag_to_add__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 66 lines of code.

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
