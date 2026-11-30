# Menexus-GmbH default community health files

This repository holds the organisation-level defaults for repositories that do not define
their own files:

- `.github/pull_request_template.md`
- `.github/ISSUE_TEMPLATE/agent-task.yml`

GitHub applies these defaults to repositories in the organisation that do not have the same
path. A repository overrides a default simply by adding its own file at that path.

The full repository standard (five files, gate shape, labels and exemptions) is documented in
[`baarbaaryan/4.0-Agentz`](https://github.com/baarbaaryan/4.0-Agentz) custody and applied in
`4.0-Agentz`, `5.0-Cortex`, `0.1.2-ApuSiteKit` and `9.4-EvolutionaryNetwork`.

## What this repository is not

- It is not a gate. A default template does not run tests; each repository still needs its
  own `gate` workflow.
- It grants no authority to sign, authorise, deploy, publish or merge.
- It contains no secret, token or personal record.

Status: [D] prepared by an AI session on 2026-11-30. Unsigned.
