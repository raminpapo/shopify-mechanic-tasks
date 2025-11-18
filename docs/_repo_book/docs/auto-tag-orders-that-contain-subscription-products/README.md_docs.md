# README.md

## File Metadata

- **Path**: `docs/auto-tag-orders-that-contain-subscription-products/README.md`
- **Type**: Markdown
- **Size**: 2104 bytes (47 lines, ~207 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag orders that contain subscription products

Tags: Auto-Tag, Orders, Products, Subscriptions

Use this task to tag incoming orders that contain subscription products. This task can also be run manually to scan and tag historical orders. 

* View in the task library: [tasks.mechanic.dev/auto-tag-orders-that-contain-subscription-products](https://tasks.mechanic.dev/auto-tag-orders-that-contain-subscription-products)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-orders-that-contain-subscription-products.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tag_to_apply__required": "subscription order"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to tag incoming orders that contain subscription products. This task can also be run manually to scan and tag historical orders. 

This tasks looks for products that have a selling plan, e.g. "Subscription, Delivery every month". You can learn more about Selling plans [here](https://shopify.dev/api/admin-graphql/2022-01/objects/sellingplan).

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-orders-that-contain-subscription-products), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-orders-that-contain-subscription-products.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag orders that contain subscription products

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
