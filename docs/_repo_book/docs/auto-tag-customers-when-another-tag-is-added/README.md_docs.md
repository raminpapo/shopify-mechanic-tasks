# README.md

## File Metadata

- **Path**: `docs/auto-tag-customers-when-another-tag-is-added/README.md`
- **Type**: Markdown
- **Size**: 2147 bytes (48 lines, ~221 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Auto-tag customers when another tag is added

Tags: Auto-Tag, Customers, Tag

Does exactly as it says. :) Optionally, use combinations of tags to require, and/or combinations of tags to add.

* View in the task library: [tasks.mechanic.dev/auto-tag-customers-when-another-tag-is-added](https://tasks.mechanic.dev/auto-tag-customers-when-another-tag-is-added)
* Task JSON, for direct import: [task.json](../../tasks/auto-tag-customers-when-another-tag-is-added.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "tags_to_watch_for_and_tags_to_add__keyval_required": null,
  "remove_tag_to_add_when_the_corresponding_tag_to_watch_for_is_removed__boolean": null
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

Does exactly as it says. :) Optionally, use combinations of tags to require, and/or combinations of tags to add.

Configure this task with customer tags to watch for on the left, and associated tags to add on the right. (Feel free to use comma-delimited lists on either side of that mapping!) This task will run whenever a customer is created or updated, tagging as configured.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/auto-tag-customers-when-another-tag-is-added), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/auto-tag-customers-when-another-tag-is-added.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Auto-tag customers when another tag is added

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
