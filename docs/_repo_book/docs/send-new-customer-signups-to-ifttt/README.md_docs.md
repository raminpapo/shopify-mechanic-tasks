# README.md

## File Metadata

- **Path**: `docs/send-new-customer-signups-to-ifttt/README.md`
- **Type**: Markdown
- **Size**: 2612 bytes (52 lines, ~304 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send new customer signups to IFTTT

Tags: Customers, IFTTT

Send yourself a text message, or blink your lights, or do whatever you like! This task is an example, more than anything, of what you can do by connecting Mechanic and IFTTT. Follow our guide (in the task documentation) to learn how to set up text message alerts for customer signups, and then customize any and every part of this task to your liking.

* View in the task library: [tasks.mechanic.dev/send-new-customer-signups-to-ifttt](https://tasks.mechanic.dev/send-new-customer-signups-to-ifttt)
* Task JSON, for direct import: [task.json](../../tasks/send-new-customer-signups-to-ifttt.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "ifttt_event__required": "shopify_customer_created",
  "value1__required": "{{ customer.email }}",
  "ifttt_key__required": null,
  "value2": null,
  "value3": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/customers/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Send yourself a text message, or blink your lights, or do whatever you like! This task is an example, more than anything, of what you can do by connecting Mechanic and IFTTT. Follow our guide (in the task documentation) to learn how to set up text message alerts for customer signups, and then customize any and every part of this task to your liking.

To get started with this task, follow our complete guide: [Triggering IFTTT applets](https://help.usemechanic.com/tutorials/triggering-ifttt-applets).

If you want to get started more directly, just fill in your IFTTT key, available in your [IFTTT Maker webhook settings](https://ifttt.com/services/maker_webhooks/settings).

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-new-customer-signups-to-ifttt), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-new-customer-signups-to-ifttt.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send new customer signups to IFTTT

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
