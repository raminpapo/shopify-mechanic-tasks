# README.md

## File Metadata

- **Path**: `docs/automatically-cancel-orders-with-certain-risk-indicators/README.md`
- **Type**: Markdown
- **Size**: 2192 bytes (49 lines, ~196 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Automatically cancel orders with certain risk indicators

Tags: Cancel, Orders, Risk

This task auto-cancels incoming orders when it finds all of a certain set of risk indicator messages. Risk messages must match exactly, so double-check your configuration!

* View in the task library: [tasks.mechanic.dev/automatically-cancel-orders-with-certain-risk-indicators](https://tasks.mechanic.dev/automatically-cancel-orders-with-certain-risk-indicators)
* Task JSON, for direct import: [task.json](../../tasks/automatically-cancel-orders-with-certain-risk-indicators.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "required_risk_indicator_messages__array_required": [],
  "cancellation_reason": null,
  "ignore_unpaid_orders__boolean": null,
  "attempt_to_void_or_refund_payment_for_cancelled_orders__boolean": null,
  "email_customer_when_cancelling__boolean": null,
  "add_this_order_tag_when_cancelling": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/updated
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task auto-cancels incoming orders when it finds all of a certain set of risk indicator messages. Risk messages must match exactly, so double-check your configuration!

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/automatically-cancel-orders-with-certain-risk-indicators), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/automatically-cancel-orders-with-certain-risk-indicators.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Automatically cancel orders with certain risk indicators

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
