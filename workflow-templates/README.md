# Starter workflows

These are GitHub starter workflows for repositories in the organisation. They appear in the
**Actions → New workflow** gallery and are a starting point, not a policy:

- `agentz-node-gate.yml` — install, test, one `gate` status.
- `agentz-python-gate.yml` — install, test, one `gate` status.

Replace the install and test commands with the repository's real ones. Do not add a browser
matrix, service container or deployment step to the default gate. The full standard is in
`baarbaaryan/4.0-Agentz` and the org README.
