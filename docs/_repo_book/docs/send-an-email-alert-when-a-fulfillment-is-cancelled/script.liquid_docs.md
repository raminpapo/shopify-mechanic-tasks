# script.liquid

## File Metadata

- **Path**: `docs/send-an-email-alert-when-a-fulfillment-is-cancelled/script.liquid`
- **Type**: Liquid Template
- **Size**: 724 bytes (21 lines, ~95 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign fulfillment_qualifies = false %}
{% assign cache_key = task.id | append: fulfillment.id | sha256 %}

{% if fulfillment.status == "cancelled" and cache[cache_key] == blank %}
  {% assign fulfillment_qualifies = true %}
{% endif %}

{% if event.preview or fulfillment_qualifies %}
  {% action "email" %}
    {
      "to": {{ options.email_recipient__email_required | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}

  {% action "cache", "set", cache_key, true %}
{% endif %}

```

## High-Level Overview

Source file containing 21 lines of code.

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
