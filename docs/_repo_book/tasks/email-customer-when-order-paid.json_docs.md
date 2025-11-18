# email-customer-when-order-paid.json

## File Metadata

- **Path**: `tasks/email-customer-when-order-paid.json`
- **Type**: JSON
- **Size**: 2381 bytes (25 lines, ~276 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Quickly send a thank-you email (or any other sort of follow-up email) to your customers, as soon as their order is paid. (Optionally, require one or more order tags to be present, in order for the email to be sent.) And it's super easy to add a delay – set the task to subscribe \"shopify/orders/paid+2.days\" or \"shopify/orders/paid+1.week\" instead to create a thoughtful just-checking-back-in-with-you message. :)",
  "halt_action_run_sequence_on_error": false,
  "name": "Email customer when their order is paid",
  "online_store_javascript": null,
  "options": {
    "required_order_tags_at_the_time_of_payment__array": null,
    "email_subject__required": "Order #{{ order.order_number }} is paid - thank you!",
    "email_body__multiline_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% assign order = hash %}\n  {% assign order[\"email\"] = \"customer@example.com\" %}\n  {% assign order[\"tags\"] = options.required_order_tags_at_the_time_of_payment__array | join: \", \" %}\n{% endif %}\n\n{% assign order_qualifies = true %}\n\n{% if order.email == blank %}\n  {% log message: \"Order is missing an email address; skipping\" %}\n  {% assign order_qualifies = false %}\n{% endif %}\n\n{% if options.required_order_tags_at_the_time_of_payment__array != blank %}\n  {% assign order_tags = order.tags | split: \", \" %}\n  {% for required_tag in options.required_order_tags_at_the_time_of_payment__array %}\n    {% unless order_tags contains required_tag %}\n      {% log message: \"Order is missing a required tag; skipping\", missing_tag: required_tag, order_tags: order_tags %}\n      {% assign order_qualifies = false %}\n    {% endunless %}\n  {% endfor %}\n{% endif %}\n\n{% if order_qualifies %}\n  {% action \"email\" %}\n    {\n      \"to\": {{ order.email | json }},\n      \"subject\": {{ options.email_subject__required | json }},\n      \"body\": {{ options.email_body__multiline_required | strip | newline_to_br | json }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/orders/paid"
  ],
  "subscriptions_template": "shopify/orders/paid",
  "tags": [
    "Customers",
    "Email",
    "Orders",
    "Payment"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Email customer when their order is paid". 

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
