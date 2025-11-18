# demonstration-generate-a-file-and-upload-to-shopify.json

## File Metadata

- **Path**: `tasks/demonstration-generate-a-file-and-upload-to-shopify.json`
- **Type**: JSON
- **Size**: 1957 bytes (21 lines, ~184 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task demonstrates how one might use the Files action to generate a file, using the fileCreate GraphQL mutation to transfer the resulting file to Shopify for storage.",
  "halt_action_run_sequence_on_error": false,
  "name": "Demonstration: Generating a file and uploading it to Shopify",
  "online_store_javascript": null,
  "options": {},
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.topic == \"mechanic/user/trigger\" %}\n  {% action \"files\" %}\n    {\n      \"invoice.pdf\": {\n        \"pdf\": {\n          \"html\": \"<h1>Order #12345</h1>\\n<p>It's due!</p>\"\n        }\n      }\n    }\n  {% endaction %}\n{% elsif event.topic == \"mechanic/actions/perform\" %}\n  {% if event.preview %}\n    {% capture action_json %}\n      {\n        \"type\": \"files\",\n        \"run\": {\n          \"result\": {\n            \"invoice.pdf\": {\n              \"url\": \"https://usemechanic.com/file/0000/invoice.pdf\"\n            }\n          }\n        }\n      }\n    {% endcapture %}\n\n    {% assign action = action_json | parse_json %}\n  {% endif %}\n\n  {% if action.type == \"files\" %}\n    {% action \"shopify\" %}\n      mutation {\n        fileCreate(\n          files: [\n            {\n              originalSource: {{ action.run.result[\"invoice.pdf\"].url | json }}\n            }\n          ]\n        ) {\n          files {\n            fileStatus\n            fileErrors {\n              code\n              details\n              message\n            }\n          }\n          userErrors {\n            code\n            field\n            message\n          }\n        }\n      }\n    {% endaction %}\n  {% endif %}\n{% endif %}",
  "subscriptions": [
    "mechanic/user/trigger",
    "mechanic/actions/perform"
  ],
  "subscriptions_template": "mechanic/user/trigger\nmechanic/actions/perform",
  "tags": [
    "Demonstration",
    "Files",
    "PDF"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Demonstration: Generating a file and uploading it to Shopify". 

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
