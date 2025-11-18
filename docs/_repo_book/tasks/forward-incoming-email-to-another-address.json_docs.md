# forward-incoming-email-to-another-address.json

## File Metadata

- **Path**: `tasks/forward-incoming-email-to-another-address.json`
- **Type**: JSON
- **Size**: 1345 bytes (20 lines, ~145 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task monitors for [incoming mail](https://learn.mechanic.dev/platform/email/receiving-email), sent directly to your Mechanic account, and forwards all of it (including attachments) to the address of your choice. (Note that only emails less than 10MB in total size will be sent.)",
  "halt_action_run_sequence_on_error": false,
  "name": "Forward incoming email to another address",
  "online_store_javascript": null,
  "options": {
    "email_recipient__email_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign attachments = hash %}\n{% for attachment in email.attachments %}\n  {% assign attachments[attachment.name] = hash %}\n  {% assign attachments[attachment.name][\"base64\"] = attachment.content %}\n{% endfor %}\n\n{% action \"email\" %}\n  {\n    \"to\": {{ options.email_recipient__email_required | json }},\n    \"subject\": {{ email.subject | json }},\n    \"body\": {{ email.html_body | json }},\n    \"reply_to\": {{ email.from | json }},\n    \"from_display_name\": {{ email.from_name | append: \" (via Mechanic)\" | json }},\n    \"attachments\": {{ attachments | json }}\n  }\n{% endaction %}",
  "subscriptions": [
    "mechanic/emails/received"
  ],
  "subscriptions_template": "mechanic/emails/received",
  "tags": [
    "Email"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Forward incoming email to another address". 

## Detailed Analysis

**JSON Structure:**

- `docs`: string
- `halt_action_run_sequence_on_error`: boolean
- `name`: string
- `online_store_javascript`: object
- `options`: object
- `order_status_javascript`: object
- `perform_action_runs_in_sequence`: boolean
- `script`: string
- `subscriptions`: Array
- `subscriptions_template`: string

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
