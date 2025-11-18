# README.md

## File Metadata

- **Path**: `docs/auto-tag-orders-by-originating-staff-member/README.md`
- **Type**: Markdown
- **Size**: 2452 bytes (51 lines, ~294 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag orders by originating staff member

Tags: Auto-Tag, Orders, Staff

Use this task to keep track of who created what order. This task watches for new orders, and tags each one with the name of the store staff member who created it (if that's how the order was created). This task can also be run manually, to scan and tag all orders already in your store.

* View in the task library: [tasks.mechanic.dev/auto-tag-orders-by-originating-staff-member](https://tasks.mechanic.dev/auto-tag-orders-by-originating-staff-member)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-orders-by-originating-staff-member.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "include_pos_orders__boolean": null,
  "tag_prefix": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create
mechanic/user/trigger
mechanic/shopify/bulk_operation
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to keep track of who created what order. This task watches for new orders, and tags each one with the name of the store staff member who created it (if that's how the order was created). This task can also be run manually, to scan and tag all orders already in your store.

This task watches for new orders, that are created by store staff members, auto-tagging each new order with the name of the user who created it. Run this task manually to scan and tag all existing orders in your store.

[YouTube: Watch the development video!](https://youtu.be/6E-oEGeBumE)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-orders-by-originating-staff-member), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-orders-by-originating-staff-member.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag orders by originating staff member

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
