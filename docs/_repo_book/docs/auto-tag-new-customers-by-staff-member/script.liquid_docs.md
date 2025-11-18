# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-customers-by-staff-member/script.liquid`
- **Type**: Liquid Template
- **Size**: 1270 bytes (47 lines, ~163 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture query %}
  query {
    customer(id: {{ customer.admin_graphql_api_id | json }}) {
      id
      events(first: 250) {
        edges {
          node {
            attributeToUser
            message
          }
        }
      }
    }
  }
{% endcapture %}

{% assign result = query | shopify %}

{% assign placed_event = result.data.first.last.events.edges | map: "node" | where: "attributeToUser" | first %}
{% assign name = placed_event.message | split: " created this " | first %}
{% assign tag_to_add = options.staff_names_and_tags__keyval_required[name] %}

{% if event.preview %}
  {% assign name = options.staff_names_and_tags__keyval_required.first.first %}
  {% assign tag_to_add = options.staff_names_and_tags__keyval_required.first.last %}
{% endif %}

{% if name == blank %}
  {% log message: "No staff member detected.", customer: result.data.first.last %}
{% elsif tag_to_add == blank %}
  {% log message: "No tag applicable for staff member.", staff_member: name %}
{% else %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ customer.admin_graphql_api_id | json }}
        tags: {{ tag_to_add | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% endif %}

```

## High-Level Overview

Source file containing 47 lines of code.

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
