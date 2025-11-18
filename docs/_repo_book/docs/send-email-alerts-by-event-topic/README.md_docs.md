# README.md

## File Metadata

- **Path**: `docs/send-email-alerts-by-event-topic/README.md`
- **Type**: Markdown
- **Size**: 3458 bytes (57 lines, ~408 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send email alerts by event topic

Tags: (not tagged!)

This task allows you to receive an email alert for any event topic supported by Mechanic. Configure the task with a list of email addresses to notify, an email subject, and one or more event topics, each paired with an email body that supports liquid output tags for the main object of each event (e.g. *shopify/products/create* can use attributes like `{{ product.id }}` or `{{ product.title }}`)

* View in the task library: [tasks.mechanic.dev/send-email-alerts-by-event-topic](https://tasks.mechanic.dev/send-email-alerts-by-event-topic)
* Task JSON, for direct import: [task.json](../../tasks/send-email-alerts-by-event-topic.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "emails_to_notify__array_required": null,
  "general_email_subject__required": "ALERT",
  "append_event_topic_to_email_subject__boolean": true,
  "event_topics_and_email_bodies__keyval_multiline_required": {
    "shopify/products/create": "Hi,\n\nProduct {{ product.id }} was created\n\nView the details in Shopify:\nOBJECT_LINK",
    "shopify/customers/create": "Hi\n\nCustomer {{ customer.id }} was created\n\nView the details in Shopify:\nOBJECT_LINK"
  }
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
{{ options.event_topics_and_email_bodies__keyval_multiline_required | keys | join: newline }}
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This task allows you to receive an email alert for any event topic supported by Mechanic. Configure the task with a list of email addresses to notify, an email subject, and one or more event topics, each paired with an email body that supports liquid output tags for the main object of each event (e.g. *shopify/products/create* can use attributes like `{{ product.id }}` or `{{ product.title }}`)

The task comes preloaded with the customers and products create event topics, along with sample email bodies. Configure to taste :) The full list of supported event topics can be found [here](https://docs.usemechanic.com/article/416-all-event-topics).

Note:
- The task will replace the __OBJECT_LINK__ string within the email body if present (and where it makes sense to do so) with an admin link to the Shopify object related to the event topic.
- Some event topics, like *shopify/products/update* and *shopify/inventory_levels/update*, can generate **a lot** of emails, so they should be used with caution.
- When using the *shopify/orders/edited* event topic, the original order can be referenced using `{{ order_edit.order }}`.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/send-email-alerts-by-event-topic), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/send-email-alerts-by-event-topic.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send email alerts by event topic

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
