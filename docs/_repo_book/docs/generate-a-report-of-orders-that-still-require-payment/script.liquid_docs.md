# script.liquid

## File Metadata

- **Path**: `docs/generate-a-report-of-orders-that-still-require-payment/script.liquid`
- **Type**: Liquid Template
- **Size**: 1557 bytes (42 lines, ~226 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% assign orders = shop.orders %}

{% if options.include_closed_orders__boolean %}
  {% assign orders = orders.any %}
{% endif %}

{% assign orders_to_report = orders.unpaid | concat: orders.partially_paid | concat: orders.pending %}

{% if orders_to_report == empty and event.preview != true %}
  {% log "Zero orders found - skipping email. :)" %}
{% else %}
  {% assign rows = array %}
  {% assign header = array %}
  {% assign header[0] = "Order number" %}
  {% assign header[1] = "Date" %}
  {% assign header[2] = "Customer name" %}
  {% assign header[3] = "Order total" %}
  {% assign rows[0] = header %}

  {% for order in orders_to_report %}
    {% assign row = array %}
    {% assign row[0] = order.name %}
    {% assign row[1] = order.processed_at | date: "%F" %}
    {% assign row[2] = order.customer.first_name | append: " " | append: order.customer.last_name | strip %}
    {% assign row[3] = order.total_price | money_with_currency %}
    {% assign rows[rows.size] = row %}
  {% endfor %}

  {% action "email" %}
    {
      "to": {{ options.recipient_email_address__email_required | json }},
      "subject": {{ options.email_subject__required | json }},
      "body": {{ options.email_body__required_multiline | strip | newline_to_br | json }},
      "reply_to": {{ shop.customer_email | json }},
      "from_display_name": {{ shop.name | json }},
      "attachments": {
        {{ options.csv_attachment_filename__required | replace: ".csv", "" | append: ".csv" | json }}: {{ rows | csv | json }}
      }
    }
  {% endaction %}
{% endif %}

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
