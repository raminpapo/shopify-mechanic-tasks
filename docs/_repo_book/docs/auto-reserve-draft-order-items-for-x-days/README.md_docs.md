# README.md

## File Metadata

- **Path**: `docs/auto-reserve-draft-order-items-for-x-days/README.md`
- **Type**: Markdown
- **Size**: 3041 bytes (55 lines, ~385 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-reserve draft order items for X days

Tags: Draft Orders, Products, Reserve

Use this task to auto-reserve all of the line items for a set amount of time on any new or updated draft orders that contain a certain tag. A common use case is when you have an app or service that is creating draft orders on your behalf and you want to make sure that the inventory for those orders is set aside if possible.

* View in the task library: [tasks.mechanic.dev/auto-reserve-draft-order-items-for-x-days](https://tasks.mechanic.dev/auto-reserve-draft-order-items-for-x-days)
* Task JSON, for direct import: [task.json](../../tasks/auto-reserve-draft-order-items-for-x-days.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tag_to_watch_for__required": null,
  "amount_of_days_to_reserve__number_required": null,
  "preserve_the_initial_reservation_date_if_line_items_change__boolean": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/draft_orders/create
shopify/draft_orders/update+1.minute
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to auto-reserve all of the line items for a set amount of time on any new or updated draft orders that contain a certain tag. A common use case is when you have an app or service that is creating draft orders on your behalf and you want to make sure that the inventory for those orders is set aside if possible.

Configure the task with the "Tag to watch for" and the "Amount of days to reserve". Optionally, enabling the "Preserve the initial reservation date if line items change" will override the default behavior of resetting the reseve until date.

**Important notes:**

- This task does not check the inventory of any line items before reserving them
- Line items can only be reserved at the default location configured in Shopify, since draft orders do not support location assignment
- The one minute delay on the draft order update subscription and the enabled "Perform action runs in sequence" run time option should both be left as configured, to prevent interference with draft order completions and updates

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-reserve-draft-order-items-for-x-days), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-reserve-draft-order-items-for-x-days.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-reserve draft order items for X days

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
