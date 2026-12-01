# ml-template

Repository template for Cubs ML projects.

## Create a new project

1. On GitHub, use **Use this template** → **Create a new repository** and choose the new repository name.
2. The **Provision from template** workflow runs when `main` or `master` is created and replaces `ml-template` / `ml_template` with the new repo name across the repo, renames `src/ml_template/`, and commits the result.

The template repository itself does not run provisioning (`is_template` is true).

## Use locally

Clone the repository, activate your Python 3.12+ environment, then run:

```bash
./provision_repo.sh
```

This installs the package in editable mode, dev dependencies from `requirements-dev.txt`, and pre-commit hooks.