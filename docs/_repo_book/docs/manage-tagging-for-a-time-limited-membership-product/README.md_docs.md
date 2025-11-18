# README.md

## File Metadata

- **Path**: `docs/manage-tagging-for-a-time-limited-membership-product/README.md`
- **Type**: Markdown
- **Size**: 2429 bytes (51 lines, ~234 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Manage tagging for a time-limited membership product

Tags: Membership, Products, Tag, Time-Limited

Use this task to automatically tag customers when they purchase specific a membership product, and then untag them after a certain amount of time has passed! (Optionally, this task can also automatically untag the customer if/when their membership order is cancelled.)

* View in the task library: [tasks.mechanic.dev/manage-tagging-for-a-time-limited-membership-product](https://tasks.mechanic.dev/manage-tagging-for-a-time-limited-membership-product)
* Task JSON, for direct import: [task.json](../../tasks/manage-tagging-for-a-time-limited-membership-product.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "membership_product_title__required": "1 month membership",
  "membership_tag__required": "member",
  "days_to_wait_before_untagging__number_required": 30,
  "remove_tag_immediately_for_cancelled_orders__boolean": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/paid
{% if options.remove_tag_immediately_for_cancelled_orders__boolean %}
  shopify/orders/updated
{% endif %}
user/memberships/expire
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to automatically tag customers when they purchase specific a membership product, and then untag them after a certain amount of time has passed! (Optionally, this task can also automatically untag the customer if/when their membership order is cancelled.)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/manage-tagging-for-a-time-limited-membership-product), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/manage-tagging-for-a-time-limited-membership-product.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Manage tagging for a time-limited membership product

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
