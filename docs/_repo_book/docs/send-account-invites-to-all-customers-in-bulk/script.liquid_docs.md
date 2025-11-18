# script.liquid

## File Metadata

- **Path**: `docs/send-account-invites-to-all-customers-in-bulk/script.liquid`
- **Type**: Liquid Template
- **Size**: 1538 bytes (60 lines, ~177 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.topic == "mechanic/user/trigger" %}
  {% assign query = "state:DISABLED" %}
  {% if options.only_invite_customers_with_this_tag %}
    {% assign query = query | append: " AND " | append: "tag:" | append: options.only_invite_customers_with_this_tag %}
  {% endif %}

  {% capture bulk_operation_query %}
    query {
      customers (query: {{ query | json }} ) {
        edges {
          node {
            __typename
            legacyResourceId
          }
        }
      }
    }
  {% endcapture %}

  {% action "shopify" %}
    mutation {
      bulkOperationRunQuery(
        query: {{ bulk_operation_query | json }}
      )	{
        bulkOperation {
          id
          status
        }
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}

{% elsif event.topic == "mechanic/shopify/bulk_operation" %}
  {% assign customers = bulkOperation.objects | where: "__typename", "Customer" %}
  {% if event.preview %}
    {% assign customers = array %}
    {% assign customers[0] = hash %}
    {% assign customers[0]["legacyResourceId"] = 12345 %}
  {% endif %}  
  {% for customer in customers %}

    {% action "shopify" %}
      [
        "post",
        "/admin/customers/{{ customer.legacyResourceId }}/send_invite.json",
        {
          "customer_invite": {
            "subject": {{ options.custom_subject | json }},
            "custom_message": {{ options.custom_message__multiline | json }}
          }
        }
      ]
    {% endaction %}
  {% endfor %}
{% endif %}

```

## High-Level Overview

Source file containing 60 lines of code.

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
