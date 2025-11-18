# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-customers-with-locksmith-passcodes-used/script.liquid`
- **Type**: Liquid Template
- **Size**: 1025 bytes (46 lines, ~111 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% capture event_json %}
    {
      "preview": true,
      "data": {
        "customer": {
          "admin_graphql_api_id": "gid://shopify/Customer/1234567890"
        },
        "params": {
          "passcode": "passcode"
         }
      }
    }
  {% endcapture %}

  {% assign event = event_json | parse_json %}
{% endif %}

{% if options.echo_all_locksmith_session_pings__boolean %}
  {% action "echo", event_data: event.data %}
{% endif %}

{% assign customer_admin_graphql_api_id = event.data.customer.admin_graphql_api_id %}
{% assign passcode = event.data.params.passcode %}

{% log
  customer_admin_graphql_api_id: customer_admin_graphql_api_id,
  passcode: passcode
%}

{% if customer_admin_graphql_api_id and passcode %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: {{ customer_admin_graphql_api_id | json }}
        tags: {{ passcode | json }}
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

Source file containing 46 lines of code.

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
