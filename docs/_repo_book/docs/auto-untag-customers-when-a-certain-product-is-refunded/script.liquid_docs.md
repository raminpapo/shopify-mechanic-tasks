# script.liquid

## File Metadata

- **Path**: `docs/auto-untag-customers-when-a-certain-product-is-refunded/script.liquid`
- **Type**: Liquid Template
- **Size**: 1500 bytes (42 lines, ~163 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign refund = hash %}
  {% assign refund["refund_line_items"] = array %}
  {% assign refund["refund_line_items"][0] = hash %}
  {% assign refund["refund_line_items"][0]["line_item"] = hash %}
  {% assign refund["refund_line_items"][0]["line_item"]["product_id"] = options.product_ids__number_array_required.first %}
  {% assign refund["order"] = hash %}
  {% assign refund["order"]["customer"] = hash %}
  {% assign refund["order"]["customer"]["admin_graphql_api_id"] = "gid://shopify/Customer/1234567890" %}
  {% assign refund["order"]["customer"]["tags"] = options.customer_tag_to_remove__required %}
{% endif %}

{% assign refunded_product_ids = refund.refund_line_items | map: "line_item" | map: "product_id" %}

{% assign refund_qualifies = false %}

{% for product_id in options.product_ids__number_array_required %}
  {% if refunded_product_ids contains product_id %}
    {% assign refund_qualifies = true %}
    {% break %}
  {% endif %}
{% endfor %}

{% assign customer = refund.order.customer %}
{% assign customer_tags = refund.order.customer.tags | split: "," %}

{% if refund_qualifies and customer_tags contains options.customer_tag_to_remove__required %}
  {% action "shopify" %}
    mutation {
      tagsRemove(
        id: {{ customer.admin_graphql_api_id | json }}
        tags: {{ options.customer_tag_to_remove__required | json }}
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

Source file containing 42 lines of code.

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
