# script.liquid

## File Metadata

- **Path**: `docs/email-your-customers-after-a-quiet-period-of-no-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 529 bytes (17 lines, ~64 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer = order.customer.reload %}

{% if event.preview or customer.last_order_id == order.id %}
  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ customer.email | default: "customer@example.com" | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }},
        "subject": {{ options.subject__required | json }},
        "body": {{ options.body__multiline_required | strip | newline_to_br | json }}
      }
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 17 lines of code.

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
