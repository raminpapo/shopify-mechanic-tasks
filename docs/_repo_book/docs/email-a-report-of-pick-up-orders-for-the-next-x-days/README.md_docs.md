# README.md

## File Metadata

- **Path**: `docs/email-a-report-of-pick-up-orders-for-the-next-x-days/README.md`
- **Type**: Markdown
- **Size**: 2313 bytes (49 lines, ~251 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Email a report of pick-up orders for the next x days

Tags: Email, Orders, Pick-up

Using Zapiet to track store pickups? This task filters for orders that are tagged by Zapiet for pickup, and emails you a report of how many orders are scheduled for each of the next few days. Useful for scanning the week ahead, and blacking out dates that are at capacity.

* View in the task library: [tasks.mechanic.dev/email-a-report-of-pick-up-orders-for-the-next-x-days](https://tasks.mechanic.dev/email-a-report-of-pick-up-orders-for-the-next-x-days)
* Task JSON, for direct import: [task.json](../../tasks/email-a-report-of-pick-up-orders-for-the-next-x-days.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tagged_with__required": "Pickup Order",
  "date_tag_format__required": "%d-%m-%Y",
  "days_ahead__number_required": 7,
  "email_recipient__email_required": null,
  "email_subject__required": "Pickup orders by date"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
mechanic/user/trigger
mechanic/scheduler/daily
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Using Zapiet to track store pickups? This task filters for orders that are tagged by Zapiet for pickup, and emails you a report of how many orders are scheduled for each of the next few days. Useful for scanning the week ahead, and blacking out dates that are at capacity.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/email-a-report-of-pick-up-orders-for-the-next-x-days), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/email-a-report-of-pick-up-orders-for-the-next-x-days.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Email a report of pick-up orders for the next x days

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
