# README.md

## File Metadata

- **Path**: `docs/raise-the-price-of-a-product-after-every-sale/README.md`
- **Type**: Markdown
- **Size**: 2395 bytes (48 lines, ~269 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Raise the price of a product after every sale

Tags: Price, Products

This task monitors purchases for a specific product ID, and raises the price every time it's purchased, by the amount that you specify. (To be specific, this task will raise the price on the _individual variant_ that was purchased.)

* View in the task library: [tasks.mechanic.dev/raise-the-price-of-a-product-after-every-sale](https://tasks.mechanic.dev/raise-the-price-of-a-product-after-every-sale)
* Task JSON, for direct import: [task.json](../../tasks/raise-the-price-of-a-product-after-every-sale.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "product_id__required_number": null,
  "increase_price_by_this_much__number_required": null,
  "maximum_price__number": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/paid
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task monitors purchases for a specific product ID, and raises the price every time it's purchased, by the amount that you specify. (To be specific, this task will raise the price on the _individual variant_ that was purchased.)

Configure this task with the ID of the product you want to monitor. Find the product ID by opening the product in the Shopify admin, and using the numbers at the very end of the URL in your browser. For example, the product at `https://example.myshopify.com/admin/products/1234567890` would have a product ID of `1234567890`.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/raise-the-price-of-a-product-after-every-sale), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/raise-the-price-of-a-product-after-every-sale.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Raise the price of a product after every sale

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
