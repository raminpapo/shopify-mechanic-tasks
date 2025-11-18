# script.liquid

## File Metadata

- **Path**: `docs/email-customers-when-created/script.liquid`
- **Type**: Liquid Template
- **Size**: 900 bytes (30 lines, ~120 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer_qualifies = false %}

{% if options.required_customer_tag == blank %}
  {% assign customer_qualifies = true %}
{% else %}
  {% assign customer_tags = customer.tags | split: ", " %}
  {% if customer_tags contains options.required_customer_tag %}
    {% assign customer_qualifies = true %}
  {% endif %}
{% endif %}

{% if customer.email == blank %}
  {% assign customer_qualifies = false %}
{% endif %}

{% if event.preview or customer_qualifies %}
  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ customer.email | default: "customer@example.com" | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }},
        "subject": {{ options.email_subject__required | json }},
        "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }}
      }
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 30 lines of code.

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
