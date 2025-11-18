# script.liquid

## File Metadata

- **Path**: `docs/add-new-customers-to-getresponse/script.liquid`
- **Type**: Liquid Template
- **Size**: 623 bytes (24 lines, ~61 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% capture customer_name %}{{ customer.first_name }} {{ customer.last_name }}{% endcapture %}

{
  "action": {
    "type": "http",
    "options": {
      "method": "post",
      "url": "https://api.getresponse.com/v3/contacts",
      "headers": {
        "X-Auth-Token": "api-key {{ options.getresponse_api_key__required }}"
      },
      "body": {
        "name": {{ customer_name | json }},
        "email": {{ customer.email | json }},
        "campaign": {
          "campaignId": {{ options.getresponse_list_token__required | json }}
        },
        "tags": [],
        "customFieldValues": []
      }
    }
  }
}

```

## High-Level Overview

Source file containing 24 lines of code.

## Detailed Analysis

Detailed analysis varies by file type. See source code above for full content.

## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

Usage depends on the project context. See related files for integration examples.

## Dependencies and Related Files

No explicit dependencies detected.

## Security and Performance Notes

**Security Considerations:**

- May contain API key references - verify no secrets are committed

## Testing and Validation

Testing should be performed according to project standards.
