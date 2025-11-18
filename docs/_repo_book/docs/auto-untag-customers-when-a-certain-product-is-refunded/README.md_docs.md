# README.md

## File Metadata

- **Path**: `docs/auto-untag-customers-when-a-certain-product-is-refunded/README.md`
- **Type**: Markdown
- **Size**: 2166 bytes (47 lines, ~206 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-untag customers when a certain product is refunded

Tags: Customers, Refunds, Untag

Use this task to automatically remove a certain customer tag whenever a particular product is refunded, for that customer.

* View in the task library: [tasks.mechanic.dev/auto-untag-customers-when-a-certain-product-is-refunded](https://tasks.mechanic.dev/auto-untag-customers-when-a-certain-product-is-refunded)
* Task JSON, for direct import: [task.json](../../tasks/auto-untag-customers-when-a-certain-product-is-refunded.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "product_ids__number_array_required": null,
  "customer_tag_to_remove__required": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/refunds/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to automatically remove a certain customer tag whenever a particular product is refunded, for that customer.

This task is configured with one or more product IDs ([learn how to find a product ID](https://help.usemechanic.com/en/articles/2946120-how-do-i-find-an-id-for-a-product-collection-order-or-something-else)), and with the customer tag to remove when one of those products is refunded.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-untag-customers-when-a-certain-product-is-refunded), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-untag-customers-when-a-certain-product-is-refunded.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-untag customers when a certain product is refunded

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
