# automatically-send-account-invite-to-new-customers.json

## File Metadata

- **Path**: `tasks/automatically-send-account-invite-to-new-customers.json`
- **Type**: JSON
- **Size**: 1909 bytes (23 lines, ~206 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task keeps an eye on customers as you create or import them in Shopify, and automatically sends account invitations to any customers that have an email address.\n\nThis task sends account invitations to newly-created customers, whether created/imported through the Shopify admin or through another app. It does not send invitation emails for customers without an email address, or to customers who've signed up via your online store. (Wondering about the 1-minute delay? It's because customers who sign themselves up aren't marked as such until a few seconds after their account is created. So, Mechanic waits a minute, just to be sure.)",
  "halt_action_run_sequence_on_error": false,
  "name": "Automatically send account invite to new customers",
  "online_store_javascript": null,
  "options": {
    "invitation_email_subject__required": null,
    "invitation_email_body__multiline_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign customer = customer.reload %}\n\n{% assign customer_qualifies = false %}\n{% if customer.state == \"disabled\" and customer.email != blank %}\n  {% assign customer_qualifies = true %}\n{% endif %}\n\n{% if event.preview or customer_qualifies %}\n  {\n    \"action\": {\n      \"type\": \"shopify\",\n      \"options\": [\n        \"post\",\n        \"/admin/customers/{{ customer.id }}/send_invite.json\",\n        {\n          \"customer_invite\": {\n            \"subject\": {{ options.invitation_email_subject__required | json }},\n            \"custom_message\": {{ options.invitation_email_body__multiline_required | json }}\n          }\n        }\n      ]\n    }\n  }\n{% endif %}",
  "subscriptions": [
    "shopify/customers/create+1.minute"
  ],
  "subscriptions_template": "shopify/customers/create+1.minute",
  "tags": [
    "Customers",
    "Email",
    "Invite"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Automatically send account invite to new customers". 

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
