# script.liquid

## File Metadata

- **Path**: `docs/auto-complete-new-draft-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 503 bytes (26 lines, ~59 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign payment_pending = true %}
{% if options.mark_new_orders_as_fully_paid__boolean %}
  {% assign payment_pending = false %}
{% endif %}

{% action "shopify" %}
  mutation {
    draftOrderComplete(
      id: {{ draft_order.admin_graphql_api_id | json }}
      paymentPending: {{ payment_pending | json }}
    ) {
      draftOrder {
        order {
          id
          name
          fullyPaid
        }
      }
      userErrors {
        field
        message
      }
    }
  }
{% endaction %}

```

## High-Level Overview

Source file containing 26 lines of code.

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
