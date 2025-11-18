# README.md

## File Metadata

- **Path**: `docs/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated/README.md`
- **Type**: Markdown
- **Size**: 2008 bytes (34 lines, ~208 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-add phone numbers to unfulfilled orders, when the customer is updated

Tags: Customers, Fulfillment

When a customer update occurs, if the customer has a phone number on file, this task will look for unshipped or partially shipped orders that don't yet have a phone number on file, and will add the customer's phone number to those orders.

* View in the task library: [tasks.mechanic.dev/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated](https://tasks.mechanic.dev/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated)
* Task JSON, for direct import: [task.json](../../tasks/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated.json)
* Preview task code: [script.liquid](./script.liquid)

## Subscriptions

```liquid
shopify/customers/update
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

When a customer update occurs, if the customer has a phone number on file, this task will look for unshipped or partially shipped orders that don't yet have a phone number on file, and will add the customer's phone number to those orders.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-add-phone-numbers-to-unfulfilled-orders-when-the-customer-is-updated.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-add phone numbers to unfulfilled orders, when the customer is updated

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
