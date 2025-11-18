# README.md

## File Metadata

- **Path**: `docs/unpaid-order-reminders/README.md`
- **Type**: Markdown
- **Size**: 2816 bytes (61 lines, ~294 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send recurring reminders about unpaid orders

Tags: Email, Orders, Unpaid

This task sends recurring unpaid order reminders to customers, emailing them on a configurable schedule, until the order is no longer "pending" or until the order is cancelled.

* View in the task library: [tasks.mechanic.dev/unpaid-order-reminders](https://tasks.mechanic.dev/unpaid-order-reminders)
* Task JSON, for direct import: [task.json](../../tasks/unpaid-order-reminders.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "include_partially_paid_orders__boolean": false,
  "limit_to_orders_matching_this_query": "tag:sendreminder",
  "ignore_customers_having_this_tag": null,
  "initial_delay_period__number_required": null,
  "interval_period_between_emails__number_required": null,
  "periods_given_are_in_days__boolean": null,
  "periods_given_are_in_hours__boolean": null,
  "email_subject__required": "Order ORDER_NUMBER: AMOUNT_DUE is still outstanding!",
  "email_body__multiline_required": "Hello,\n\nFor your order (ORDER_NUMBER), we still require AMOUNT_DUE.\n\nThanks,\n{{ shop.name }}",
  "test_mode__boolean": true
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
mechanic/scheduler/hourly
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task sends recurring unpaid order reminders to customers, emailing them on a configurable schedule, until the order is no longer "pending" or until the order is cancelled.

Use the variables ORDER_NUMBER, AMOUNT_DUE, and TAX_LINES to insert each of these values in to your email subject or body.

​To have the task _only_ email for fulfilled orders, set the "Limit to orders matching this query" option to "fulfillment_status:shipped".

Use test mode to have this task report what emails it _would_ send, if test mode were not enabled. It's a good idea to start with this. :)

[YouTube: Watch the development video!](https://youtu.be/IhLJHfIYrgg)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/unpaid-order-reminders), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/unpaid-order-reminders.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send recurring reminders about unpaid orders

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
