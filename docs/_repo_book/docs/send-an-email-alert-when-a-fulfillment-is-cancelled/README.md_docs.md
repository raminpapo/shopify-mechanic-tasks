# README.md

## File Metadata

- **Path**: `docs/send-an-email-alert-when-a-fulfillment-is-cancelled/README.md`
- **Type**: Markdown
- **Size**: 2365 bytes (48 lines, ~237 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send an email alert when a fulfillment is cancelled

Tags: Alert, Email, Fulfillment

Useful for keeping an eye on unexpected cancellations by third party shipping services.

* View in the task library: [tasks.mechanic.dev/send-an-email-alert-when-a-fulfillment-is-cancelled](https://tasks.mechanic.dev/send-an-email-alert-when-a-fulfillment-is-cancelled)
* Task JSON, for direct import: [task.json](../../tasks/send-an-email-alert-when-a-fulfillment-is-cancelled.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "email_recipient__email_required": "",
  "email_subject__required": "A fulfillment for order {{ fulfillment.order.name | default: \"an order\" }} was cancelled",
  "email_body__multiline_required": "Hello,\n\nA fulfillment with {{ fulfillment.line_items.size }} line item(s) was cancelled.\n\n<a href=\"https://{{ shop.domain }}/admin/orders/{{ fulfillment.order.id }}\">Manage this order in Shopify</a>\n\nThanks,\nMechanic, for {{ shop.name }}"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/fulfillments/update
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Useful for keeping an eye on unexpected cancellations by third party shipping services.

This task performs two actions: one to send an email, and one to "remember" that an email has been sent. (Without this second action, this task would send an email every time a cancelled fulfillment is updated.)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-an-email-alert-when-a-fulfillment-is-cancelled), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-an-email-alert-when-a-fulfillment-is-cancelled.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send an email alert when a fulfillment is cancelled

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
