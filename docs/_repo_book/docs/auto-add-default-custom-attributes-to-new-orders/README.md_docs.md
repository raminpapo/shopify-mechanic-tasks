# README.md

## File Metadata

- **Path**: `docs/auto-add-default-custom-attributes-to-new-orders/README.md`
- **Type**: Markdown
- **Size**: 2315 bytes (46 lines, ~262 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-add default custom attributes to new orders

Tags: Order Attributes, Orders

Shopify allows orders to have custom attributes associated with them – and these attributes can be edited from within Shopify. Use this task to configure default attributes to be added to all new orders, providing an attribute name and (optionally) a value. Feel free to leave the value blank if you know you'll want to add your own values later, within Shopify.

* View in the task library: [tasks.mechanic.dev/auto-add-default-custom-attributes-to-new-orders](https://tasks.mechanic.dev/auto-add-default-custom-attributes-to-new-orders)
* Task JSON, for direct import: [task.json](../../tasks/auto-add-default-custom-attributes-to-new-orders.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "default_order_attributes_to_add__keyval_required": {
    "Assigned CSM": ""
  }
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Shopify allows orders to have custom attributes associated with them – and these attributes can be edited from within Shopify. Use this task to configure default attributes to be added to all new orders, providing an attribute name and (optionally) a value. Feel free to leave the value blank if you know you'll want to add your own values later, within Shopify.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-add-default-custom-attributes-to-new-orders), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-add-default-custom-attributes-to-new-orders.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-add default custom attributes to new orders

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
