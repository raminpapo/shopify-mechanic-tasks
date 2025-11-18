# README.md

## File Metadata

- **Path**: `docs/keep-skus-up-to-date-with-barcodes/README.md`
- **Type**: Markdown
- **Size**: 1899 bytes (37 lines, ~225 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# Keep SKUs up to date with barcodes

Tags: Barcodes, SKU

Included as a good example of keeping one attribute synced up with another, this task copies new barcode values over to the variant SKU, whenever a barcode is found and the SKU is out of date.

* View in the task library: [tasks.mechanic.dev/keep-skus-up-to-date-with-barcodes](https://tasks.mechanic.dev/keep-skus-up-to-date-with-barcodes)
* Task JSON, for direct import: [task.json](../../tasks/keep-skus-up-to-date-with-barcodes.json)
* Preview task code: [script.liquid](./script.liquid)

## Subscriptions

```liquid
shopify/products/create
shopify/products/update
```

[Learn about event subscriptions in Mechanic](https://learn.mechanic.dev/core/tasks/subscriptions)

## Documentation

Included as a good example of keeping one attribute synced up with another, this task copies new barcode values over to the variant SKU, whenever a barcode is found and the SKU is out of date.

This task watches for new and updated products, copying variant barcodes over to the variant SKU. This occurs whenever a barcode is found, and the related variant's SKU does not already have that value.

## Installing this task

Find this task [in the library at tasks.mechanic.dev](https://tasks.mechanic.dev/keep-skus-up-to-date-with-barcodes), and use the "Try this task" button. Or, import [this task's JSON export](../../tasks/keep-skus-up-to-date-with-barcodes.json) – see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export) to learn how imports work.

## Contributions

Found a bug? Got an improvement to add? Start here: [../../CONTRIBUTING.md](../../CONTRIBUTING.md).

## Task requests

Submit your [task requests](https://mechanic.canny.io/task-requests) for consideration by the Mechanic community, and they may be chosen for development and inclusion in the [task library](https://tasks.mechanic.dev/)!

```

## High-Level Overview

Markdown documentation: Keep SKUs up to date with barcodes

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
