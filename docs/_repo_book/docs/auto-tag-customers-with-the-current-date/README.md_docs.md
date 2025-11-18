# README.md

## File Metadata

- **Path**: `docs/auto-tag-customers-with-the-current-date/README.md`
- **Type**: Markdown
- **Size**: 2466 bytes (54 lines, ~266 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag new customers with the current date

Tags: Auto-Tag, Customers

Use this task to tag incoming customers with the current date/time, using the format of your choice, and optionally a prefix and suffix. If you like, enable "Wait until the customer is enabled" to apply the tag when the customer's online account is activated, rather than when the customer is first created.

* View in the task library: [tasks.mechanic.dev/auto-tag-customers-with-the-current-date](https://tasks.mechanic.dev/auto-tag-customers-with-the-current-date)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-customers-with-the-current-date.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tag_date_format__required": "%Y%m%d",
  "tag_prefix": "signup-",
  "tag_suffix": null,
  "wait_until_the_customer_is_enabled__boolean": null
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{% if options.wait_until_the_customer_is_enabled__boolean %}
  shopify/customers/enable
{% else %}
  shopify/customers/create
{% endif %}
shopify/customers/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Use this task to tag incoming customers with the current date/time, using the format of your choice, and optionally a prefix and suffix. If you like, enable "Wait until the customer is enabled" to apply the tag when the customer's online account is activated, rather than when the customer is first created.

To customize the date/time format, use an "strftime" reference, like [www.strfti.me](http://www.strfti.me/).

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-customers-with-the-current-date), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-customers-with-the-current-date.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag new customers with the current date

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
