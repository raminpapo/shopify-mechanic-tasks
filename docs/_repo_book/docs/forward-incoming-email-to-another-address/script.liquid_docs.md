# script.liquid

## File Metadata

- **Path**: `docs/forward-incoming-email-to-another-address/script.liquid`
- **Type**: Liquid Template
- **Size**: 576 bytes (17 lines, ~77 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign attachments = hash %}
{% for attachment in email.attachments %}
  {% assign attachments[attachment.name] = hash %}
  {% assign attachments[attachment.name]["base64"] = attachment.content %}
{% endfor %}

{% action "email" %}
  {
    "to": {{ options.email_recipient__email_required | json }},
    "subject": {{ email.subject | json }},
    "body": {{ email.html_body | json }},
    "reply_to": {{ email.from | json }},
    "from_display_name": {{ email.from_name | append: " (via Mechanic)" | json }},
    "attachments": {{ attachments | json }}
  }
{% endaction %}

```

## High-Level Overview

Source file containing 17 lines of code.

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
