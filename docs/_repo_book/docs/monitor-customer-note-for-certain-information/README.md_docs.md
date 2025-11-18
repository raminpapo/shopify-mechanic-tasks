# README.md

## File Metadata

- **Path**: `docs/monitor-customer-note-for-certain-information/README.md`
- **Type**: Markdown
- **Size**: 2658 bytes (50 lines, ~303 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Monitor customer note for certain information

Tags: Customer Notes, Customers, Watch

Use this task to keep an eye on the contents of a customer's note. When the text you want to watch for is added (e.g. "Authorization number:", or "VAT Registration Number:", or anything else!), Mechanic will add the tag of your choice to the customer, and optionally send you a notification email.

* View in the task library: [tasks.mechanic.dev/monitor-customer-note-for-certain-information](https://tasks.mechanic.dev/monitor-customer-note-for-certain-information)
* Task JSON, for direct import: [task.json](../../tasks/monitor-customer-note-for-certain-information.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "text_to_watch_for_in_the_customer_note__required": null,
  "require_a_case_sensitive_match__boolean": null,
  "customer_tag_to_apply__required": null,
  "staff_notification_email_recipient__email": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/customers/create
shopify/customers/update
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to keep an eye on the contents of a customer's note. When the text you want to watch for is added (e.g. "Authorization number:", or "VAT Registration Number:", or anything else!), Mechanic will add the tag of your choice to the customer, and optionally send you a notification email.

Please note: Mechanic uses the absence of this task's tag to determine if any work should be done. This means that if the tag Mechanic adds is later removed, and if the customer note still has the matching text, Mechanic will re-tag the customer (and re-send a notification email, if configured) the next time the customer is updated.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/monitor-customer-note-for-certain-information), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/monitor-customer-note-for-certain-information.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Monitor customer note for certain information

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
