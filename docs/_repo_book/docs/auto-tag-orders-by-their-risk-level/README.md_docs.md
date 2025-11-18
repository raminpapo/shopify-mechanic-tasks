# README.md

## File Metadata

- **Path**: `docs/auto-tag-orders-by-their-risk-level/README.md`
- **Type**: Markdown
- **Size**: 2670 bytes (57 lines, ~320 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag orders by their risk level

Tags: Auto-Tag, Orders, Risk

This task applies the tag of your choice to incoming orders, based on the risk level determined for the order. Run this task manually to tag all orders in your store's records, according to their respective risk levels. Combine this task with an email task, to email customers when their order is flagged.

* View in the task library: [tasks.mechanic.dev/auto-tag-orders-by-their-risk-level](https://tasks.mechanic.dev/auto-tag-orders-by-their-risk-level)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-orders-by-their-risk-level.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "risk_levels_and_tags__keyval_required": {
    "Low": "low-risk",
    "Medium": "medium-risk",
    "High": "high-risk"
  }
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/updated
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task applies the tag of your choice to incoming orders, based on the risk level determined for the order. Run this task manually to tag all orders in your store's records, according to their respective risk levels. Combine this task with an email task, to email customers when their order is flagged.

This task applies the tag of your choice to incoming orders, based on the risk level determined for the order.

Run this task manually to tag all orders in your store's records, according to their respective risk levels.

Combine this task with ["Email customers when their order is tagged"](https://usemechanic.com/task/email-customer-when-order-tagged) to alert customers when their order is flagged.

Feel free to remove a tag from this task's options, if you don't need it. :)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-orders-by-their-risk-level), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-orders-by-their-risk-level.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag orders by their risk level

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
