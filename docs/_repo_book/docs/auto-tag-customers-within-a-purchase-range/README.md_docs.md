# README.md

## File Metadata

- **Path**: `docs/auto-tag-customers-within-a-purchase-range/README.md`
- **Type**: Markdown
- **Size**: 3249 bytes (61 lines, ~349 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag customers within a purchase range

Tags: Auto-Tag, Customers, Loyalty

Use this task to auto-tag customers when their historical purchase total falls within a certain range. For example, by configuring this task to evaluate purchase thresholds by number of orders, and by setting the minimum to "1" and the maximum to "12", this task will auto-tag customers who've made at least 1 purchase, and will *remove* the tag when the 13th purchase is made.

* View in the task library: [tasks.mechanic.dev/auto-tag-customers-within-a-purchase-range](https://tasks.mechanic.dev/auto-tag-customers-within-a-purchase-range)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-customers-within-a-purchase-range.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "purchase_minimum__number_required": "",
  "purchase_maximum__number_required": "",
  "evaluate_purchase_thresholds_by_number_of_orders__boolean": true,
  "evaluate_purchase_thresholds_by_adding_line_item_quantities__boolean": false,
  "evaluate_purchase_thresholds_by_adding_line_item_subtotals__boolean": false,
  "only_count_paid_orders__boolean": false,
  "only_count_this_product_id__number": "",
  "customer_tag_to_apply__required": ""
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% if options.only_count_paid_orders__boolean %}
  shopify/orders/paid
{% else %}
  shopify/orders/create
{% endif %}

shopify/orders/cancelled
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to auto-tag customers when their historical purchase total falls within a certain range. For example, by configuring this task to evaluate purchase thresholds by number of orders, and by setting the minimum to "1" and the maximum to "12", this task will auto-tag customers who've made at least 1 purchase, and will *remove* the tag when the 13th purchase is made.

This task can total up purchases by number of orders, adding line item quantities, or by adding line item subtotals. Optionally, choose a specific product ID to filter by. [Learn how to find a product ID](https://docs.usemechanic.com/article/360-how-do-i-find-an-id-for-a-product-collection-order-or-something-else)

This task will run whenever a new order is created (or paid, if you choose to only count paid orders), and whenever an order is cancelled.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-customers-within-a-purchase-range), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-customers-within-a-purchase-range.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag customers within a purchase range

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
