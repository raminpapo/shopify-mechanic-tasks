# script.liquid

## File Metadata

- **Path**: `docs/auto-tag-orders-when-another-tag-is-added/script.liquid`
- **Type**: Liquid Template
- **Size**: 2276 bytes (81 lines, ~297 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567890" %}
  {% assign order["tags"] = options.tags_to_watch_for_and_tags_to_add__keyval_required.first.first %}
{% endif %}

{% assign existing_tags = order.tags | split: ", " %}
{% assign deserved_tags = array %}

{% assign tags_to_add = array %}
{% assign tags_to_remove = array %}

{% for keyval in options.tags_to_watch_for_and_tags_to_add__keyval_required %}
  {% assign tag_to_watch_for = keyval[0] %}
  {% unless existing_tags contains tag_to_watch_for %}
    {% continue %}
  {% endunless %}

  {% assign tags = keyval[1] | replace: ", ", "," | split: "," %}
  {% assign deserved_tags = deserved_tags | concat: tags %}

  {% for tag in tags %}
    {% unless existing_tags contains tag %}
      {% assign tags_to_add[tags_to_add.size] = tag %}
    {% endunless %}
  {% endfor %}
{% endfor %}

{% if options.remove_tag_to_add_when_the_corresponding_tag_to_watch_for_is_removed__boolean %}
  {% for keyval in options.tags_to_watch_for_and_tags_to_add__keyval_required %}
    {% assign tag_to_watch_for = keyval[0] %}
    {% if existing_tags contains tag_to_watch_for %}
      {% continue %}
    {% endif %}

    {% assign tags = keyval[1] | replace: ", ", "," | split: "," %}

    {% for tag in tags %}
      {% unless existing_tags contains tag %}
        {% continue %}
      {% endunless %}

      {% if deserved_tags contains tag %}
        {% continue %}
      {% endif %}

      {% assign tags_to_remove[tags_to_remove.size] = tag %}
    {% endfor %}
  {% endfor %}
{% endif %}

{% if tags_to_add != empty or tags_to_remove != empty %}
  {% action "shopify" %}
    mutation {
      {% if tags_to_add != empty %}
        tagsAdd(
          id: {{ order.admin_graphql_api_id | json }}
          tags: {{ tags_to_add | json }}
        ) {
          userErrors {
            field
            message
          }
        }
      {% endif %}

      {% if tags_to_remove != empty %}
        tagsRemove(
          id: {{ order.admin_graphql_api_id | json }}
          tags: {{ tags_to_remove | json }}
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

```

## High-Level Overview

Source file containing 81 lines of code.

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
