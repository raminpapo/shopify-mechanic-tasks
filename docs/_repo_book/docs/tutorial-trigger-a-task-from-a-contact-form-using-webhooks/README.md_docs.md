# README.md

## File Metadata

- **Path**: `docs/tutorial-trigger-a-task-from-a-contact-form-using-webhooks/README.md`
- **Type**: Markdown
- **Size**: 3163 bytes (56 lines, ~307 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Tutorial: Trigger a task from a contact form, using webhooks

Tags: Tutorial

This is the companion task for the [Triggering tasks from a contact form](https://learn.mechanic.dev/resources/tutorials/triggering-tasks-from-a-contact-form) tutorial.

* View in the task library: [tasks.mechanic.dev/tutorial-trigger-a-task-from-a-contact-form-using-webhooks](https://tasks.mechanic.dev/tutorial-trigger-a-task-from-a-contact-form-using-webhooks)
* Task JSON, for direct import: [task.json](../../tasks/tutorial-trigger-a-task-from-a-contact-form-using-webhooks.json)
* Preview task code:
  * [script.liquid](./script.liquid)
  * [online_store_javascript.js.liquid](./online_store_javascript.js.liquid)

## Default options

```json
{
  "recipient_email_address__email_required": "crm_imports@example.com",
  "email_subject__required": "Contact form submission for CRM: {{ \"now\" | date: \"%Y-%m-%d %H:%M\" }}",
  "email_body__required_multiline": "Hello,\n\nPlease find the attached CSV. Thanks!\n\n-Mechanic, for {{ shop.name }}",
  "csv_attachment_filename__required": "contact-form-for-crm-{{ \"now\" | date: \"%s\" }}",
  "mechanic_webhook_url__required": ""
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
user/webhook/form
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

This is the companion task for the [Triggering tasks from a contact form](https://learn.mechanic.dev/resources/tutorials/triggering-tasks-from-a-contact-form) tutorial.

This task is triggered via Mechanic webhook, and includes JavaScript that calls this webhook when a contact form is submitted on your online Shopify store. This task's included JavaScript listens for a `submit` event on that form, sends the form data to your Mechanic webhook, and then allows that form to continue submission normally. In this way, the task augments the contact form's original functionality, instead of replacing that functionality.

This task requires additional setup, including configuring a Mechanic webhook for your store, and adjusting the task's JavaScript to account for your contact form HTML. To use this task, make sure to start with the tutorial itself:

https://learn.mechanic.dev/resources/tutorials/triggering-tasks-from-a-contact-form

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/tutorial-trigger-a-task-from-a-contact-form-using-webhooks), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/tutorial-trigger-a-task-from-a-contact-form-using-webhooks.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Tutorial: Trigger a task from a contact form, using webhooks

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
