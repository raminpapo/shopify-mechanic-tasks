# demonstration-web-fonts-in-pdfs.json

## File Metadata

- **Path**: `tasks/demonstration-web-fonts-in-pdfs.json`
- **Type**: JSON
- **Size**: 1368 bytes (22 lines, ~136 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task illustrates how to use a typeface from Google Fonts, embedding it in a generated PDF which is then emailed to the recipient of your choice.",
  "halt_action_run_sequence_on_error": false,
  "name": "Demonstration: Web fonts in PDFs",
  "online_store_javascript": null,
  "options": {
    "destination_email_address__email_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% capture html %}\n\n<link href=\"https://fonts.googleapis.com/css2?family=Liu+Jian+Mao+Cao&display=swap\" rel=\"stylesheet\">\n\n<style>\np {\n  font-family: 'Liu Jian Mao Cao', cursive;\n}\n</style>\n\n<p>Almost before we knew it, we had left the ground.</p>\n\n{% endcapture %}\n\n{% action \"email\" %}\n  {\n    \"to\": {{ options.destination_email_address__email_required | json }},\n    \"subject\": \"PDF test\",\n    \"body\": \"Please see the attached PDF. :)\",\n    \"reply_to\": {{ shop.customer_email | json }},\n    \"from_display_name\": {{ shop.name | json }},\n    \"attachments\": {\n      \"font-demo.pdf\": {\n        \"pdf\": {\n          \"html\": {{ html | json }}\n        }\n      }\n    }\n  }\n{% endaction %}",
  "subscriptions": [
    "mechanic/user/trigger"
  ],
  "subscriptions_template": "mechanic/user/trigger",
  "tags": [
    "Demonstration",
    "Files",
    "PDF"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Demonstration: Web fonts in PDFs". 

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
