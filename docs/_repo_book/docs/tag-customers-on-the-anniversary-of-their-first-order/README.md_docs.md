# README.md

## File Metadata

- **Path**: `docs/tag-customers-on-the-anniversary-of-their-first-order/README.md`
- **Type**: Markdown
- **Size**: 2673 bytes (54 lines, ~298 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Tag customers on the anniversary of their first order

Tags: Customers, Tag

Running daily, or manually, this task scans all customers and tags them if their __first__ order was a year or more ago. Alternatively, you may choose to tag customers if their account was created at least a year ago.

* View in the task library: [tasks.mechanic.dev/tag-customers-on-the-anniversary-of-their-first-order](https://tasks.mechanic.dev/tag-customers-on-the-anniversary-of-their-first-order)
* Task JSON, for direct import: [task.json](../../tasks/tag-customers-on-the-anniversary-of-their-first-order.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "customer_tag_to_apply__required": null,
  "customer_search_query": null,
  "days_to_wait_before_tagging__number": null,
  "use_account_creation_date_instead_of_first_order_date__boolean": false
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

Running daily, or manually, this task scans all customers and tags them if their __first__ order was a year or more ago. Alternatively, you may choose to tag customers if their account was created at least a year ago.

Optionally, you may choose whether to wait a certain amount of days before tagging (i.e. a year + X days afterwards), and to configure a "Customer search query" with the same search query you might use in the Shopify admin area. For example:
* Use `tag:VIP` for customers with the VIP tag
* Use `accepts_marketing:true` for customers subscribed to email marketing
* Use `total_spent:>=100` for customers who have spent more than 100 in the local shop currency

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/tag-customers-on-the-anniversary-of-their-first-order), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/tag-customers-on-the-anniversary-of-their-first-order.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Tag customers on the anniversary of their first order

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
