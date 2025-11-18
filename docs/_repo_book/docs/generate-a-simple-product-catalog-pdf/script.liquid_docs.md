# script.liquid

## File Metadata

- **Path**: `docs/generate-a-simple-product-catalog-pdf/script.liquid`
- **Type**: Liquid Template
- **Size**: 493 bytes (27 lines, ~73 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture html %}
  <h1>Product catalog</h1>
  <ul>
  {% for product in shop.products %}
    {% assign image = product | img_url: "300x300", crop: "center" %}
    <li>
      <b>{{ product.title }}</b>
      <br>
      {% if image %}
        <img src="{{ image }}"/>
      {% else %}
        (no image)
      {% endif %}
    </li>
  {% endfor %}
{% endcapture %}

{% action "files" %}
  {
    "catalog.pdf": {
      "pdf": {
        "html": {{ html | json }}
      }
    }
  }
{% endaction %}

```

## High-Level Overview

Source file containing 27 lines of code.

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
