# .github

This repository contains shared workflows and configuration for the **im-guinea-pig-org** organization.

## Shared Workflows

### Starter Workflow Templates

Workflow templates in [`workflow-templates/`](./workflow-templates) appear in the **Actions** tab when any repository in the organization creates a new workflow. Each template consists of:

- A `.yml` workflow file
- A `.properties.json` metadata file with the same base name

### Reusable Workflows

Reusable workflows in [`.github/workflows/`](./.github/workflows) can be called from any repository in the organization using the `uses:` keyword:

```yaml
jobs:
  call-reusable:
    uses: im-guinea-pig-org/.github/.github/workflows/reusable-ci.yml@main
```

## Adding New Workflows

- **Starter templates**: Add a `<name>.yml` and `<name>.properties.json` pair to [`workflow-templates/`](./workflow-templates).
- **Reusable workflows**: Add a workflow with `on: workflow_call` to [`.github/workflows/`](./.github/workflows).
