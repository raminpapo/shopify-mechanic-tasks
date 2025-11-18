# README.md

## File Metadata

- **Path**: `docs/send-an-email-when-a-purchase-is-made-from-a-certain-collection/README.md`
- **Type**: Markdown
- **Size**: 2712 bytes (49 lines, ~262 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send an email when a purchase is made from a certain collection

Tags: Collections, Email, Orders

This task will monitor incoming orders for any products that are included in the collection you choose. [Learn where to find the collection ID.](https://learn.mechanic.dev/techniques/finding-a-resource-id)

* View in the task library: [tasks.mechanic.dev/send-an-email-when-a-purchase-is-made-from-a-certain-collection](https://tasks.mechanic.dev/send-an-email-when-a-purchase-is-made-from-a-certain-collection)
* Task JSON, for direct import: [task.json](../../tasks/send-an-email-when-a-purchase-is-made-from-a-certain-collection.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "required_collection_id__number_required": "",
  "email_address__required": "",
  "email_subject__required": "New purchase for LINE_ITEM_TITLES, from COLLECTION_TITLE",
  "email_body__multiline_required": "Hello,\n\nOrder {{ order.name }} includes LINE_ITEM_TITLES, from COLLECTION_TITLE.\n\n<a href=\"https://{{ shop.domain }}/admin/orders/{{ order.id }}\">Manage this order in Shopify</a>\n\nThanks,\n-Mechanic, for {{ shop.name }}"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/orders/paid
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task will monitor incoming orders for any products that are included in the collection you choose. [Learn where to find the collection ID.](https://learn.mechanic.dev/techniques/finding-a-resource-id)

Please note: This task _does not_ determine what collection the customer may have been browsing when they added the product to the cart. This task simply checks to see which collections contain each purchased product, looking for a match with the collection you choose.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-an-email-when-a-purchase-is-made-from-a-certain-collection), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-an-email-when-a-purchase-is-made-from-a-certain-collection.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send an email when a purchase is made from a certain collection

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
