# script.liquid

## File Metadata

- **Path**: `docs/delete-draft-orders-older-than-30-days/script.liquid`
- **Type**: Liquid Template
- **Size**: 1896 bytes (74 lines, ~253 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign now_s = "now" | date: "%s" | times: 1 %}
{% assign x_days_ago_interval_s = options.days_to_wait_before_deleting_a_draft_order__number_required | times: 24 | times: 60 | times: 60 %}
{% assign x_days_ago_s = now_s | minus: x_days_ago_interval_s %}
{% assign x_days_ago_date = x_days_ago_s | date: "%Y-%m-%d" %}

{% assign ids_to_delete = array %}

{% assign cursor = nil %}

{% for n in (0..100) %}
  {% capture query %}
    query {
      draftOrders(
        first: 250
        after: {{ cursor | json }}
        query: {{ "created_at:<" | append: x_days_ago_date | json }}
        sortKey: ID
      ) {
        edges {
          cursor
          node {
            id
            name
            createdAt
          }
        }
      }
    }
  {% endcapture %}

  {% assign result = query | shopify %}

  {% for draftOrder_edge in result.data.draftOrders.edges %}
    {% assign draftOrder = draftOrder_edge.node %}

    {% assign ids_to_delete[ids_to_delete.size] = draftOrder.id %}
  {% endfor %}

  {% if result.data.draftOrders.pageInfo.hasNextPage %}
    {% assign cursor = result.data.draftOrders.edges.last.cursor %}
  {% else %}
    {% break %}
  {% endif %}
{% endfor %}

{% if event.preview %}
  {% assign ids_to_delete[0] = "gid://shopify/DraftOrder/1234567890" %}
{% endif %}

{% if options.test_mode__boolean %}
  {% capture message -%}
    Test mode: found {{ ids_to_delete.size }} qualifying draft order(s). Disable test mode and run again to delete draft orders that qualify during that run.
  {%- endcapture %}

  {% action "echo" message %}
{% else %}
  {% for id in ids_to_delete %}
    {% action "shopify" %}
      mutation {
        draftOrderDelete(
          input: {
            id: {{ id | json }}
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
{% endif %}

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
