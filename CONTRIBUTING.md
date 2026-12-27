# Contributing to Architecture

Thanks for contributing. There is no CLA: you keep copyright to your work and sign off each commit under the Developer Certificate of Origin.

## Scope

This repository holds the cross-project architecture documentation, data dependencies, infrastructure overview, runbooks and hubs specification for the O Carro Elétrico group. Read [AGENTS.md](AGENTS.md) before editing.

- Use English for all documentation, diagrams and commit messages.
- Keep diagrams as Mermaid in Markdown so they render on GitHub and diff cleanly.
- Describe what the code and infrastructure do now; never copy volatile numbers (limits, counts, prices) from code — name the file that owns them.
- Public repository: no IPs, cloud resource IDs, personal emails, cloud account/org names, personal names or dates of changes. Use placeholders and state where to look up the live value.

## Sign-off (DCO)

Every commit must carry a `Signed-off-by` line (`git commit -s`), certifying the [Developer Certificate of Origin](DCO):

```sh
git commit -s -m "docs: update data dependencies for hourly feed"
```

The name and email must match the commit author. CI (`dco.yml`) rejects PRs with unsigned non-merge commits (Dependabot PRs are skipped).

## Licence

All documentation in this repository is licensed under [CC BY 4.0](LICENSE).

## Review

All changes go through a PR reviewed by [CODEOWNERS](.github/CODEOWNERS). Merges into `main` are squash or rebase only.
