# README.md

## File Metadata

- **Path**: `docs/auto-tag-orders-with-utm-parameters/README.md`
- **Type**: Markdown
- **Size**: 2081 bytes (50 lines, ~200 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag orders with UTM parameters

Tags: Auto-Tag, Marketing, Orders

This task automatically tags incoming orders with the UTM campaign, content, medium, source, and/or term associated with the customer's visit. Run this task manually to tag your existing orders.

* View in the task library: [tasks.mechanic.dev/auto-tag-orders-with-utm-parameters](https://tasks.mechanic.dev/auto-tag-orders-with-utm-parameters)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-orders-with-utm-parameters.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tag_with_utm_campaign__boolean": null,
  "tag_with_utm_content__boolean": null,
  "tag_with_utm_medium__boolean": null,
  "tag_with_utm_source__boolean": null,
  "tag_with_utm_term__boolean": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create+2.minutes
mechanic/user/trigger
mechanic/shopify/bulk_operation
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task automatically tags incoming orders with the UTM campaign, content, medium, source, and/or term associated with the customer's visit. Run this task manually to tag your existing orders.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-orders-with-utm-parameters), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-orders-with-utm-parameters.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag orders with UTM parameters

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
