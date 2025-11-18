# README.md

## File Metadata

- **Path**: `docs/unpublish-products-when-tagged/README.md`
- **Type**: Markdown
- **Size**: 1854 bytes (48 lines, ~180 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Unpublish products when tagged

Tags: Products, Tag, Unpublish

This task watches for certain product tags, and removes the product from the selected sales channel(s) when those tags are found.

* View in the task library: [tasks.mechanic.dev/unpublish-products-when-tagged](https://tasks.mechanic.dev/unpublish-products-when-tagged)
* Task JSON, for direct import: [task.json](../../tasks/unpublish-products-when-tagged.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "product_tags_to_watch_for__required_array": null,
  "require_product_to_have_all_given_tags_before_unpublishing__boolean": null,
  "sales_channel_names__required_array": [
    "Online Store"
  ]
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/products/update
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task watches for certain product tags, and removes the product from the selected sales channel(s) when those tags are found.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/unpublish-products-when-tagged), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/unpublish-products-when-tagged.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Unpublish products when tagged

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
