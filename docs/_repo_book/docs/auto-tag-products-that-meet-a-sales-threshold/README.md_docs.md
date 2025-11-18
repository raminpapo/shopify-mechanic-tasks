# README.md

## File Metadata

- **Path**: `docs/auto-tag-products-that-meet-a-sales-threshold/README.md`
- **Type**: Markdown
- **Size**: 3506 bytes (65 lines, ~419 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag products that meet a sales threshold

Tags: Auto-Tag, Products

Out of the box, this task scans the last week's worth of paid orders, and auto-tags products that meet the sales threshold of your choice, removing the tag from products that no longer qualify. This scan can be run on demand (with the "Run task" button), and will otherwise run nightly.

* View in the task library: [tasks.mechanic.dev/auto-tag-products-that-meet-a-sales-threshold](https://tasks.mechanic.dev/auto-tag-products-that-meet-a-sales-threshold)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-products-that-meet-a-sales-threshold.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tally_by_line_item_quantity__boolean": true,
  "tally_by_line_item_subtotals__boolean": false,
  "tally_by_number_of_orders__boolean": false,
  "minimum_tally_threshold_per_product__required_number": "",
  "product_tag_to_apply__required": "",
  "order_query__required": "financial_status:paid processed_at:past_week"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
mechanic/user/trigger
mechanic/scheduler/daily
mechanic/shopify/bulk_operation
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Out of the box, this task scans the last week's worth of paid orders, and auto-tags products that meet the sales threshold of your choice, removing the tag from products that no longer qualify. This scan can be run on demand (with the "Run task" button), and will otherwise run nightly.

You can choose between a threshold defined by line item quantity (for the total number of units sold), by line item subtotals (for the total amount of money each product earned), or by number of orders (for the total number of times a customer placed an order including that product).

Configure the "Order query" option to get specific about which orders you want to consider. When altering the "processed_at" query parameter, you may use the following values:

* past_week
* past_month
* past_quarter
* past_year
* ... or a YYYY-MM-DD value, as in "processed_at:>=2019-01-01" ([read about query comparators](https://help.shopify.com/en/api/getting-started/search-syntax#comparators))

This task can take some time to run, depending on the number of orders that need to be scanned. :)

For the interested, see the very end of the "Task result" portion of each task run's event, for a logged dump of product IDs mapped to the tallies Mechanic has arrived at for each one. You can use this to make sure you understand why Mechanic is making the tagging decisions it's making.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-products-that-meet-a-sales-threshold), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-products-that-meet-a-sales-threshold.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag products that meet a sales threshold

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
