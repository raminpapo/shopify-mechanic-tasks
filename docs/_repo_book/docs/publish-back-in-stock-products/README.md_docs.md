# README.md

## File Metadata

- **Path**: `docs/publish-back-in-stock-products/README.md`
- **Type**: Markdown
- **Size**: 2972 bytes (56 lines, ~329 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Publish back-in-stock products

Tags: In stock, Inventory, Location, Products, Publish

This task monitors inventory updates, and publishes the product to the configured sales channels whenever a product's total inventory meets your "back in stock" threshold. Optionally, it'll send you an email when it does so. You may also choose whether to further refine the products being considered by this task by configuring inclusion or exclusion tags (note: exclusion tags will always take precedence over inclusion tags).

* View in the task library: [tasks.mechanic.dev/publish-back-in-stock-products](https://tasks.mechanic.dev/publish-back-in-stock-products)
* Task JSON, for direct import: [task.json](../../tasks/publish-back-in-stock-products.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "back_in_stock_inventory_quantity__number_required": "1",
  "sales_channel_names__required_array": [
    "Online Store"
  ],
  "only_include_products_with_any_of_these_tags__array": null,
  "always_exclude_products_with_any_of_these_tags__array": null,
  "only_include_inventory_from_these_location_names__array": null,
  "email_notification_recipient__email": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/inventory_levels/update
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task monitors inventory updates, and publishes the product to the configured sales channels whenever a product's total inventory meets your "back in stock" threshold. Optionally, it'll send you an email when it does so. You may also choose whether to further refine the products being considered by this task by configuring inclusion or exclusion tags (note: exclusion tags will always take precedence over inclusion tags).

If you'd like for the task to only count inventory from specific locations, then add the _exact_ location names into the task configuration. This feature can be combined with the tag options for unique publishing scenarios.

This task can also be run manually, to scan all products in the shop.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/publish-back-in-stock-products), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/publish-back-in-stock-products.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Publish back-in-stock products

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
