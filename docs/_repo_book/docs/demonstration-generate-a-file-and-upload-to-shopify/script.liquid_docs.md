# script.liquid

## File Metadata

- **Path**: `docs/demonstration-generate-a-file-and-upload-to-shopify/script.liquid`
- **Type**: Liquid Template
- **Size**: 1188 bytes (57 lines, ~121 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% if event.topic == "mechanic/user/trigger" %}
  {% action "files" %}
    {
      "invoice.pdf": {
        "pdf": {
          "html": "<h1>Order #12345</h1>\n<p>It's due!</p>"
        }
      }
    }
  {% endaction %}
{% elsif event.topic == "mechanic/actions/perform" %}
  {% if event.preview %}
    {% capture action_json %}
      {
        "type": "files",
        "run": {
          "result": {
            "invoice.pdf": {
              "url": "https://usemechanic.com/file/0000/invoice.pdf"
            }
          }
        }
      }
    {% endcapture %}

    {% assign action = action_json | parse_json %}
  {% endif %}

  {% if action.type == "files" %}
    {% action "shopify" %}
      mutation {
        fileCreate(
          files: [
            {
              originalSource: {{ action.run.result["invoice.pdf"].url | json }}
            }
          ]
        ) {
          files {
            fileStatus
            fileErrors {
              code
              details
              message
            }
          }
          userErrors {
            code
            field
            message
          }
        }
      }
    {% endaction %}
  {% endif %}
{% endif %}

```

## High-Level Overview

Source file containing 57 lines of code.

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
