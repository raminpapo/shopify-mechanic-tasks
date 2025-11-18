# script.liquid

## File Metadata

- **Path**: `docs/set-a-default-tracking-number-for-new-fulfillments/script.liquid`
- **Type**: Liquid Template
- **Size**: 427 bytes (20 lines, ~44 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview or fulfillment.tracking_number == blank %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "update",
        [
          "order",
          {{ fulfillment.order_id | json }},
          "fulfillment",
          {{ fulfillment.id | json }}
        ],
        {
          "tracking_number": {{ options.default_tracking_number__required | json }}
        }
      ]
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 20 lines of code.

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
