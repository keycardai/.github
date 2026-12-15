# keycardai/.github

Organization-wide GitHub Actions workflows and repository defaults for the `keycardai` organization.

## Workflows

- `.github/workflows/check-action-pins.yaml`: Verifies that GitHub Actions (`uses:`) and container image references are pinned to full commit SHAs or SHA-256 digests using `zizmor`. Designed to run as an organization Required Workflow across `keycardai` repositories.
