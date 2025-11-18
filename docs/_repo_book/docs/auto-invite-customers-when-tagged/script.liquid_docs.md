# script.liquid

## File Metadata

- **Path**: `docs/auto-invite-customers-when-tagged/script.liquid`
- **Type**: Liquid Template
- **Size**: 1367 bytes (47 lines, ~182 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customers = array %}

{% if event.preview %}
  {% assign customers[0] = hash %}
  {% assign customers[0]["id"] = 1234567890 %}
{% elsif event.topic contains "shopify/customers/" %}
  {% assign customer_qualifies = true %}

  {% assign customer_tags = customer.tags | split: ", " %}
  {% assign tag = options.tag_to_watch_for__required %}

  {% if options.ignore_tag_case__boolean %}
    {% assign customer_tags = customer.tags | downcase | split: ", " %}
    {% assign tag = tag | downcase %}
    {% unless customer_tags contains tag %}
      {% assign customer_qualifies = false %}
    {% endunless %}
  {% else %}
    {% unless customer_tags contains tag %}
      {% assign customer_qualifies = false %}
    {% endunless %}
  {% endif %}

  {% if customer.state != "disabled" %}
    {% assign customer_qualifies = false %}
  {% endif %}

  {% if customer_qualifies %}
    {% assign customers[customers.size] = customer %}
  {% endif %}
{% endif %}

{% for customer in customers %}
  {% action "shopify" %}
    [
      "post",
      "/admin/customers/{{ customer.id | json }}/send_invite.json",
      {
        "customer_invite": {
          "subject": {{ options.invitation_email_subject__required | json }},
          "custom_message": {{ options.invitation_email_body__multiline_required | json }}
        }
      }
    ]
  {% endaction %}
{% endfor %}

```

## High-Level Overview

Source file containing 47 lines of code.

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
