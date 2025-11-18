# script.liquid

## File Metadata

- **Path**: `docs/email-someone-specific-based-on-a-new-orders-customer-tags/script.liquid`
- **Type**: Liquid Template
- **Size**: 867 bytes (25 lines, ~112 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer_tags = order.customer.tags | downcase | split: ", " %}

{% assign email_recipients = array %}

{% for keyval in options.customer_tags_and_assigned_email_recipients__keyval_required %}
  {% assign assigned_tag = keyval[0] | downcase %}
  {% assign assigned_email = keyval[1] %}

  {% if customer_tags contains assigned_tag %}
    {% assign email_recipients[email_recipients.size] = assigned_email %}
  {% endif %}
{% endfor %}

{% if event.preview or email_recipients != empty %}
  {% action "email" %}
    {
      "to": {{ email_recipients | join: ", " | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__required_multiline | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 25 lines of code.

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
