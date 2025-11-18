# README.md

## File Metadata

- **Path**: `docs/auto-publish-products-by-tag/README.md`
- **Type**: Markdown
- **Size**: 2330 bytes (48 lines, ~271 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto publish products by tag

Tags: Products, Publish, Sales Channel, Unpublish

This task runs when products are updated (which includes product creation) and manages publishing to the configured sales channels, according to whether or not the product has a certain tag. Products with the tag will be published on ALL of the configured sales channels; and those without the product tag will be unpublished from them.

* View in the task library: [tasks.mechanic.dev/auto-publish-products-by-tag](https://tasks.mechanic.dev/auto-publish-products-by-tag)
* Task JSON, for direct import: [task.json](../../tasks/auto-publish-products-by-tag.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "sales_channel_names__array_required": [],
  "product_tag__required": ""
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/products/update
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task runs when products are updated (which includes product creation) and manages publishing to the configured sales channels, according to whether or not the product has a certain tag. Products with the tag will be published on ALL of the configured sales channels; and those without the product tag will be unpublished from them.

Run this task manually to scan your entire product catalog, publishing and unpublishing products by the presence or absence of the configured product tag.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-publish-products-by-tag), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-publish-products-by-tag.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto publish products by tag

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
