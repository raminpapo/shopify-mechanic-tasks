# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-products-by-their-publish-date/script.liquid`
- **Type**: Liquid Template
- **Size**: 2457 bytes (84 lines, ~296 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if options.date_format__required contains "," %}
  {% error "Tags are not permitted to include commas (','). :)" %}
{% endif %}

{% if event.preview %}
  {% action "shopify" %}
    mutation {
      tagsAdd(
        id: "gid://shopify/Product/1234576890"
        tags: {{ "now" | date: options.date_format__required | prepend: options.tag_prefix__required | json }}
      ) {
        userErrors {
          field
          message
        }
      }
    }
  {% endaction %}
{% endif %}

{% if event.topic == "mechanic/user/trigger" %}
  {% assign products = shop.products %}
{% elsif event.topic contains "shopify/products/" %}
  {% assign products = array %}
  {% assign products[0] = product %}
{% endif %}

{% for product in products %}
  {% assign product_tags = product.tags | split: ", " %}

  {% assign calculated_published_at_tag = nil %}
  {% assign new_published_at_tag = nil %}
  {% assign old_published_at_tags = array %}

  {% if product.published_at != blank %}
    {% assign calculated_published_at_tag = product.published_at | date: options.date_format__required | prepend: options.tag_prefix__required %}
  {% endif %}

  {% for tag in product_tags %}
    {% if tag == calculated_published_at_tag %}
      {% continue %}
    {% endif %}

    {% assign potential_tag_prefix = tag | slice: 0, options.tag_prefix__required.size %}
    {% if potential_tag_prefix == options.tag_prefix__required %}
      {% assign old_published_at_tags[old_published_at_tags.size] = tag %}
    {% endif %}
  {% endfor %}

  {% unless product_tags contains calculated_published_at_tag %}
    {% assign new_published_at_tag = calculated_published_at_tag %}
  {% endunless %}

  {% if new_published_at_tag != blank or old_published_at_tags != empty %}
    {% action "shopify" %}
      mutation {
        {% if new_published_at_tag != blank %}
          tagsAdd(
            id: {{ product.admin_graphql_api_id | json }}
            tags: {{ new_published_at_tag | json }}
          ) {
            userErrors {
              field
              message
            }
          }
        {% endif %}

        {% if old_published_at_tags != empty %}
          tagsRemove(
            id: {{ product.admin_graphql_api_id | json }}
            tags: {{ old_published_at_tags | json }}
          ) {
            userErrors {
              field
              message
            }
          }
        {% endif %}
      }
    {% endaction %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 84 lines of code.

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
