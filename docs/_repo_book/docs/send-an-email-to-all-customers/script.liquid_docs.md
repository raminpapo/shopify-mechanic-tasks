# script.liquid

## File Metadata

- **Path**: `docs/send-an-email-to-all-customers/script.liquid`
- **Type**: Liquid Template
- **Size**: 2146 bytes (87 lines, ~265 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% comment %}
  Express an opinion about option order

  {{ options.only_send_to_customers_having_this_tag }}
  {{ options.email_subject__required }}
  {{ options.email_body__required_multiline }}
  {{ options.test_mode__boolean }}
{% endcomment %}

{% assign cursor = nil %}
{% assign emails = array %}

{% for n in (0..100) %}
  {% capture query %}
    query {
      customers(
        first: 250
        after: {{ cursor | json }}
        {% if options.only_send_to_customers_having_this_tag != blank %}
          query: {{ options.only_send_to_customers_having_this_tag | json | prepend: "tag:" | json }}
        {% endif %}
      ) {
        pageInfo {
          hasNextPage
        }
        edges {
          cursor
          node {
            email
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
          "customers": {
            "edges": [
              {
                "node": {
                  "email": "customer@example.com"
                }
              }
            ]
          }
        }
      }
    {% endcapture %}

    {% assign result = result_json | parse_json %}
  {% endif %}

  {% for customer_edge in result.data.customers.edges %}
    {% assign customer = customer_edge.node %}
    {% if customer.email != blank %}
      {% assign emails[emails.size] = customer.email %}
    {% endif %}
  {% endfor %}

  {% if result.data.customers.pageInfo.hasNextPage %}
    {% assign cursor = result.data.customers.edges.last.cursor %}
  {% else %}
    {% break %}
  {% endif %}
{% endfor %}

{% if options.test_mode__boolean %}
  {% action "echo" emails %}
{% else %}
  {% for email in emails %}
    {% action "email" %}
      {
        "to": {{ email | json }},
        "subject": {{ options.email_subject__required | strip | json }},
        "body": {{ options.email_body__required_multiline | strip | newline_to_br | json }},
        "reply_to": {{ shop.customer_email | json }},
        "from_display_name": {{ shop.name | json }}
      }
    {% endaction %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 87 lines of code.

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
