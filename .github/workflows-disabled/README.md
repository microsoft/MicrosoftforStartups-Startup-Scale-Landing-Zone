# Disabled workflow templates

These workflow definitions are preserved for review but are intentionally outside
`.github/workflows`, so GitHub Actions does not register or run them.

- Deployment templates require repository-specific Azure identities, environments,
  variables, secrets, and approval controls before activation.
- The integration template requires an approved isolated test subscription and
  explicit cost and teardown ownership.
- The Pages template must remain disabled while this repository is private and
  until publishing and canonical-domain ownership are approved.

Before activating a template, move it into `.github/workflows`, review its
permissions and triggers, keep all third-party actions pinned to immutable commit
SHAs, and complete the repository's security and operations review.
