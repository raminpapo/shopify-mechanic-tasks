# unpublish-a-certain-collection-daily.json

## File Metadata

- **Path**: `tasks/unpublish-a-certain-collection-daily.json`
- **Type**: JSON
- **Size**: 3786 bytes (28 lines, ~357 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "docs": "Use this task with the companion publishing task (see this task's documentation) to make a certain collection of products available on a schedule, and unavailable on another schedule.\n\nFor best results, pair this task with [Publish a certain collection, daily](https://usemechanic.com/task/publish-a-certain-collection-daily), from our task library.\n\nTo configure this task, enter the \"Collection ID\" for the collection you wish to unpublish. Refer to this [article](https://docs.usemechanic.com/article/360-how-do-i-find-an-id-for-a-product-collection-order-or-something-else) for assistance on finding Shopify object IDs.\n\nOut of the box, this task will unpublish everything in this collection at 6pm on weekdays, and 2pm on weekends. To adjust this, click the \"Show Advanced\" link, and tweak the \"Subscriptions\" setting to taste. Each line represents midnight in your shop's local timezone, plus whatever number of hours you prefer. For example, `mechanic/scheduler/tuesday+13.hours` would mean Tuesday at 1pm.",
  "halt_action_run_sequence_on_error": false,
  "name": "Unpublish a certain collection, daily",
  "online_store_javascript": null,
  "options": {
    "collection_id__required": null
  },
  "order_status_javascript": null,
  "perform_action_runs_in_sequence": false,
  "script": "{% assign collection = shop.collections[options.collection_id__required] %}\n\n{% if collection == blank and event.preview != true %}\n  {% error message: \"Collection ID does not exist in this shop. Refer to task notes for help on locating Shopify object IDs.\", collection_id: options.collection_id__required %}\n{% endif %}\n\n{% capture query %}\n  query {\n    publications(first: 250) {\n      edges {\n        node {\n          id\n          name\n        }\n      }\n    }\n  }\n{% endcapture %}\n\n{% assign result = query | shopify %}\n\n{% if event.preview %}\n  {% capture result_json %}\n    {\n      \"data\": {\n        \"publications\": {\n          \"edges\": [\n            {\n              \"node\": {\n                \"id\": \"gid://shopify/Publication/1234567890\",\n                \"name\": \"Online Store\"\n              }\n            }\n          ]\n        }\n      }\n    }\n  {% endcapture %}\n\n  {% assign result = result_json | parse_json %}\n\n  {% capture collection_json %}\n    {\n      \"products\": [\n        {\n          \"admin_graphql_api_id\": \"gid://shopify/Product/1234567890\"\n        }\n      ]\n    }\n  {% endcapture %}\n\n  {% assign collection = collection_json | parse_json %}\n{% endif %}\n\n{% assign online_store_publication = result.data.publications.edges | map: \"node\" | where: \"name\", \"Online Store\" | first %}\n\n{% for product in collection.products %}\n  {% action \"shopify\" %}\n    mutation {\n      publishableUnpublish(\n        id: {{ product.admin_graphql_api_id | json }}\n        input: {\n          publicationId: {{ online_store_publication.id | json }}\n        }\n      ) {\n        userErrors {\n          field\n          message\n        }\n      }\n    }\n  {% endaction %}\n{% endfor %}",
  "subscriptions": [
    "mechanic/scheduler/monday+18.hours",
    "mechanic/scheduler/tuesday+18.hours",
    "mechanic/scheduler/wednesday+18.hours",
    "mechanic/scheduler/thursday+18.hours",
    "mechanic/scheduler/friday+18.hours",
    "mechanic/scheduler/saturday+14.hours",
    "mechanic/scheduler/sunday+14.hours"
  ],
  "subscriptions_template": "mechanic/scheduler/monday+18.hours\nmechanic/scheduler/tuesday+18.hours\nmechanic/scheduler/wednesday+18.hours\nmechanic/scheduler/thursday+18.hours\nmechanic/scheduler/friday+18.hours\nmechanic/scheduler/saturday+14.hours\nmechanic/scheduler/sunday+14.hours",
  "tags": [
    "Collections",
    "Schedule",
    "Unpublish"
  ]
}

```

## High-Level Overview

This JSON file contains configuration data with 11 top-level keys. Name: "Unpublish a certain collection, daily". 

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
