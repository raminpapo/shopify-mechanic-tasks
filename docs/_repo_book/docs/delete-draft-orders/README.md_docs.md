# README.md

## File Metadata

- **Path**: `docs/delete-draft-orders/README.md`
- **Type**: Markdown
- **Size**: 2060 bytes (50 lines, ~221 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Delete draft orders

Tags: Delete, Draft Orders

Use this task to clear out your draft orders, on demand. Filter by draft order status (open, invoice sent, closed), or by draft order tags.

* View in the task library: [tasks.mechanic.dev/delete-draft-orders](https://tasks.mechanic.dev/delete-draft-orders)
* Task JSON, for direct import: [task.json](../../tasks/delete-draft-orders.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "include_open_draft_orders__boolean": false,
  "include_invoice_sent_draft_orders__boolean": false,
  "include_closed_draft_orders__boolean": false,
  "only_delete_draft_orders_having_this_tag": null,
  "ignore_draft_orders_having_this_tag": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to clear out your draft orders, on demand. Filter by draft order status (open, invoice sent, closed), or by draft order tags.

**Important: Be sure to configure this task before running!** You may filter by draft order status (open, invoice sent, or closed), and by draft order tag (to selectively delete, or to selectively ignore).

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/delete-draft-orders), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/delete-draft-orders.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Delete draft orders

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
