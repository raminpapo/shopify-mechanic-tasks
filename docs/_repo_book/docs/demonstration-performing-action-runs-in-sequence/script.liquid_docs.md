# script.liquid

## File Metadata

- **Path**: `docs/demonstration-performing-action-runs-in-sequence/script.liquid`
- **Type**: Liquid Template
- **Size**: 198 bytes (8 lines, ~37 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```liquid
{% for n in (1..10) %}
  {% if options.fail_the_sixth_action__boolean and n == 6 %}
    {% action "echo", n: n, __error: "!" %}
  {% else %}
    {% action "echo", n: n %}
  {% endif %}
{% endfor %}

```

## High-Level Overview

Source file containing 8 lines of code.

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
