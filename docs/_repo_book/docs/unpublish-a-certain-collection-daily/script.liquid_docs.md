# script.liquid

## File Metadata

- **Path**: `docs/unpublish-a-certain-collection-daily/script.liquid`
- **Type**: Liquid Template
- **Size**: 1673 bytes (74 lines, ~200 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign collection = shop.collections[options.collection_id__required] %}

{% if collection == blank and event.preview != true %}
  {% error message: "Collection ID does not exist in this shop. Refer to task notes for help on locating Shopify object IDs.", collection_id: options.collection_id__required %}
{% endif %}

{% capture query %}
  query {
    publications(first: 250) {
      edges {
        node {
          id
          name
        }
      }
    }
  }
{% endcapture %}

{% assign result = query | shopify %}

{% if event.preview %}
  {% capture result_json %}
    {
      "data": {
        "publications": {
          "edges": [
            {
              "node": {
                "id": "gid://shopify/Publication/1234567890",
                "name": "Online Store"
              }
            }
          ]
        }
      }
    }
  {% endcapture %}

  {% assign result = result_json | parse_json %}

  {% capture collection_json %}
    {
      "products": [
        {
          "admin_graphql_api_id": "gid://shopify/Product/1234567890"
        }
      ]
    }
  {% endcapture %}

  {% assign collection = collection_json | parse_json %}
{% endif %}

{% assign online_store_publication = result.data.publications.edges | map: "node" | where: "name", "Online Store" | first %}

{% for product in collection.products %}
  {% action "shopify" %}
    mutation {
      publishableUnpublish(
        id: {{ product.admin_graphql_api_id | json }}
        input: {
          publicationId: {{ online_store_publication.id | json }}
        }
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% endfor %}

```

## High-Level Overview

Source file containing 74 lines of code.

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
