# script.liquid

## File Metadata

- **Path**: `docs/send-a-pdf-when-an-order-is-sent-to-mechanic/script.liquid`
- **Type**: Liquid Template
- **Size**: 1401 bytes (50 lines, ~171 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  Preferred option order:

  {{ options.email_subject__required }}
  {{ options.email_body__multiline_required }}
  {{ options.pdf_attachment_filename__required }}
  {{ options.pdf_html_template__code_multiline_required }}
{% endcomment %}

{% if event.preview %}
  {% capture order_json %}
    {
      "email": "customer@example.com"
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% if event.topic == "mechanic/user/order" or event.preview %}
  {% assign orders = array %}
  {% assign orders[0] = order %}
{% endif %}

{% comment %} 
  If this event topic is mechanic/user/orders the environment variable orders
  will already exist
{% endcomment %}

{% for order in orders %}
  {% if order.email != blank %}
    {% action "email" %}
      {
        "to": {{ order.email | json }},
        "subject": {{ options.email_subject__required | strip | json }},
        "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }},
        "attachments": {
          {{ options.pdf_attachment_filename__required | json }}: {
            "pdf": {
              "html": {{ options.pdf_html_template__code_multiline_required | json }}
            }
          }
        }
      }
    {% endaction %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 50 lines of code.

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
