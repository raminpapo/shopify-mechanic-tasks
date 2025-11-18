# script.liquid

## File Metadata

- **Path**: `docs/send-an-email-alert-when-an-incoming-canadian-order-has-an-unsupported-fsa/script.liquid`
- **Type**: Liquid Template
- **Size**: 1212 bytes (33 lines, ~170 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["shipping_address"] = hash %}
  {% assign order["shipping_address"]["name"] = "#1234" %}
  {% assign order["shipping_address"]["zip"] = "XXX123" %}
{% endif %}

{% assign supported_fsa_values = options.supported_fsa_values__required_array %}
{% assign order_fsa = order.shipping_address.zip | slice: 0, 3 %}

{% if supported_fsa_values contains order_fsa %}
  {% assign order_disqualified = false %}
  {% log %}
    {{ "The FSA (" | append: order_fsa | append: ") for order: " | append: order.name | append: " is on the supported list, and should be in our delivery area." | json }}
  {% endlog %}
{% else %}
  {% assign order_disqualified = true %}
{% endif %}

{% if order_disqualified %}
  {% action "email" %}
  {
    "to": {{ options.email_recipients__required | json }},
    "subject": {{ options.email_subject__required | strip | json }},
    "body": {{ options.email_body__required_multiline | newline_to_br | strip | json }},
    "reply_to": {{ shop.customer_email | json }},
    "from_display_name": {{ shop.name | json }}
  }
  {% endaction %}
{% endif %}

{% log order_fsa: order_fsa, supported_fsa_values: supported_fsa_values %}

```

## High-Level Overview

Source file containing 33 lines of code.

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
