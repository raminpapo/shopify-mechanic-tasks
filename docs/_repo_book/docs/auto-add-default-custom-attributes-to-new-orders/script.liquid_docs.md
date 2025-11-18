# script.liquid

## File Metadata

- **Path**: `docs/auto-add-default-custom-attributes-to-new-orders/script.liquid`
- **Type**: Liquid Template
- **Size**: 1343 bytes (47 lines, ~164 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.preview %}
  {% assign order = hash %}
  {% assign order["admin_graphql_api_id"] = "gid://shopify/Order/1234567890" %}
  {% assign order["note_attributes"] = array %}
  {% assign order["note_attributes"][0] = hash %}
  {% assign order["note_attributes"][0]["name"] = "Existing attribute name" %}
  {% assign order["note_attributes"][0]["value"] = "Existing attribute value" %}
{% endif %}

{% assign attributes = array %}

{% for pair in options.default_order_attributes_to_add__keyval_required %}
  {% assign attribute = hash %}
  {% assign attribute["key"] = pair[0] %}
  {% assign attribute["value"] = "" | append: pair[1] %}
  {% assign attributes[attributes.size] = attribute %}
{% endfor %}

{% for note_attribute in order.note_attributes %}
  {% assign attribute = hash %}
  {% assign attribute["key"] = note_attribute.name %}
  {% assign attribute["value"] = note_attribute.value %}
  {% assign attributes[attributes.size] = attribute %}
{% endfor %}

{% action "shopify" %}
  mutation {
    orderUpdate(
      input: {
        id: {{ order.admin_graphql_api_id | json }}
        customAttributes: {{ attributes | graphql_arguments }}
      }
    ) {
      order {
        customAttributes {
          key
          value
        }
      }
      userErrors {
        field
        message
      }
    }
  }
{% endaction %}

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
