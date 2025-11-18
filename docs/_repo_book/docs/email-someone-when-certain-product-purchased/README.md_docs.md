# README.md

## File Metadata

- **Path**: `docs/email-someone-when-certain-product-purchased/README.md`
- **Type**: Markdown
- **Size**: 2598 bytes (52 lines, ~283 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Email someone when a certain product is purchased

Tags: Alert, Email, Orders, Products

This task sends an email notification, immediately after an order is paid - if a product in the order has a title matching the product title you configure. Optionally, configure this task with a delay, in days, to wait before sending the email. (The task will not send any emails for orders that have since been cancelled.)

* View in the task library: [tasks.mechanic.dev/email-someone-when-certain-product-purchased](https://tasks.mechanic.dev/email-someone-when-certain-product-purchased)
* Task JSON, for direct import: [task.json](../../tasks/email-someone-when-certain-product-purchased.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "product_title__required": null,
  "email_address__required": null,
  "email_subject__required": null,
  "email_body__multiline_required": null,
  "reply_to_email_address": null,
  "number_of_days_to_wait_before_emailing__number": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% assign delay_days = options.number_of_days_to_wait_before_emailing__number %}
shopify/orders/paid{% if delay_days != blank %}+{{ delay_days }}.days{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task sends an email notification, immediately after an order is paid - if a product in the order has a title matching the product title you configure. Optionally, configure this task with a delay, in days, to wait before sending the email. (The task will not send any emails for orders that have since been cancelled.)

[YouTube: See the upgrade process for this task!](https://youtu.be/xT9j0yMXPDM)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/email-someone-when-certain-product-purchased), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/email-someone-when-certain-product-purchased.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Email someone when a certain product is purchased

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
