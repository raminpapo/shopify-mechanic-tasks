# script.liquid

## File Metadata

- **Path**: `docs/demonstration-write-to-a-customer-metafield/script.liquid`
- **Type**: Liquid Template
- **Size**: 2433 bytes (94 lines, ~254 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign customer_id = options.customer_id__number_required %}
{% assign metafield_namespace = options.metafield_namespace__required %}
{% assign metafield_key = options.metafield_key__required %}
{% assign metafield_value = options.metafield_value__required %}

{% assign customer = shop.customers[customer_id] %}
{% assign existing_metafield = customer.metafields | where: "namespace", metafield_namespace | where: "key", metafield_key | first %}

{% if options.use_rest_api__boolean %}
  {% action "shopify" %}
    [
      "update",
      [
        "customer",
        {{ customer_id | json }}
      ],
      {
        "metafields": [
          {
            "id": {{ existing_metafield.id | json }},
            "namespace": {{ metafield_namespace | json }},
            "key": {{ metafield_key | json }},
            "value": {{ metafield_value | json }},
            "type": "single_line_text_field"
          }
        ]
      }
    ]
  {% endaction %}

{% elsif options.use_graphql_api__boolean %}
  {% action "shopify" %}
    mutation {
      customerUpdate(
        input: {
          id: {{ customer.admin_graphql_api_id | json }}
          metafields: [
            {
              id: {{ existing_metafield.admin_graphql_api_id | json }}
              namespace: {{ metafield_namespace | json }}
              key: {{ metafield_key | json }}
              value: {{ metafield_value | json }}
              type: "single_line_text_field"
            }
          ]
        }
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}

{% elsif options.use_metafields_set_mutation__boolean %}
  {% action "shopify" %}
    mutation {
      metafieldsSet(
        metafields: [
          {
            ownerId: {{ customer.admin_graphql_api_id | json }}
            namespace: {{ metafield_namespace | json }}
            key: {{ metafield_key | json }}
            value: {{ metafield_value | json }}
            type: "single_line_text_field"
          }
        ]
      ) {
        metafields {
          id
          namespace
          key
          type
          value
          owner {
            ... on Customer {
              id
            }
          }
        }
        userErrors {
          code
          field
          message
        }
      }
    }
  {% endaction %}

{% else %}
  {% error "Choose at least one API option to continue. :)" %}
{% endif %}

```

## High-Level Overview

Source file containing 94 lines of code.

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
