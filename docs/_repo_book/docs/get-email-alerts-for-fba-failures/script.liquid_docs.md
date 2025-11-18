# script.liquid

## File Metadata

- **Path**: `docs/get-email-alerts-for-fba-failures/script.liquid`
- **Type**: Liquid Template
- **Size**: 934 bytes (34 lines, ~112 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign cache_key = "fulfillment-failure-email-sent-" | append: fulfillment.id %}
{% assign order_qualifies = false %}

{% if fulfillment.service == "amazon_marketplace_web" and fulfillment.status == "failure" and cache[cache_key] != true %}
  {% assign order_qualifies = true %}
{% endif %}

{% if order_qualifies or event.preview %}
  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ options.email_recipient__email_required | json }},
        "subject": {{ options.email_subject__required | json }},
        "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }}
      }
    }
  }

  {
    "action": {
      "type": "cache",
      "options": {
        "set": {
          "key": {{ cache_key | json }},
          "value": true
        }
      }
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 34 lines of code.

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
