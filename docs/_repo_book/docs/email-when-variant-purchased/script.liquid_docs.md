# script.liquid

## File Metadata

- **Path**: `docs/email-when-variant-purchased/script.liquid`
- **Type**: Liquid Template
- **Size**: 716 bytes (26 lines, ~88 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture email_action %}
  {
    "action": {
      "type": "email",
      "options": {
        "to": {{ options.email_address__required | json }},
        "subject": {{ options.email_subject__required | json }},
        "body": {{ options.email_body__multiline_required | strip | newline_to_br | json }},
        "reply_to": {{ options.reply_to_email_address | json }},
        "from_display_name": {{ shop.name | json }}
      }
    }
  }
{% endcapture %}

{% if event.preview %}
  {{ email_action }}
{% else %}
  {% for line_item in order.line_items %}
    {% if line_item.variant_id == options.variant_id__number_required %}
      {{ email_action }}
      {% break %}
    {% endif %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 26 lines of code.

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
