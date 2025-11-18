# README.md

## File Metadata

- **Path**: `docs/send-email-when-an-order-comes-in/README.md`
- **Type**: Markdown
- **Size**: 2398 bytes (52 lines, ~252 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send email when an order comes in

Tags: Alert, Email, Orders

Use this task to notify staff (or suppliers, or anyone!) of incoming orders. Optionally, choose to only be notified when orders are paid, or only for orders that contain at least one product with a certain tag.

* View in the task library: [tasks.mechanic.dev/send-email-when-an-order-comes-in](https://tasks.mechanic.dev/send-email-when-an-order-comes-in)
* Task JSON, for direct import: [task.json](../../tasks/send-email-when-an-order-comes-in.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "only_for_paid_orders__boolean": false,
  "only_for_orders_including_this_product_tag": null,
  "email_recipients__required": "sales@example.com, production@example.com",
  "email_subject__required": "New {{ order.financial_status }} order: {{ order.name }}",
  "email_body__required_multiline": "Hi team,\n\nPlease see details for order {{ order.name }}:\n\nhttps://{{ shop.myshopify_domain }}/admin/orders/{{ order.id }}\n\nThanks,\n- Mechanic, for {{ shop.name }}"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% if options.only_for_paid_orders__boolean %}
  shopify/orders/paid
{% else %}
  shopify/orders/create
{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to notify staff (or suppliers, or anyone!) of incoming orders. Optionally, choose to only be notified when orders are paid, or only for orders that contain at least one product with a certain tag.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-email-when-an-order-comes-in), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-email-when-an-order-comes-in.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send email when an order comes in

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
