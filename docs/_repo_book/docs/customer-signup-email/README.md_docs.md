# README.md

## File Metadata

- **Path**: `docs/customer-signup-email/README.md`
- **Type**: Markdown
- **Size**: 2252 bytes (46 lines, ~243 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Send a customer signup email

Tags: Customers, Email, Signup

Super basic, super useful. :) Get an email alert whenever a customer account is created.

* View in the task library: [tasks.mechanic.dev/customer-signup-email](https://tasks.mechanic.dev/customer-signup-email)
* Task JSON, for direct import: [task.json](../../tasks/customer-signup-email.json)
* Preview task code: [script.liquid](./script.liquid)

## Default options

```json
{
  "to__email_required": "",
  "subject__required": "New customer: {% if customer.email %}{{ customer.email }}{% else %}#{{ customer.id }}{% endif %}",
  "body__multiline_required": "Hey there! A new customer has signed up. Here are their details:\n\nName: {% capture full_name %}{{ customer.first_name }} {{ customer.last_name }}{% endcapture %}{% if full_name != blank %}{{ full_name | strip }}{% else %}(none){% endif %}\nEmail: {{ customer.email | default: \"(none)\" }}\nPhone: {{ customer.phone | default: \"(none)\" }}\n{{ customer.note | strip }}\n\n<a href=\"https://{{ shop.myshopify_domain }}/admin/customers/{{ customer.id }}\" target=\"_blank\">Manage in Shopify</a>\n\nThanks,\n- Mechanic, for {{ shop.name }}"
}
```

[Learn about task options in Mechanic](https://learn.mechanic.dev/core/tasks/options)

## Subscriptions

```liquid
shopify/customers/create
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Super basic, super useful. :) Get an email alert whenever a customer account is created.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/customer-signup-email), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/customer-signup-email.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Send a customer signup email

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
