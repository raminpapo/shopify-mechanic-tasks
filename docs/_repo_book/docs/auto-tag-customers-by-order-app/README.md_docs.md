# README.md

## File Metadata

- **Path**: `docs/auto-tag-customers-by-order-app/README.md`
- **Type**: Markdown
- **Size**: 2172 bytes (51 lines, ~240 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag customers by order app

Tags: Auto-Tag, Customers, Orders

This task scans your incoming orders, tagging customers based on the Shopify app responsible for creating each order. Run this task manually to tag your customers based on their historical orders.

* View in the task library: [tasks.mechanic.dev/auto-tag-customers-by-order-app](https://tasks.mechanic.dev/auto-tag-customers-by-order-app)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-customers-by-order-app.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "app_titles_and_customer_tags__keyval_required": null,
  "test_mode__boolean": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create
mechanic/user/trigger
mechanic/shopify/bulk_operation
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task scans your incoming orders, tagging customers based on the Shopify app responsible for creating each order. Run this task manually to tag your customers based on their historical orders.

Configure this task with app titles on the left, and customer tags to add on the right.

Use the "Test mode" option to see what the task intends to do, without actually having the task actually make any changes to your customers.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-customers-by-order-app), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-customers-by-order-app.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag customers by order app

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
