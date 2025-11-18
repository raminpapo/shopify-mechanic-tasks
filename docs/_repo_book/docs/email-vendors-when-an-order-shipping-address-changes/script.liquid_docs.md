# script.liquid

## File Metadata

- **Path**: `docs/email-vendors-when-an-order-shipping-address-changes/script.liquid`
- **Type**: Liquid Template
- **Size**: 2684 bytes (75 lines, ~344 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  Preferred option order:

  {{ options.vendors_and_email_addresses__required_keyval }}
  {{ options.email_body__required_multiline }}
  {{ options.email_subject__required }}
{% endcomment %}

{% capture cache_key %}order-address-{{ order.id }}{% endcapture %}

{% if event.preview %}
  {% capture order_json %}
    {
      "shipping_address": {
        "address1": {{ shop.address1 | json }},
        "address2": {{ shop.address2 | json }},
        "city": {{ shop.city | json }},
        "company": {{ shop.name | json }},
        "country_code": {{ shop.country_code | json }},
        "first_name": {{ shop.shop_owner | split: " " | first | json }},
        "last_name": {{ shop.shop_owner | split: " " | last | json }},
        "phone": {{ shop.phone | json }},
        "province_code": {{ shop.province_code | json }},
        "zip": {{ shop.zip | json }}
      },
      "line_items": [
        {% assign pair = options.vendors_and_email_addresses__required_keyval.first %}

        {
          "vendor": {{ pair[0] | json }}
        }
      ]
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% if event.topic == "shopify/orders/updated" %}
  {% if event.preview != true and cache[cache_key] == nil %}
    {"log": "No cached address on file for this order; not sending an email"}
  {% elsif event.preview != true and order.shipping_address == cache[cache_key] %}
    {"log": "Address did not change; not sending an email"}
  {% else %}
    {% assign order_vendors = order.line_items | map: "vendor" | uniq %}

    {% for order_vendor in order_vendors %}
      {% assign vendor_email_sent = false %}
      {% assign vendor_email = options.vendors_and_email_addresses__required_keyval[order_vendor] %}

      {% if vendor_email != blank %}
        {% assign vendor_email_sent = true %}

        {% action "email" %}
          {
            "to": {{ vendor_email | json }},
            "subject": {{ options.email_subject__required | json }},
            "body": {{ options.email_body__required_multiline | newline_to_br | json }},
            "reply_to": {{ shop.customer_email | json }},
            "from_display_name": {{ shop.name | json }}
          }
        {% endaction %}
      {% endif %}

      {% if vendor_email_sent == false %}
        {"log": {{ "Address changed, but no matching email was found for vendor " | append: order_vendor | append: "; not sending an email" | json }}}
      {% endif %}
    {% endfor %}
  {% endif %}
{% endif %}

{% if cache[cache_key] == nil or cache[cache_key] != order.shipping_address or event.preview %}
  {% action "cache", "set", cache_key, order.shipping_address %}
{% endif %}

```

## High-Level Overview

Source file containing 75 lines of code.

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
