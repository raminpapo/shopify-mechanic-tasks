# script.liquid

## File Metadata

- **Path**: `docs/automatically-send-account-invite-to-new-customers/script.liquid`
- **Type**: Liquid Template
- **Size**: 655 bytes (25 lines, ~71 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer = customer.reload %}

{% assign customer_qualifies = false %}
{% if customer.state == "disabled" and customer.email != blank %}
  {% assign customer_qualifies = true %}
{% endif %}

{% if event.preview or customer_qualifies %}
  {
    "action": {
      "type": "shopify",
      "options": [
        "post",
        "/admin/customers/{{ customer.id }}/send_invite.json",
        {
          "customer_invite": {
            "subject": {{ options.invitation_email_subject__required | json }},
            "custom_message": {{ options.invitation_email_body__multiline_required | json }}
          }
        }
      ]
    }
  }
{% endif %}

```

## High-Level Overview

Source file containing 25 lines of code.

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
