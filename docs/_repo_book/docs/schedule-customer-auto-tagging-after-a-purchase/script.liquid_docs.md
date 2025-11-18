# script.liquid

## File Metadata

- **Path**: `docs/schedule-customer-auto-tagging-after-a-purchase/script.liquid`
- **Type**: Liquid Template
- **Size**: 2445 bytes (72 lines, ~313 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.topic contains "shopify/orders/" %}
  {% if event.preview %}
    {% action "event" %}
      {
        "topic": "user/autotag/customer",
        "data": {
          "order_id": 1234567890,
          "customer_tag": "sample"
        },
        "run_at": {{ "now" | date: "%s" | plus: 2592000 | json }}
      }
    {% endaction %}
  {% else %}
    {% for line_item in order.line_items %}
      {% assign product_tags = line_item.product.tags | split: ", " %}
      {% for product_tag in product_tags %}
        {% assign product_tag_parts = product_tag | split: " " %}
        {% unless product_tag_parts[0] == options.autotag_prefix__required %}
          {% continue %}
        {% endunless %}

        {% assign tag = product_tag_parts[1] %}
        
        {% assign tag_at_string = product_tag | remove_first: options.autotag_prefix__required | remove_first: " " | remove_first: tag | remove_first: " " %}
        {% assign tag_at = tag_at_string | date: "%s" | times: 1 %}

        {% assign tag_at_month = ends_at_string | date: "%-m" | times: 1 %}
        {% assign now_month = "now" | date: "%-m" | times: 1 %}
        {% if now_month > ends_at_month %}
          {% assign next_year = "now" | date: "%Y" | plus: 1 %}
          {% assign tag_at = tag_at | date: "-%m-%dT%T%:z" | prepend: next_year | date: "%s" | times: 1 %}
        {% endif %}

        {% action "event" %}
          {
            "topic": "user/autotag/customer",
            "data": {
              "order_id": {{ order.id | json }},
              "customer_tag": {{ tag | json }}
            },
            "run_at": {{ tag_at | json }}
          }
        {% endaction %}
      {% endfor %}
    {% endfor %}
  {% endif %}
{% elsif event.topic == "user/autotag/customer" %}
  {% assign order = shop.orders[event.data.order_id] %}
  {% if event.preview or order.financial_status == "paid" %}
    {% capture query %}
      mutation {
        tagsAdd(
          id: {% if event.preview %}"gid://shopify/Customer/1234567890"{% else %}{{ order.customer.admin_graphql_api_id | json }}{% endif %}
          tags: {{ event.data.customer_tag | json }}
        ) {
          node {
            id
          }
          userErrors {
            field
            message
          }
        }
      }
    {% endcapture %}

    {% action "shopify" query %}
  {% else %}
    {"log": "Order is {{ order.financial_status }}; skipping tagging"}
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 72 lines of code.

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
