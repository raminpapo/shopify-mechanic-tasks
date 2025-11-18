# auto-tag-orders-by-shipping-address-country.json

## File Metadata

- **Path**: `tasks/auto-tag-orders-by-shipping-address-country.json`
- **Type**: JSON
- **Size**: 2004 bytes (22 lines, ~198 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "This task automatically adds the tag of your choice to incoming orders, based on the country in the order's shipping address.\n\nBegin by clicking the __Add item__ link next to the _Tags to apply and country codes_ field. Enter tags on the left (one per row), and for each tag add one or more two-character country codes on the right, separated by commas. Country codes should be entered in all caps. [Find country codes here.](https://help.shopify.com/en/api/storefront-api/reference/enum/countrycode)\n\nExample input: Central America > BZ,CR,SV,GT,HN,NI,PA",
  "halt_action_run_sequence_on_error": false,
  "name": "Auto-tag orders by shipping address country",
  "online_store_javascript": null,
  "options": {
    "tags_to_apply_and_country_codes__keyval_required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign tags_to_apply_and_country_codes = options.tags_to_apply_and_country_codes__keyval_required %}    \n\n{% if event.preview %}\n  {% assign order = '{\"admin_graphql_api_id\": \"gid://shopify/Order/1234567890\"}' | parse_json %}\n  {% assign order[\"shipping_address\"] = hash %}\n  {% assign order[\"shipping_address\"][\"country_code\"] = tags_to_apply_and_country_codes.first.last %}\n{% endif %}\n\n{% for tag_to_apply_and_country_codes in tags_to_apply_and_country_codes %}\n  {% if tag_to_apply_and_country_codes.last contains order.shipping_address.country_code %}\n    {% action \"shopify\" %}\n      mutation {\n        tagsAdd(\n          id: {{ order.admin_graphql_api_id | json }}\n          tags: {{ tag_to_apply_and_country_codes.first | json }}\n        ) {\n          userErrors {\n            field\n            message\n          }\n        }\n      }\n    {% endaction %}\n\n    {% break %}\n  {% endif %}\n{% endfor %}",
  "subscriptions": [
    "shopify/orders/create"
  ],
  "subscriptions_template": "shopify/orders/create",
  "tags": [
    "Auto-Tag",
    "Orders",
    "Shipping"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Auto-tag orders by shipping address country". 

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
