# README.md

## File Metadata

- **Path**: `docs/auto-cancel-fulfillments-when-an-order-is-tagged/README.md`
- **Type**: Markdown
- **Size**: 2212 bytes (49 lines, ~258 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-cancel fulfillments when an order is tagged

Tags: Cancel, Fulfillment, Tag, Watch

This task runs when an order is updated. When the tag of your choice is found in the order's tag list, all of its fulfillments (if any) will be cancelled, and the aforementioned tag will be removed.

* View in the task library: [tasks.mechanic.dev/auto-cancel-fulfillments-when-an-order-is-tagged](https://tasks.mechanic.dev/auto-cancel-fulfillments-when-an-order-is-tagged)
* Task JSON, for direct import: [task.json](../../tasks/auto-cancel-fulfillments-when-an-order-is-tagged.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "required_order_tag__required": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/updated
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task runs when an order is updated. When the tag of your choice is found in the order's tag list, all of its fulfillments (if any) will be cancelled, and the aforementioned tag will be removed.

Notes:

* If the configured tag is added to an order with no fulfillments, the tag _will_ be auto-removed, regardless.
* If an older order happens to be updated, and it already has the configured tag, this task will process the order as if the tag was just added.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-cancel-fulfillments-when-an-order-is-tagged), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-cancel-fulfillments-when-an-order-is-tagged.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-cancel fulfillments when an order is tagged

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
