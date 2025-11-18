# README.md

## File Metadata

- **Path**: `docs/auto-delete-customers-that-are-created-without-orders/README.md`
- **Type**: Markdown
- **Size**: 2187 bytes (44 lines, ~232 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-delete customers that are created without orders

Tags: Customers, Delete, Orders

Useful for stores that are subjected to bot abuse, this task watches for newly-created customers, and deletes any that don't come with an associated order. Optionally, choose to ignore any customers that are created with a certain tag – helpful if you create customers yourself, via the Shopify admin.

* View in the task library: [tasks.mechanic.dev/auto-delete-customers-that-are-created-without-orders](https://tasks.mechanic.dev/auto-delete-customers-that-are-created-without-orders)
* Task JSON, for direct import: [task.json](../../tasks/auto-delete-customers-that-are-created-without-orders.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "ignore_customers_having_this_tag": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/customers/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Useful for stores that are subjected to bot abuse, this task watches for newly-created customers, and deletes any that don't come with an associated order. Optionally, choose to ignore any customers that are created with a certain tag – helpful if you create customers yourself, via the Shopify admin.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-delete-customers-that-are-created-without-orders), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-delete-customers-that-are-created-without-orders.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-delete customers that are created without orders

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
