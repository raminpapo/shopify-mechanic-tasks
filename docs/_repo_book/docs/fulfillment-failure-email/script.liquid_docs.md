# script.liquid

## File Metadata

- **Path**: `docs/fulfillment-failure-email/script.liquid`
- **Type**: Liquid Template
- **Size**: 1255 bytes (34 lines, ~151 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview or fulfillment_event.status == "failure" %}
  {% capture email_subject %}
    Fulfillment failed for order #{% if event.preview %}12345{% else %}{{ fulfillment_event.order.order_number }}{% endif %}
  {% endcapture %}

  {% capture email_body %}
    Hello,

    {% if event.preview %}FedEx{% else %}{{ fulfillment_event.fulfillment.tracking_company }}{% endif %} has reported a fulfillment failure for order #{% if event.preview %}12345{% else %}{{ fulfillment_event.order.order_number }}{% endif %}. Here's the message they included:

    {% if fulfillment_event.message != blank %}> {{ fulfillment_event.message }}{% else %}(no message){% endif %}

    View this order's details in Shopify:

    https://{{ shop.myshopify_domain }}/admin/orders/{% if event.preview %}1234567890{% else %}{{ fulfillment_event.order.id }}{% endif %}

    Thanks,

    - Mechanic, for {{ shop.name }}
  {% endcapture %}

  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ options.email_recipient__required | json }},
        "subject": {{ email_subject | unindent | json }},
        "body": {{ email_body | unindent | newline_to_br | json }},
        "from_display_name": {{ shop.name | json }}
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
