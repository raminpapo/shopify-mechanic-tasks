# script.liquid

## File Metadata

- **Path**: `docs/download-and-email-a-file-to-a-customer-when-purchased/script.liquid`
- **Type**: Liquid Template
- **Size**: 928 bytes (33 lines, ~110 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture order_json %}
    {
      "line_items": [
        {
          "title": {{ options.required_line_item_title__required | json }}
        }
      ]
    }
  {% endcapture %}

  {% assign order = order_json | parse_json %}
{% endif %}

{% assign line_item_titles = order.line_items | map: "title" %}

{% if line_item_titles contains options.required_line_item_title__required %}
  {% action "email" %}
    {
      "to": {{ order.email | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__required_multiline | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }},
      "attachments": {
        {{ options.attachment_filename__required | json }}: {
          "url": {{ options.attachment_url__required | json }}
        }
      }
    }
  {% endaction %}
{% endif %}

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
