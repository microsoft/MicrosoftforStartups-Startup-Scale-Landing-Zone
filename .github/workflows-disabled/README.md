# Disabled workflow templates

These workflow definitions are preserved for review but are intentionally outside
`.github/workflows`, so GitHub Actions does not register or run them.

- `terraform-classic.yml` and `bicep-classic.yml` are the classic operator-owned
  deploy templates described in `docs/ci-cd-setup.md`: plan or what-if on pull
  requests, deploy on `main` after a human approves the protected `prod`
  environment. Copy only one of them per subscription. They require
  repository-specific Azure identities, environments, variables, secrets, and
  approval controls before activation.
- `integration-test.yml` requires an approved isolated test subscription and
  explicit cost and teardown ownership.
- `github-pages.yml` must remain disabled while this repository is private and
  until publishing and canonical-domain ownership are approved.

Before activating a template, move it into `.github/workflows`, review its
permissions and triggers, keep all third-party actions pinned to immutable commit
SHAs, and complete the repository's security and operations review.
