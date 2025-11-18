# add-new-customers-to-getresponse.json

## File Metadata

- **Path**: `tasks/add-new-customers-to-getresponse.json`
- **Type**: JSON
- **Size**: 1538 bytes (22 lines, ~155 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Does what it says on the tin. :) Provide your GetResponse API key (found under the account menu, under \"Integrations & API\" and \"API\") and a list token (found in the settings for your list – look for 5-6 letters and numbers), and Mechanic will automatically send each new customer account (full name and email address) over to GetResponse.",
  "halt_action_run_sequence_on_error": false,
  "name": "Add new customers to GetResponse",
  "online_store_javascript": null,
  "options": {
    "getresponse_api_key__required": null,
    "getresponse_list_token__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% capture customer_name %}{{ customer.first_name }} {{ customer.last_name }}{% endcapture %}\n\n{\n  \"action\": {\n    \"type\": \"http\",\n    \"options\": {\n      \"method\": \"post\",\n      \"url\": \"https://api.getresponse.com/v3/contacts\",\n      \"headers\": {\n        \"X-Auth-Token\": \"api-key {{ options.getresponse_api_key__required }}\"\n      },\n      \"body\": {\n        \"name\": {{ customer_name | json }},\n        \"email\": {{ customer.email | json }},\n        \"campaign\": {\n          \"campaignId\": {{ options.getresponse_list_token__required | json }}\n        },\n        \"tags\": [],\n        \"customFieldValues\": []\n      }\n    }\n  }\n}",
  "subscriptions": [
    "shopify/customers/create"
  ],
  "subscriptions_template": "shopify/customers/create",
  "tags": [
    "Customers",
    "External API"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Add new customers to GetResponse". 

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

**Security Considerations:**

- May contain API key references - verify no secrets are committed

## Testing and Validation

Testing should be performed according to project standards.
