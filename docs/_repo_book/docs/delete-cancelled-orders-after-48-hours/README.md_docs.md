# README.md

## File Metadata

- **Path**: `docs/delete-cancelled-orders-after-48-hours/README.md`
- **Type**: Markdown
- **Size**: 1940 bytes (37 lines, ~224 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Delete cancelled orders after 48 hours

Tags: Delete, Orders

When an order is cancelled, this task waits 48 hours, and then permanently deletes the order. Simple as that! (Please note: if you only want to archive the cancelled order, not delete it, try a different task!)

* View in the task library: [tasks.mechanic.dev/delete-cancelled-orders-after-48-hours](https://tasks.mechanic.dev/delete-cancelled-orders-after-48-hours)
* Task JSON, for direct import: [task.json](../../tasks/delete-cancelled-orders-after-48-hours.json)
* Preview task code: [script.liquid](./script.liquid)

## Subscriptions

```liquid
shopify/orders/updated
user/orders/delete_cancelled+48.hours
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

When an order is cancelled, this task waits 48 hours, and then permanently deletes the order. Simple as that! (Please note: if you only want to archive the cancelled order, not delete it, try a different task!)

When an order is cancelled, this task waits 48 hours, and then permanently deletes the order. There is no undo for deleting an order, so make sure this is what you want!

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/delete-cancelled-orders-after-48-hours), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/delete-cancelled-orders-after-48-hours.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Delete cancelled orders after 48 hours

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
