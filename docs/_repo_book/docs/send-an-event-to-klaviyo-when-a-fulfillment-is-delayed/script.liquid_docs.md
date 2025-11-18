# script.liquid

## File Metadata

- **Path**: `docs/send-an-event-to-klaviyo-when-a-fulfillment-is-delayed/script.liquid`
- **Type**: Liquid Template
- **Size**: 1339 bytes (42 lines, ~148 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if options.test_mode__boolean or event.preview %}
  {% capture order_json %}
    {
      "name": "#1234",
      "email": "customer@example.com",
      "fulfillments": [
        {
          "shipment_status": {{ options.qualifying_fulfillment_statuses__array_required[0] | json }}
        }
      ]
    }
  {% endcapture %}
  {% assign order = order_json | parse_json %}
{% else %}
  {% assign order = order.reload %}
{% endif %}

{% assign fulfillments_qualify = false %}

{% for fulfillment in order.fulfillments %}
  {% if options.qualifying_fulfillment_statuses__array_required contains fulfillment.shipment_status %}
    {% assign fulfillments_qualify = true %}
  {% endif %}
{% endfor %}

{% if fulfillments_qualify %}
  {% assign klaviyo_data = hash %}
  {% assign klaviyo_data["token"] = options.klaviyo_api_token__required %}
  {% assign klaviyo_data["event"] = options.klaviyo_event_name__required %}
  {% assign klaviyo_data["customer_properties"] = hash %}
  {% assign klaviyo_data["customer_properties"]["$email"] = order.email %}
  {% assign klaviyo_data["properties"] = hash %}
  {% assign klaviyo_data["properties"]["order_name"] = order.name %}

  {% action "http" %}
    {
      "method": "get",
      "url": "https://a.klaviyo.com/api/track?data={{ klaviyo_data | json | base64 }}"
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 42 lines of code.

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
