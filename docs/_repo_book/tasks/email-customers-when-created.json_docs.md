# email-customers-when-created.json

## File Metadata

- **Path**: `tasks/email-customers-when-created.json`
- **Type**: JSON
- **Size**: 1967 bytes (23 lines, ~235 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to send a quick welcome email to customers, when they sign up or are otherwise created in your shop. Optionally, filter by customer tag to only send welcome emails to certain customers.\n\nThis task will send out your email to any customer when their account is created. This can happen when a customer signs themselves up, when you create their customer record within the store, when a new customer places an order, or for any other reason that a customer record is created.",
  "halt_action_run_sequence_on_error": false,
  "name": "Email customers when created",
  "online_store_javascript": null,
  "options": {
    "required_customer_tag": null,
    "email_subject__required": null,
    "email_body__multiline_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign customer_qualifies = false %}\n\n{% if options.required_customer_tag == blank %}\n  {% assign customer_qualifies = true %}\n{% else %}\n  {% assign customer_tags = customer.tags | split: \", \" %}\n  {% if customer_tags contains options.required_customer_tag %}\n    {% assign customer_qualifies = true %}\n  {% endif %}\n{% endif %}\n\n{% if customer.email == blank %}\n  {% assign customer_qualifies = false %}\n{% endif %}\n\n{% if event.preview or customer_qualifies %}\n  {\n    \"action\": {\n      \"type\": \"email\",\n      \"options\": {\n        \"to\": {{ customer.email | default: \"customer@example.com\" | json }},\n        \"reply_to\": {{ shop.customer_email | json }},\n        \"from_display_name\": {{ shop.name | json }},\n        \"subject\": {{ options.email_subject__required | json }},\n        \"body\": {{ options.email_body__multiline_required | strip | newline_to_br | json }}\n      }\n    }\n  }\n{% endif %}",
  "subscriptions": [
    "shopify/customers/create"
  ],
  "subscriptions_template": "shopify/customers/create",
  "tags": [
    "Customers",
    "Email"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Email customers when created". 

## Detailed Analysis

**JSON Structure:**

- `docs`: string
- `halt_action_run_sequence_on_error`: boolean
- `name`: string
- `online_store_javascript`: object
- `options`: object
- `order_status_javascript`: object
- `perform_action_runs_in_sequence`: boolean
- `script`: string
- `subscriptions`: Array
- `subscriptions_template`: string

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
