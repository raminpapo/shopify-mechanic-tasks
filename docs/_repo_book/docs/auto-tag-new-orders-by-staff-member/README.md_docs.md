# README.md

## File Metadata

- **Path**: `docs/auto-tag-new-orders-by-staff-member/README.md`
- **Type**: Markdown
- **Size**: 2230 bytes (52 lines, ~246 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag new orders by staff member

Tags: Auto-Tag, Orders, Staff

Use this task to easily keep track of who's responsible for which orders. Works for draft orders, too!

* View in the task library: [tasks.mechanic.dev/auto-tag-new-orders-by-staff-member](https://tasks.mechanic.dev/auto-tag-new-orders-by-staff-member)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-new-orders-by-staff-member.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tag_orders__boolean": true,
  "tag_draft_orders__boolean": true,
  "staff_names_and_tags__keyval_required": {
    "Jane Doe": "created-by-jane",
    "Zhang Wei": "created-by-zhang"
  }
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% if options.tag_orders__boolean %}shopify/orders/create{% endif %}
{% if options.tag_draft_orders__boolean %}shopify/draft_orders/create{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to easily keep track of who's responsible for which orders. Works for draft orders, too!

To use this task, fill in the "Staff names and tags" option with staff names on the left, and the tags you'd like to apply on the right. Make sure to use each staff member's exact full name – it's case-sensitive! Tags will be applied as soon as the order or draft order is created.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-new-orders-by-staff-member), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-new-orders-by-staff-member.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag new orders by staff member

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
