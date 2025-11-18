# send-email-notification-when-items-are-returned.json

## File Metadata

- **Path**: `tasks/send-email-notification-when-items-are-returned.json`
- **Type**: JSON
- **Size**: 2959 bytes (23 lines, ~281 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task to get an email alert with a list of the returned items whenever a return is marked as closed.\n\nNote: this event will not occur when returns or exchanges are made via a POS terminal.",
  "halt_action_run_sequence_on_error": false,
  "name": "Send email notification when items are returned",
  "online_store_javascript": null,
  "options": {
    "email_recipients__array_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "preview_event_definitions": [],
  "script": "{% assign email_recipients = options.email_recipients__array_required %}\n\n{% if event.topic == \"shopify/returns/close\" %}\n  {% capture query %}\n    query {\n      return(id: {{ return.admin_graphql_api_id | json }}) {\n        name\n        returnLineItems(first: 100) {\n          nodes {\n            quantity\n            returnReason\n            fulfillmentLineItem {\n              lineItem {\n                name\n                sku\n              }\n            }\n          }\n        }\n      }\n    }  \n  {% endcapture %}\n  \n  {% assign result = query | shopify %}\n  \n  {% if event.preview %}\n    {% capture result_json %}\n      {\n        \"data\": {\n          \"return\": {\n            \"name\": \"#PREVIEW-R1\",\n            \"returnLineItems\": {\n              \"nodes\": [\n                {\n                  \"quantity\": 1,\n                  \"returnReason\": \"STYLE\",\n                  \"fulfillmentLineItem\": {\n                    \"lineItem\": {\n                      \"name\": \"Widget - Chartreuse\",\n                      \"sku\": \"WDGT-CHRTRS\"\n                    }\n                  }\n                }\n              ]\n            }\n          }\n        }\n      }\n    {% endcapture %}\n  \n    {% assign result = result_json | parse_json %}\n  {% endif %}\n  \n  {% capture email_subject %}ALERT: New return {{ result.data.return.name }}{% endcapture %}\n\n  {% capture email_body -%}\n    Returned items\n    ==============\n    {% for return_line_item in result.data.return.returnLineItems.nodes %}\n      Title: <strong>{{ return_line_item.fulfillmentLineItem.lineItem.name }}</strong>\n      SKU: <strong>{{ return_line_item.fulfillmentLineItem.lineItem.sku }}</strong>\n      Quantity: <strong>{{ return_line_item.quantity }}</strong>\n      Reason: <strong>{{ return_line_item.returnReason }}</strong>\n    {% endfor %}\n  {% endcapture %}\n\n  {% action \"email\" %}\n    {\n      \"to\": {{ email_recipients | json }},\n      \"subject\": {{ email_subject | json }},\n      \"body\": {{ email_body | newline_to_br | json }},\n      \"reply_to\": {{ shop.customer_email | json }},\n      \"from_display_name\": {{ shop.name | json }}\n    }\n  {% endaction %}\n{% endif %}",
  "subscriptions": [
    "shopify/returns/close"
  ],
  "subscriptions_template": "shopify/returns/close",
  "tags": [
    "Alert",
    "Email",
    "Returns"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 12 top-level keys. Name: "Send email notification when items are returned". 

## Detailed Analysis

**JSON Structure:**

- `docs`: string
- `halt_action_run_sequence_on_error`: boolean
- `name`: string
- `online_store_javascript`: object
- `options`: object
- `order_status_javascript`: object
- `perform_action_runs_in_sequence`: boolean
- `preview_event_definitions`: Array
- `script`: string
- `subscriptions`: Array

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
