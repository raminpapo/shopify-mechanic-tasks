# README.md

## File Metadata

- **Path**: `docs/auto-tag-orders-by-product-collections/README.md`
- **Type**: Markdown
- **Size**: 2475 bytes (53 lines, ~264 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag orders by product collections

Tags: Auto-Tag, Collections, Orders, Products

Use this task to automatically tag orders based on what collection(s) the customer has ordered from. Useful for broadly classifying orders according to their contents.

* View in the task library: [tasks.mechanic.dev/auto-tag-orders-by-product-collections](https://tasks.mechanic.dev/auto-tag-orders-by-product-collections)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-orders-by-product-collections.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "collections_and_tags__keyval_required": {
    "Summer Swimware": "summer, swimware",
    "Cold Weather Gear": "winter"
  }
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

Use this task to automatically tag orders based on what collection(s) the customer has ordered from. Useful for broadly classifying orders according to their contents.

Fill in the "Collections and tags" option with the collection on the left, and tags on the right. When specifying the collection, you can use the collection title (e.g. "Summer Swimware"), handle ("e.g. summer-swimware"), or ID (e.g. 27359487103). These are all case-sensitive, so double-check your work!

Run this task manually to scan and tag every order in your store. (To process orders older than 60 days, [enable "read all orders"](https://learn.mechanic.dev/platform/shopify/read-all-orders).)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-orders-by-product-collections), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-orders-by-product-collections.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag orders by product collections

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
