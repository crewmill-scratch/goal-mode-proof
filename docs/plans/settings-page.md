# Settings on one page

Refs the goal in issue 2.

## Design

A read model gathers each setting with its value and source, and one page renders it.

## Tasks

```crewmill-tasks
version: 1
tasks:
  - key: read-model
    title: Read the settings through one module
    role: backend
    size: M
    acceptance:
      - Every settings read goes through the module.
  - key: settings-page
    title: Show the settings on one page
    role: platform
    size: XL
    depends: [read-model, overrides]
    acceptance:
      - The page lists every setting with its source.
```
