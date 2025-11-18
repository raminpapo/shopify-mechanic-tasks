# script.liquid

## File Metadata

- **Path**: `docs/auto-prefix-tracking-numbers-for-each-new-fulfillment/script.liquid`
- **Type**: Liquid Template
- **Size**: 984 bytes (34 lines, ~101 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign fulfillment = hash %}
  {% assign fulfillment["tracking_number"] = "1234567890" %}
  {% assign fulfillment["admin_graphql_api_id"] = "gid://shopify/Fulfillment/1234567890" %}
{% endif %}

{% if fulfillment.tracking_number == blank %}
  {"log": "This fullfilment has no tracking number; can't add a prefix"}
{% else %}
  {% action "shopify" %}
    mutation {
      fulfillmentTrackingInfoUpdate(
        fulfillmentId: {{ fulfillment.admin_graphql_api_id | json }}
        trackingInfoUpdateInput: {
          trackingDetails: {
            number: {{ fulfillment.tracking_number | prepend: options.tracking_number_prefix_to_add__required | json }}
          }
          notifyCustomer: {{ options.notify_customer__boolean | json }}
        }
      ) {
        fulfillment {
          trackingInfo {
            number
          }
        }
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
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
