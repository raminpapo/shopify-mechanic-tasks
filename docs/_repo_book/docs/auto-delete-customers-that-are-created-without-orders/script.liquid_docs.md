# script.liquid

## File Metadata

- **Path**: `docs/auto-delete-customers-that-are-created-without-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 652 bytes (24 lines, ~96 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign delete_customer = false %}

{% if customer.orders.first == nil %}
  {% log "Customer has no orders" %}
  {% assign delete_customer = true %}
{% endif %}

{% if options.ignore_customers_having_this_tag != blank %}
  {% assign customer_tags = customer.tags | split: ", " %}
  {% if customer_tags contains options.ignore_customers_having_this_tag %}
    {% log "Customer had a whitelisted tag; ignoring" %}
    {% assign delete_customer = false %}
  {% endif %}
{% endif %}

{% if event.preview or delete_customer %}
  {% action "shopify" %}
    [
      "delete",
      ["customer", {{ customer.id | json }}]
    ]
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 24 lines of code.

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
