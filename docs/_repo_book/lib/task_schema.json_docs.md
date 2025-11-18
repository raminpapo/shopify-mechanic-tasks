# task_schema.json

## File Metadata

- **Path**: `lib/task_schema.json`
- **Type**: JSON
- **Size**: 4599 bytes (223 lines, ~300 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": [
          "Abandoned Checkout",
          "Access Control",
          "Account",
          "Active",
          "Admin Link",
          "Address",
          "Advanced",
          "Age",
          "Alert",
          "Archive",
          "Auto-Tag",
          "Auto-Update",
          "Backups",
          "Banner",
          "Barcodes",
          "Bulk",
          "Bulk Action Link",
          "Bundle",
          "CSV",
          "Cancel",
          "Cart",
          "Cart Attributes",
          "Catalog",
          "Collections",
          "Comments",
          "Compare at",
          "Costs",
          "Customer Notes",
          "Customers",
          "Delete",
          "Delivery",
          "Demonstration",
          "Discounts",
          "Download",
          "Draft Orders",
          "Email",
          "Error",
          "Export",
          "External API",
          "Files",
          "FTP",
          "Featured",
          "Feeds",
          "Financial Status",
          "Fulfillment",
          "HTTP",
          "IFTTT",
          "Images",
          "Import",
          "In stock",
          "Integration",
          "Inventory",
          "Invite",
          "Invoice",
          "Judge.me",
          "Kount",
          "Line Item Properties",
          "Localization",
          "Location",
          "Locksmith",
          "Low Stock",
          "Loyalty",
          "Marketing",
          "Markets",
          "Max Orders",
          "Membership",
          "Metafields",
          "Multi-Location",
          "Online Store 2.0",
          "Order Attributes",
          "Order Editing",
          "Order Note",
          "Orders",
          "Out of Stock",
          "PDF",
          "Payment",
          "Pick-up",
          "Price",
          "Products",
          "Publish",
          "Receipts",
          "Recurring",
          "Redirects",
          "Referral",
          "Refunds",
          "Reminder",
          "Report",
          "Report Toaster",
          "Reserve",
          "Retention",
          "Returns",
          "Reviews",
          "Risk",
          "Sections",
          "SKU",
          "SMS",
          "Sale",
          "Sales Channel",
          "Schedule",
          "Segment",
          "Shipping",
          "Shopify Flow",
          "Signup",
          "Slack",
          "Sort",
          "Spend",
          "Staff",
          "Status",
          "Storefront",
          "Subscriptions",
          "Sync",
          "Tag",
          "Tax",
          "Template",
          "Time-Limited",
          "Timeline",
          "Tracking",
          "Transfer",
          "Tutorial",
          "UK",
          "Unpaid",
          "Unpublish",
          "Untag",
          "Variants",
          "Vendor",
          "Watch",
          "Web Browser"
        ]
      }
    },
    "options": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[a-z][a-z0-9_]*$"
      }
    },
    "subscriptions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "subscriptions_template": {
      "type": "string"
    },
    "script": {
      "type": "string"
    },
    "docs": {
      "type": "string"
    },
    "halt_action_run_sequence_on_error": {
      "type": "boolean"
    },
    "online_store_javascript": {
      "type": [
        "string",
        "null"
      ]
    },
    "order_status_javascript": {
      "type": [
        "string",
        "null"
      ]
    },
    "perform_action_runs_in_sequence": {
      "type": "boolean"
    },
    "preview_event_definitions": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "description": {
            "type": "string"
          },
          "event_attributes": {
            "type": "object",
            "properties": {
              "topic": {
                "type": "string"
              },
              "data": {
                "type": "object"
              }
            },
            "required": [
              "topic",
              "data"
            ],
            "additionalProperties": false
          }
        },
        "required": [
          "description",
          "event_attributes"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": [
    "name",
    "options",
    "subscriptions_template",
    "script",
    "docs"
  ],
  "additionalProperties": false
}

```

## High-Level Overview

This JSON file contains configuration data with 4 top-level keys. 

## Detailed Analysis

**JSON Structure:**

- `type`: string
- `properties`: object
- `required`: Array
- `additionalProperties`: boolean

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
