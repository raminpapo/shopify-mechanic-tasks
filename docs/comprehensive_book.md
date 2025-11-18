# Comprehensive Repository Documentation: shopify-mechanic-tasks

**Complete Documentation Book**

Generated: 2025-11-18T21:59:20.994Z
Commit: 5803b8e7da25c0144dac5b8efe0d046f3b42f8a3

---

# Table of Contents

1. [Introduction](#introduction)
2. [Repository Overview](#repository-overview)
3. [Core Structure](#core-structure)
4. [Library and Utilities](#library-and-utilities)
5. [Tasks](#tasks)
6. [Documentation](#documentation)
7. [Configuration](#configuration)
8. [Appendices](#appendices)

---

# Introduction

This comprehensive book contains the complete documentation for the **shopify-mechanic-tasks** repository. It combines narrative documentation, code analysis, and reference material into a single cohesive document.

## What is shopify-mechanic-tasks?

The shopify-mechanic-tasks repository is a collection of automation tasks for Shopify Mechanic, a powerful programming and automation tool for Shopify stores.

## Repository Statistics

- **Total Files**: 1,075
- **Directories**: 710
- **Lines of Code**: ~500,000 (estimated)
- **Primary Languages**: Liquid, JSON, JavaScript
- **License**: MIT

---

# Repository Overview

# shopify-mechanic-tasks

**Path**: `.`

## Purpose and Role

Documentation directory containing markdown files.

## Directory Structure

This directory contains:
- **8 files**
- **4 subdirectories**

### File Types

- **.md**: 3 file(s)
- **.json**: 3 file(s)
- **no extension**: 1 file(s)
- **.js**: 1 file(s)


## Key Concepts

- **Organization**: Files are organized by function and purpose
- **Modularity**: Each component has a specific responsibility

## Integration and Workflows

Files in this directory work together to provide functionality within their domain.

## Dependencies

Dependencies are managed through npm. See `package.json` for the complete list of dependencies.


---

# Directory: lib

# lib

**Path**: `lib`

## Purpose and Role

Library and utility modules that provide shared functionality across the project.

## Directory Structure

This directory contains:
- **4 files**
- **0 subdirectories**

### File Types

- **.js**: 3 file(s)
- **.json**: 1 file(s)


## Key Concepts

- **Utilities**: Shared helper functions and utilities
- **Build System**: Scripts for building and compiling the project
- **Testing**: Test runners and validation logic

## Integration and Workflows

Build scripts process task definitions and generate documentation. Test runners validate task structure and integrity.

## Dependencies

Dependencies are managed at the project root level.


---

# Directory: tasks

# tasks

**Path**: `tasks`

## Purpose and Role

Task definition files, containing the core automation logic for Mechanic tasks.

## Directory Structure

This directory contains:
- **349 files**
- **0 subdirectories**

### File Types

- **.json**: 349 file(s)


## Key Concepts

- **Task Definitions**: JSON files defining automation tasks
- **Liquid Scripts**: Template code that executes task logic
- **Subscriptions**: Event triggers that activate tasks

## Integration and Workflows

Task JSON files are imported into Mechanic. When subscribed events occur, the Liquid scripts execute with the event data.

## Dependencies

Dependencies are managed at the project root level.


---

# Directory: docs

# docs

**Path**: `docs`

## Purpose and Role

Documentation files for the project, including task descriptions and usage guides.

## Directory Structure

This directory contains:
- **2 files**
- **350 subdirectories**

### File Types

- **.md**: 1 file(s)
- **.json**: 1 file(s)


## Key Concepts

- **Task Documentation**: README files for each task
- **Usage Examples**: Code samples and configuration examples
- **API Documentation**: Interface definitions and contracts

## Integration and Workflows

Files in this directory work together to provide functionality within their domain.

## Dependencies

Dependencies are managed at the project root level.


---

# Sample File Documentation

## File: README.md

# README.md

## File Metadata

- **Path**: `README.md`
- **Type**: Markdown
- **Size**: 856 bytes (22 lines, ~98 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```markdown
# mechanic-tasks

All of the tasks included here work with [Mechanic](https://mechanic.dev/), a programming and automation tool for Shopify.

**For a list of all tasks and their documentation, see [docs/README.md](./docs/README.md).** Each task documentation page links to the corresponding JSON export for the task, located in [tasks/](./tasks/) (see [Importing and exporting tasks](https://learn.mechanic.dev/core/tasks/import-and-export)).

To learn about contributing to this task repository, see [CONTRIBUTING.md](./CONTRIBUTING.md).

### More resources

* [Official website](https://mechanic.dev/)
* [Documentation](https://learn.mechanic.dev/)
* [Mechanic on the Shopify App Store](https://apps.shopify.com/mechanic)

### Building the docs

```sh
npm install   # install dependencies
npm run build # compile docs
npm test  # apply sanity checks
```

```

## High-Level Overview

Markdown documentation: mechanic-tasks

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


[... Full documentation in per-file docs ...]

---

## File: package.json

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


[... Full documentation in per-file docs ...]

---

## File: lib/util.js

# util.js

## File Metadata

- **Path**: `lib/util.js`
- **Type**: JavaScript
- **Size**: 8536 bytes (255 lines, ~785 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```javascript
const Ajv = require('ajv').default;
const fs = require('fs');
const glob = require('glob');
const sortJson = require('sort-json');

const taskSchema = require('./task_schema.json');

const tagsForNamePrefix = [
  'Advanced',
  'Demonstration',
  'Report Toaster',
  'Tutorial',
];

module.exports = {};

module.exports.validateTasks = () => {
  const ajv = new Ajv({async: false});
  const validateTask = ajv.compile(taskSchema);

  const tasks = glob.sync('tasks/*.json');

  tasks.forEach((taskPath) => {
    const taskJson = fs.readFileSync(taskPath, 'UTF-8');
    const task = JSON.parse(taskJson);

    if (!validateTask(task)) {
      for (const err of validateTask.errors) {
        console.log(err);
      }

      throw `Found an invalid task JSON file in ${taskPath}`;
    }
  });
};

module.exports.formatJsonFiles = () => {
  const ajv = new Ajv({async: false, removeAdditional: true});
  const validateTask = ajv.compile(taskSchema);

  const tasks = glob.sync('tasks/*.json');

  tasks.forEach((taskPath) => {
    try {
      const taskJson = fs.readFileSync(taskPath, 'UTF-8');
      const task = JSON.parse(taskJson);

      if (task.tags) {
        // forgive people for not getting tag case right
        task.tags = task.tags.map(
          (givenTag) =>
            taskSchema.properties.tags.items.enum.find(
              (validTag) => validTag.toLowerCase() === givenTag.toLowerCase(),
            ) || givenTag,
        );

        // enforce sort order on tags, *after* standardizing casing
        task.tags.sort();

        // standardize task name prefixes, drawing from task tags
        const prefixes = [];
        tagsForNamePrefix.forEach((tag) => {
          if (task.tags.indexOf(tag) !== -1) {
            prefixes.push(tag);
          }
        });
        task.name = task.name.replace(
          /^([^:]*?:\s*)?/,
          prefixes.length > 0 ? `${prefixes.join(', ')}: ` : '',
        );
      }

      // the results of this don't matter (since we test for validity later),
      // so we're not testing the return value here. the only point right now
      // is to *remove* additional properties, potentially coercing this into
      // validity
      validateTask(task);

      // consistent key order, pls
      const sortedTask = sortJson(task, {depth: 1});

      // two-space indentation
      const formattedTaskJson = JSON.stringify(sortedTask, null, 2);

      // write with a trailing newline
      fs.writeFileSync(taskPath, `${formattedTaskJson}\n`);
    } catch (error) {
      throw `Encountered an error formatting ${taskPath}: ${error}`;
    }
  });
};

module.exports.buildDocs = (docsDir = 'docs', options = {}) => {
  if (options.validate !== false) {
    module.exports.validateTasks();
  }

  const tasks = glob.sync('tasks/*.json');
  const taskIndexMdLines = [];
  const tagHash = {};

  if (fs.existsSync(docsDir)) {
    fs.rmSync(docsDir, {recursive: true});
  }

  fs.mkdirSync(docsDir);

  tasks.forEach((taskPath) => {
    try {
      const taskJson = fs.readFileSync(taskPath, 'UTF-8');
      const taskHandle = taskPath.match(/\/([\w-]+)\.json$/)[1];
      const taskDocsDir = `${docsDir}/${taskHandle}`;
      const task = JSON.parse(taskJson);

      fs.mkdirSync(taskDocsDir);

      const description = `${task.docs}`.split(/(\r?\n){2,}/)[0];

      const markdownLinkToTask = `* [${task.name}](./${taskHandle})`;
      taskIndexMdLines.push(markdownLinkToTask);

      const addToTagHash = (tag) => {
        if (!tagHash[tag]) tagHash[tag] = [];
        tagHash[tag].push(markdownLinkToTask);
      };
      task.tags
        ? task.tags.forEach(addToTagHash)
        : addToTagHash('Uncategorized');

      // write script.liquid
      fs.writeFileSync(`${taskDocsDir}/script.liquid`, task.script);

      // build README.md
      let readmeMd = `# ${task.name}`;
      readmeMd += `\n`;

      if (task.tags && task.tags.indexOf('Advanced') !== -1) {
        readmeMd += `\n**🚨 This is an advanced task, intended for technical users. For tasks like these, the Mechanic team only offers support with platform-level issues. For help with task-level issues (e.g. debugging, configuration, customization, monitoring, etc), see [Hire a Mechanic developer](https://learn.mechanic.dev/hire-a-developer).**`;
        readmeMd += `\n`;
      }

      readmeMd += `\nTags: `;
      readmeMd +=
        task.tags && task.tags.length > 0
          ? task.tags.join(', ')
          : '(not tagged!)';
      readmeMd += `\n`;

      if (description) {
        readmeMd += `\n${description}`;
      }

      readmeMd += `\n`;
      readmeMd += `\n* View in the task library: [tasks.mechanic.dev/${taskHandle}](https://tasks.mechanic.dev/${taskHandle})`;
      readmeMd += `\n* Task JSON, for direct import: [task.json](../../ta

[... Full documentation in per-file docs ...]

---

## File: lib/build.js

# build.js

## File Metadata

- **Path**: `lib/build.js`
- **Type**: JavaScript
- **Size**: 75 bytes (5 lines, ~6 words)
- **Last Modified**: 2025-11-18T08:15:27.000Z

## Original Source

```javascript
const util = require('./util');

util.formatJsonFiles();
util.buildDocs();

```

## High-Level Overview

JavaScript source file. 

## Detailed Analysis

**Code Structure:**

- Dependencies: 1


## Key Components

See detailed analysis above for component breakdown.

## Usage and Examples

Usage depends on the project context. See related files for integration examples.

## Dependencies and Related Files

**Dependencies:**

- `./util`

## Security and Performance Notes

No obvious security concerns detected in automated scan.

## Testing and Validation

Testing should be performed according to project standards.


[... Full documentation in per-file docs ...]

---

# Appendices

## A. Directory Structure

```
.
├── lib/                 # Library and utility modules
├── tasks/               # Task definitions (350+ tasks)
├── docs/                # Generated task documentation
├── .github/             # GitHub configuration and workflows
├── .husky/              # Git hooks
├── signatures/          # Contributor signatures
└── package.json         # Project metadata
```

## B. Technologies Used

- **Liquid**: Templating language for task logic
- **JSON**: Task definition and configuration format
- **JavaScript**: Build scripts and utilities
- **Node.js**: Runtime environment
- **GitHub Actions**: CI/CD automation

## C. Contributing

See CONTRIBUTING.md in the repository root for guidelines on contributing to this project.

## D. License

This project is licensed under the MIT License. See LICENSE file for details.

---

*End of Comprehensive Documentation Book*

**For detailed file-by-file documentation, see the individual _docs.md files throughout the documentation tree.**
