# auto-tag-customers-with-locksmith-passcodes-used.json

## File Metadata

- **Path**: `tasks/auto-tag-customers-with-locksmith-passcodes-used.json`
- **Type**: JSON
- **Size**: 2046 bytes (23 lines, ~179 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Are you using [Locksmith](https://apps.shopify.com/locksmith?utm_source=mechanic&utm_medium=task-library) for access control on your online store? Use this task to tag customers with the [passcode keys](https://docs.uselocksmith.com/article/164-passcode-keys) they've used.\n\nNotes: After installing this task, email [team@uselocksmith.com](mailto:team@uselocksmith.com) and ask to have your Locksmith webhooks sent to Mechanic.",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag customers with Locksmith passcodes used",
  "online_store_javascript": null,
  "options": {
    "echo_all_locksmith_session_pings__boolean": false
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% if event.preview %}\n  {% capture event_json %}\n    {\n      \"preview\": true,\n      \"data\": {\n        \"customer\": {\n          \"admin_graphql_api_id\": \"gid://shopify/Customer/1234567890\"\n        },\n        \"params\": {\n          \"passcode\": \"passcode\"\n         }\n      }\n    }\n  {% endcapture %}\n\n  {% assign event = event_json | parse_json %}\n{% endif %}\n\n{% if options.echo_all_locksmith_session_pings__boolean %}\n  {% action \"echo\", event_data: event.data %}\n{% endif %}\n\n{% assign customer_admin_graphql_api_id = event.data.customer.admin_graphql_api_id %}\n{% assign passcode = event.data.params.passcode %}\n\n{% log\n  customer_admin_graphql_api_id: customer_admin_graphql_api_id,\n  passcode: passcode\n%}\n\n{% if customer_admin_graphql_api_id and passcode %}\n  {% action \"shopify\" %}\n    mutation {\n      tagsAdd(\n        id: {{ customer_admin_graphql_api_id | json }}\n        tags: {{ passcode | json }}\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "locksmith/sessions/ping"
  ],
  "subscriptions_template": "locksmith/sessions/ping",
  "tags": [
    "Access Control",
    "Auto-Tag",
    "Customers",
    "Locksmith"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag customers with Locksmith passcodes used". 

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
