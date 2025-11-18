# README.md

## File Metadata

- **Path**: `docs/fulfillment-failure-email/README.md`
- **Type**: Markdown
- **Size**: 1872 bytes (44 lines, ~214 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send an email alert on fulfillment failure

Tags: Alert, Email, Fulfillment

Get an alert email sent to you when your tracking service reports a fulfillment failure. This email contains a link to the order details, so you can jump in and resolve the issue for the customer without losing any time.

* View in the task library: [tasks.mechanic.dev/fulfillment-failure-email](https://tasks.mechanic.dev/fulfillment-failure-email)
* Task JSON, for direct import: [task.json](../../tasks/fulfillment-failure-email.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "email_recipient__required": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/fulfillment_events/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Get an alert email sent to you when your tracking service reports a fulfillment failure. This email contains a link to the order details, so you can jump in and resolve the issue for the customer without losing any time.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/fulfillment-failure-email), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/fulfillment-failure-email.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send an email alert on fulfillment failure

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
