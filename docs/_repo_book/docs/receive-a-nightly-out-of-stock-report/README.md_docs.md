# README.md

## File Metadata

- **Path**: `docs/receive-a-nightly-out-of-stock-report/README.md`
- **Type**: Markdown
- **Size**: 2102 bytes (47 lines, ~225 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Receive a nightly out-of-stock report

Tags: Email, Inventory, Low Stock, Report, Schedule

Based on an out-of-stock threshold you define, this task sends you an email summary (with CSV attachment) of all variants that are out of stock in any location. Run this task manually to receive the report on demand.

* View in the task library: [tasks.mechanic.dev/receive-a-nightly-out-of-stock-report](https://tasks.mechanic.dev/receive-a-nightly-out-of-stock-report)
* Task JSON, for direct import: [task.json](../../tasks/receive-a-nightly-out-of-stock-report.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "out_of_stock_quantity__number_required": 0,
  "report_recipient_email__email_required": null,
  "report_subject__required": "Out of stock report ({{ \"now\" | date: \"%Y-%m-%d\" }})"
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

Based on an out-of-stock threshold you define, this task sends you an email summary (with CSV attachment) of all variants that are out of stock in any location. Run this task manually to receive the report on demand.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/receive-a-nightly-out-of-stock-report), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/receive-a-nightly-out-of-stock-report.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Receive a nightly out-of-stock report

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
