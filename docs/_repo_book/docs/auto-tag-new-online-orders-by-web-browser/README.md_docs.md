# README.md

## File Metadata

- **Path**: `docs/auto-tag-new-online-orders-by-web-browser/README.md`
- **Type**: Markdown
- **Size**: 1945 bytes (49 lines, ~201 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag new online orders by web browser

Tags: Auto-Tag, Order Attributes, Web Browser

This task monitors incoming orders, and tags them with information about the customer's web browser.

* View in the task library: [tasks.mechanic.dev/auto-tag-new-online-orders-by-web-browser](https://tasks.mechanic.dev/auto-tag-new-online-orders-by-web-browser)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-new-online-orders-by-web-browser.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "include_browser_version__boolean": false
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create
mechanic/user/trigger
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task monitors incoming orders, and tags them with information about the customer's web browser.

This task will monitor incoming orders, and tag them if the browser name can be derived from the order information.

Run this task manually to scan your existing orders, and tag them as appropriate.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-new-online-orders-by-web-browser), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-new-online-orders-by-web-browser.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag new online orders by web browser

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
