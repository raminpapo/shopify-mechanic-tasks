# script.liquid

## File Metadata

- **Path**: `docs/catalog-update-email/script.liquid`
- **Type**: Liquid Template
- **Size**: 592 bytes (28 lines, ~91 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign verb = event.topic | split: "/" | last %}

{% capture email_subject %}Product {{ product.id }} {{ verb }}d{% endcapture %}

{% capture email_body %}
Hello,

A product was just {{ verb }}d. Here's what we know:

{{ product | json }}

Thanks,

-Mechanic (for {{ shop.name }})
{% endcapture %}

{
  "action": {
    "type": "email",
    "options": {
      "to": {{ options.recipient_email__required_email | json }},
      "subject": {{ email_subject | json }},
      "body": {{ email_body | strip | newline_to_br | json }},
      "from_display_name": {{ shop.name | json }}
    }
  }
}

```

## High-Level Overview

Source file containing 28 lines of code.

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
