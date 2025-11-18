# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-new-online-orders-by-web-browser/script.liquid`
- **Type**: Liquid Template
- **Size**: 1348 bytes (42 lines, ~184 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign orders = array %}
{% if event.preview %}
  {% assign orders[0] = '{"admin_graphql_api_id":"gid://shopify/Order/1234567890"}' | parse_json %}
{% elsif event.topic contains "shopify/orders/" %}
  {% assign orders[0] = order %}
{% elsif event.topic == "mechanic/user/trigger" %}
  {% assign orders = shop.orders.any %}
{% endif %}

{% for order in orders %}
  {% assign user_agent = order.client_details.user_agent %}

  {% if event.preview and user_agent == blank %}
    {% assign user_agent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/75.0.3770.100 Safari/537.36" %}
  {% elsif user_agent == blank %}
    {% continue %}
  {% endif %}

  {% assign browser = user_agent | browser %}
  {% assign order_tags = order.tags | split: ", " %}
  {% assign tag_to_add = browser.name %}
  {% if options.include_browser_version__boolean %}
    {% assign tag_to_add = tag_to_add | append: " " | append: browser.version | strip %}
  {% endif %}

  {% unless order_tags contains tag_to_add %}
    {% action "shopify" %}
      mutation {
        tagsAdd(
          id: {{ order.admin_graphql_api_id | json }}
          tags: {{ tag_to_add | json }}
        ) {
          userErrors {
            field
            message
          }
        }
      }
    {% endaction %}
  {% endunless %}
{% endfor %}

```

## High-Level Overview

Source file containing 42 lines of code.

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
