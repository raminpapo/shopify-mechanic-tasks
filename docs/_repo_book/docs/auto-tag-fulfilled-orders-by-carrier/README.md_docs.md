# README.md

## File Metadata

- **Path**: `docs/auto-tag-fulfilled-orders-by-carrier/README.md`
- **Type**: Markdown
- **Size**: 2054 bytes (46 lines, ~227 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag fulfilled orders by carrier

Tags: Auto-Tag, Fulfillment, Orders, Shipping

When an order is fulfilled, this task will scan the tracking information for each fulfillment. The name of each tracking company on file – i.e. the fulfillment carrier – will be used to look up a new order tag to apply, per the task's configuration.

* View in the task library: [tasks.mechanic.dev/auto-tag-fulfilled-orders-by-carrier](https://tasks.mechanic.dev/auto-tag-fulfilled-orders-by-carrier)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-fulfilled-orders-by-carrier.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "fulfillment_carriers_and_order_tags__keyval_required": {
    "DHL Global": "international"
  }
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/fulfilled
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

When an order is fulfilled, this task will scan the tracking information for each fulfillment. The name of each tracking company on file – i.e. the fulfillment carrier – will be used to look up a new order tag to apply, per the task's configuration.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-fulfilled-orders-by-carrier), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-fulfilled-orders-by-carrier.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag fulfilled orders by carrier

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
