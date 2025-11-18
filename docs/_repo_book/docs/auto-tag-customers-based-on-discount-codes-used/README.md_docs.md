# README.md

## File Metadata

- **Path**: `docs/auto-tag-customers-based-on-discount-codes-used/README.md`
- **Type**: Markdown
- **Size**: 2369 bytes (49 lines, ~242 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag customers based on discount codes used

Tags: Auto-Tag, Customers, Discounts

Use this task to easily identify customers who used certain discount codes. This task runs automatically on incoming orders, and can be run manually to tag customers based on historical orders. Optionally, choose to remove tags, instead of adding them.

* View in the task library: [tasks.mechanic.dev/auto-tag-customers-based-on-discount-codes-used](https://tasks.mechanic.dev/auto-tag-customers-based-on-discount-codes-used)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-customers-based-on-discount-codes-used.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "discount_codes_and_tags__keyval_required": {},
  "untag_customers_instead_of_tagging_them__boolean": null,
  "allow_partial_matches_when_checking_for_discount_codes__boolean": null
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

Use this task to easily identify customers who used certain discount codes. This task runs automatically on incoming orders, and can be run manually to tag customers based on historical orders. Optionally, choose to remove tags, instead of adding them.

This task runs automatically on incoming orders. Run this task manually to scan your store's order history, tagging customers based on historical orders.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-customers-based-on-discount-codes-used), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-customers-based-on-discount-codes-used.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag customers based on discount codes used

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
