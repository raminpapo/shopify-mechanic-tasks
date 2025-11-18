# script.liquid

## File Metadata

- **Path**: `docs/report-toaster-pirateship-integration/script.liquid`
- **Type**: Liquid Template
- **Size**: 1604 bytes (49 lines, ~198 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  An opinion about option order
  {{ options.email_subject__required }}
  {{ options.order_name_column__required }}
  {{ options.prepend_pound_sign_to_order_name__boolean }}
  {{ options.shipping_cost_column__required }}
{% endcomment %}

{% assign updates = array %}

{% if event.preview %}
  {% assign update = hash %}
  {% assign update["name"] = "#1234" %}
  {% assign update["shipping_cost"] = 1.23 %}
  {% assign updates[updates.size] = update %}
  {% assign email = hash %}
  {% assign email["subject"] = options.email_subject__required %}
{% endif %}

{% if email.subject == options.email_subject__required %}
  {% for attachment in email.attachments %}
    {% assign shipments = attachment.content | decode_base64 | parse_csv: headers: true %}
      {% for shipment in shipments %}
        {% assign order_name = shipment[options.order_name_column__required] %}
        {% assign shipping_cost = shipment[options.shipping_cost_column__required] %}

        {% if order_name != blank %}
          {% if options.prepend_pound_sign_to_order_name__boolean %}
            {% assign order_name = order_name | prepend: "#" %}
          {% endif %}
          {% assign update = hash %}
          {% assign update["name"] = order_name %}
          {% assign update["shipping_cost"] = shipping_cost %}  
          {% assign updates[updates.size] = update %}
        {% endif %}

      {% endfor %}
  {% endfor %}
{% endif %}

{% if updates != empty %}
  {% action "report_toaster" %}
    {
      "operation": "update",
      "Order": {{ updates | json }}
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 49 lines of code.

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
