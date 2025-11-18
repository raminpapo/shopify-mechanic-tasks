# README.md

## File Metadata

- **Path**: `docs/trigger-shopify-flow-with-a-time-delay/README.md`
- **Type**: Markdown
- **Size**: 2198 bytes (38 lines, ~221 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Trigger Shopify Flow with a time delay

Tags: Integration, Shopify Flow

This task does exactly as it sounds :) Add time delays to your Shopify Flow workflows. Choose your time delays by using offsets in the Subscriptions field. Learn more about [offsets here.](https://learn.mechanic.dev/core/tasks/subscriptions#offsets "Offsets")

* View in the task library: [tasks.mechanic.dev/trigger-shopify-flow-with-a-time-delay](https://tasks.mechanic.dev/trigger-shopify-flow-with-a-time-delay)
* Task JSON, for direct import: [task.json](../../tasks/trigger-shopify-flow-with-a-time-delay.json)
* Preview task code: [script.liquid](./script.liquid)

## Subscriptions

```liquid
shopify/orders/create+5.minutes
shopify/orders/create+5.days
shopify/orders/create+5.months
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task does exactly as it sounds :) Add time delays to your Shopify Flow workflows. Choose your time delays by using offsets in the Subscriptions field. Learn more about [offsets here.](https://learn.mechanic.dev/core/tasks/subscriptions#offsets "Offsets")

Easily modify this task to subscribe to any [Shopify webhook.](https://learn.mechanic.dev/platform/events/topics#shopify "Shopify webhook") Use either `product_id` or `order_id` or `customer_id` in the Mechanic Flow action to bring the corresponding object into context in Shopify Flow. 

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/trigger-shopify-flow-with-a-time-delay), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/trigger-shopify-flow-with-a-time-delay.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Trigger Shopify Flow with a time delay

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
