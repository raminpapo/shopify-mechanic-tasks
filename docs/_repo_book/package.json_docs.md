# package.json

## File Metadata

- **Path**: `package.json`
- **Type**: JSON
- **Size**: 647 bytes (31 lines, ~57 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```json
{
  "private": true,
  "license": "MIT",
  "repository": "git@github.com:lightward/mechanic-tasks.git",
  "homepage": "https://tasks.mechanic.dev/",
  "engines": {
    "node": ">=18 <18.19",
    "npm": ">=9 <10"
  },
  "dependencies": {
    "@shopify/prettier-config": "1.1.2",
    "ajv": "8.12.0",
    "dir-compare": "4.2.0",
    "glob": "10.3.10",
    "husky": "^9.0.7",
    "lint-staged": "15.2.2",
    "prettier": "3.2.5",
    "sort-json": "2.0.1"
  },
  "scripts": {
    "test": "node ./lib/test.js",
    "build": "node ./lib/build.js",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{js,json}": [
      "prettier --write"
    ]
  }
}

```

## High-Level Overview

This JSON file contains configuration data with 8 top-level keys. 

## Detailed Analysis

**JSON Structure:**

- `private`: boolean
- `license`: string
- `repository`: string
- `homepage`: string
- `engines`: object
- `dependencies`: object
- `scripts`: object
- `lint-staged`: object

## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

```bash
npm install   # Install dependencies
npm test      # Run tests
npm run build # Build project
```

## Dependencies and Related Files

No explicit dependencies detected.

## Security and Performance Notes

No obvious security concerns detected in automated scan.

## Testing and Validation

Testing should be performed according to project standards.
