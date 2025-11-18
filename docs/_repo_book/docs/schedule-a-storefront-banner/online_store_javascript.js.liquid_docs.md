# online_store_javascript.js.liquid

## File Metadata

- **Path**: `docs/schedule-a-storefront-banner/online_store_javascript.js.liquid`
- **Type**: Liquid Template
- **Size**: 893 bytes (23 lines, ~109 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
var now = Date.now();
var startAt = {{ options.starting_date_and_time__required | date: "%s" | times: 1000 | json }};
var endAt = {{ options.ending_date_and_time__required | date: "%s" | times: 1000 | json }};

if (document.getElementById('admin-bar-iframe')) {
  if (startAt === 0) {
    alert('Scheduled banner with Mechanic: starting time was not understood');
  }
  if (endAt === 0) {
    alert('Scheduled banner with Mechanic: ending time was not understood');
  }
}

if (startAt !== 0 && endAt !== 0 && startAt <= now && now <= endAt) {
  var bannerContainer = document.createElement('div');
  bannerContainer.innerHTML = {{ options.banner_html__required_multiline_code | json }};

  var parentCssSelector = {{ options.banner_parent_css_selector__required | json }};
  var parent = document.querySelector(parentCssSelector);

  parent.insertBefore(bannerContainer, parent.firstChild);
}

```

## High-Level Overview

Source file containing 23 lines of code.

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
