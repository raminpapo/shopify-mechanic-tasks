# README.md

## File Metadata

- **Path**: `docs/demonstration-auto-tag-new-orders-with-reconciliation/README.md`
- **Type**: Markdown
- **Size**: 2613 bytes (58 lines, ~251 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Demonstration: Auto-tag new orders, with scheduled reconciliation

Tags: Demonstration, Orders, Tag

This task illustrates Shopify's recommendation of implementing reconciliation, in the case of missing Shopify events. This implementation handles the rare case that Shopify fails to deliver a webhook (orders/create, in this example), by scanning for unprocessed orders every 15 minutes.

* View in the task library: [tasks.mechanic.dev/demonstration-auto-tag-new-orders-with-reconciliation](https://tasks.mechanic.dev/demonstration-auto-tag-new-orders-with-reconciliation)
* Task JSON, for direct import: [task.json](../../tasks/demonstration-auto-tag-new-orders-with-reconciliation.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "run_on_order_create__boolean": true,
  "reconcile_every_15_minutes__boolean": true,
  "reconcile_on_manual_run__boolean": true
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% if options.run_on_order_create__boolean %}
  shopify/orders/create
{% endif %}

{% if options.reconcile_every_15_minutes__boolean %}
  mechanic/scheduler/15min
{% endif %}

{% if options.reconcile_on_manual_run__boolean %}
  mechanic/user/trigger
{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task illustrates Shopify's recommendation of implementing reconciliation, in the case of missing Shopify events. This implementation handles the rare case that Shopify fails to deliver a webhook (orders/create, in this example), by scanning for unprocessed orders every 15 minutes.

To learn more about this kind of scenario, see https://learn.mechanic.dev/core/shopify/events/reconciling-missing-events.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/demonstration-auto-tag-new-orders-with-reconciliation), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/demonstration-auto-tag-new-orders-with-reconciliation.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Demonstration: Auto-tag new orders, with scheduled reconciliation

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
