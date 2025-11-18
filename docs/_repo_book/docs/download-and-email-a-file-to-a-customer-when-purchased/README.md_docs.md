# README.md

## File Metadata

- **Path**: `docs/download-and-email-a-file-to-a-customer-when-purchased/README.md`
- **Type**: Markdown
- **Size**: 2803 bytes (50 lines, ~299 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Download and email a file to a customer, when purchased

Tags: Download, Email, Files, Orders

This task watches for newly-paid orders. When an order contains a certain line item, this task retrieves a file from the URL of your choice, and emails that file to the customer. Because URLs are easier to share, this makes for a safer way to distribute downloadable materials.

* View in the task library: [tasks.mechanic.dev/download-and-email-a-file-to-a-customer-when-purchased](https://tasks.mechanic.dev/download-and-email-a-file-to-a-customer-when-purchased)
* Task JSON, for direct import: [task.json](../../tasks/download-and-email-a-file-to-a-customer-when-purchased.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "required_line_item_title__required": "Course",
  "email_subject__required": "Here's your purchased course! (Order {{ order.name }})",
  "email_body__required_multiline": "Hey there! Thanks for purchasing this course. You'll find the PDF attached to this email. :)\n\nThanks,\n{{ shop.name }}",
  "attachment_filename__required": "Course for order {{ order.name }}.pdf",
  "attachment_url__required": "https://example.com/course.pdf"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/paid
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task watches for newly-paid orders. When an order contains a certain line item, this task retrieves a file from the URL of your choice, and emails that file to the customer. Because URLs are easier to share, this makes for a safer way to distribute downloadable materials.

Shopify allows file uploads via the "Files" page. Once uploaded, you'll receive a URL which can be used for this task. [Learn how to upload files to Shopify.](https://help.shopify.com/en/manual/sell-online/online-store/file-uploads#upload-a-file-on-the-files-page)

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/download-and-email-a-file-to-a-customer-when-purchased), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/download-and-email-a-file-to-a-customer-when-purchased.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Download and email a file to a customer, when purchased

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
