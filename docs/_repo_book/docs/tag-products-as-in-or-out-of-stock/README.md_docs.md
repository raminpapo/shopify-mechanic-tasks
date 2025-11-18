# README.md

## File Metadata

- **Path**: `docs/tag-products-as-in-or-out-of-stock/README.md`
- **Type**: Markdown
- **Size**: 2260 bytes (54 lines, ~234 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Tag products as in- or out-of-stock

Tags: Auto-Tag, In stock, Inventory, Out of Stock, Products

This task scans your products, in bulk, and tags them according to whether or not they're in stock. Optionally, configure this task to monitor products for live auto-tagging.

* View in the task library: [tasks.mechanic.dev/tag-products-as-in-or-out-of-stock](https://tasks.mechanic.dev/tag-products-as-in-or-out-of-stock)
* Task JSON, for direct import: [task.json](../../tasks/tag-products-as-in-or-out-of-stock.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "in_stock_tag__required": "in-stock",
  "out_of_stock_tag__required": "out-of-stock",
  "monitor_products_for_inventory_updates__boolean": false
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
mechanic/user/trigger
mechanic/shopify/bulk_operation

{% if options.monitor_products_for_inventory_updates__boolean %}
  shopify/products/create
  shopify/products/update
{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task scans your products, in bulk, and tags them according to whether or not they're in stock. Optionally, configure this task to monitor products for live auto-tagging.

For the purposes of this task, "in stock" means "having a total inventory of greater than zero, when added up for all variants across all locations".

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/tag-products-as-in-or-out-of-stock), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/tag-products-as-in-or-out-of-stock.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Tag products as in- or out-of-stock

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
