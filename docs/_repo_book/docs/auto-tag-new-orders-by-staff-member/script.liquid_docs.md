# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-orders-by-staff-member/script.liquid`
- **Type**: Liquid Template
- **Size**: 1801 bytes (59 lines, ~229 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% unless options.tag_orders__boolean or options.tag_draft_orders__boolean %}
  {% error "Choose at least one resource to auto-tag." %}
{% endunless %}

{% if event.topic contains "shopify/orders/" %}
  {% assign resource_id = order.admin_graphql_api_id | default: "gid://shopify/Order/1234567890" %}
  {% assign connection = "order" %}
{% elsif event.topic contains "shopify/draft_orders/" %}
  {% assign resource_id = draft_order.admin_graphql_api_id | default: "gid://shopify/DraftOrder/1234567890" %}
  {% assign connection = "draftOrder" %}
{% endif %}

{% capture query %}
  query {
    {{ connection }}(id: {{ resource_id | json }}) {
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
  {% log message: "No staff member detected.", resource: result.data.first.last %}
{% elsif tag_to_add == blank %}
  {% log message: "No tag applicable for staff member.", staff_member: name %}
{% else %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ resource_id | json }}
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

Source file containing 59 lines of code.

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
