# README.md

## File Metadata

- **Path**: `docs/auto-copy-order-notes-to-the-customers-note/README.md`
- **Type**: Markdown
- **Size**: 1716 bytes (44 lines, ~170 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-copy order notes to the customer's note

Tags: Customer Notes, Order Note, Sync

This task appends order notes to the related customer's note, whenever the order note changes.

* View in the task library: [tasks.mechanic.dev/auto-copy-order-notes-to-the-customers-note](https://tasks.mechanic.dev/auto-copy-order-notes-to-the-customers-note)
* Task JSON, for direct import: [task.json](../../tasks/auto-copy-order-notes-to-the-customers-note.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "note_prefix": "Order {{ order.name }}: "
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/updated
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task appends order notes to the related customer's note, whenever the order note changes.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-copy-order-notes-to-the-customers-note), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-copy-order-notes-to-the-customers-note.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-copy order notes to the customer's note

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
