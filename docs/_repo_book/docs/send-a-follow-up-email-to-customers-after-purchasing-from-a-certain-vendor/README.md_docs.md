# README.md

## File Metadata

- **Path**: `docs/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor/README.md`
- **Type**: Markdown
- **Size**: 2657 bytes (49 lines, ~264 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send a follow-up email to customers after purchasing from a certain vendor

Tags: Customers, Email, Reviews, Vendor

This task will send a follow-up email to your customer after their order is paid, waiting for a configurable number of days before doing so.

* View in the task library: [tasks.mechanic.dev/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor](https://tasks.mechanic.dev/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor)
* Task JSON, for direct import: [task.json](../../tasks/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "product_vendor__required": null,
  "email_subject__required": "Following up on your order ({{ order.name }})",
  "email_body__required_multiline": "Hello,\n\nThanks for ordering a (add your vendor!) product from {{ shop.name }}! Here's some important information you need to know...\n\nThanks,\n{{ shop.name }}",
  "number_of_days_to_wait_before_sending_email__number": ""
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/create{% if options.number_of_days_to_wait_before_sending_email__number != blank %}+{{ options.number_of_days_to_wait_before_sending_email__number }}.days{% endif %}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task will send a follow-up email to your customer after their order is paid, waiting for a configurable number of days before doing so.

This task will send a follow-up email to your customer after their order is paid. Configure it with the name of the vendor to watch for. The vendor name is case-sensitive!

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-a-follow-up-email-to-customers-after-purchasing-from-a-certain-vendor.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send a follow-up email to customers after purchasing from a certain vendor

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
