# email-someone-specific-based-on-a-new-orders-customer-tags.json

## File Metadata

- **Path**: `tasks/email-someone-specific-based-on-a-new-orders-customer-tags.json`
- **Type**: JSON
- **Size**: 2503 bytes (24 lines, ~296 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use customer tags to assign staff email addresses to specific customers. When a new order arrives from a customer who has an assignment tag, this task will email the related staff member.\n\nFill in the \"Customer tags and assigned email recipients\" option with customer tags on the left (case-insensitive), and staff email addresses on the right. When this task registers a newly-created order with a customer tag that's found in the list, it will send an email to the appropriate email address. If multiple assignment tags are found for the customer, the email will be sent to _all_ related staff members.",
  "halt_action_run_sequence_on_error": false,
  "name": "Email someone specific based on a new order's customer tags",
  "online_store_javascript": null,
  "options": {
    "customer_tags_and_assigned_email_recipients__keyval_required": {},
    "email_subject__required": "Order {{ order.name }} from your customer, {{ order.email }}",
    "email_body__required_multiline": "Hello,\n\nOrder {{ order.name }} has arrived from {{ order.customer.first_name | default: \"(first name)\" }} {{ order.customer.last_name | default: \"(last name)\" }} ({{ order.email }}).\n\n<a href=\"https://{{ shop.domain }}/admin/orders/{{ order.id }}\">View this order in Shopify</a>\n\nThanks,\nMechanic, for {{ shop.name }}"
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign customer_tags = order.customer.tags | downcase | split: \", \" %}\n\n{% assign email_recipients = array %}\n\n{% for keyval in options.customer_tags_and_assigned_email_recipients__keyval_required %}\n  {% assign assigned_tag = keyval[0] | downcase %}\n  {% assign assigned_email = keyval[1] %}\n\n  {% if customer_tags contains assigned_tag %}\n    {% assign email_recipients[email_recipients.size] = assigned_email %}\n  {% endif %}\n{% endfor %}\n\n{% if event.preview or email_recipients != empty %}\n  {% action \"email\" %}\n    {\n      \"to\": {{ email_recipients | join: \", \" | json }},\n      \"subject\": {{ options.email_subject__required | json }},\n      \"body\": {{ options.email_body__required_multiline | newline_to_br | json }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Alert",
    "Customers",
    "Email"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Email someone specific based on a new order's customer tags". 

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
