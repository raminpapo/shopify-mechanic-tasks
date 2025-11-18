# script.liquid

## File Metadata

- **Path**: `docs/schedule-product-status-to-active/script.liquid`
- **Type**: Liquid Template
- **Size**: 1265 bytes (43 lines, ~156 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign time_format = "%Y-%B-%d %I%p" %}
{% assign now_time = "now" | date: time_format %}
{% assign active_time = options.date_and_hour_to_become_active__required | date: time_format %}

{% assign products = array %}

{% if event.preview %}
  {% assign products[0] = '{"admin_graphql_api_id": "gid://shopify/Product/1234567890"}' | parse_json %}
{% else %}
  {% for product_id in options.product_ids__array_number_required %}
    {% assign products[products.size] = shop.products[product_id] %}
  {% endfor %}
{% endif %}

{% log %}
  {
    "now": {{ now_time | json }},
    "active_time": {{ active_time | json }},
    "product_ids": {{ options.product_ids__array_number_required | json }},
    "product_handles": {{ products | map: "handle" | json }}
  }
{% endlog %}

{% if now_time >= active_time or event.preview %}
  {% for product in products %}
    {% unless product.status == "active" %}
      {% action "shopify" %}
        mutation {
          productChangeStatus(
              productId: {{ product.admin_graphql_api_id | json }}
              status: ACTIVE
          ) {
            userErrors {
              field
              message
            }
          }
        }
      {% endaction %}   
    {% endunless %} 
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 43 lines of code.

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
