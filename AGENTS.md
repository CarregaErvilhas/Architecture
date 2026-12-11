# AGENTS.md

Shared architecture documentation for the O Carro Elétrico group (`CarregaErvilhas/Architecture`): cross-project data dependencies, infrastructure overview, Zerops exposure runbook, Cloudflare zone rules, and charging-site grouping (station area) rules.

- English for all documentation, diagrams and commit messages.
- Diagrams are Mermaid in Markdown, so they render on GitHub and diff cleanly as text.
- Describe what the code and infrastructure do now. Never copy volatile numbers (limits, counts, prices) from code; name the file or dashboard that owns them.
- Update the matching file here in the same change whenever a published artifact, host, Zerops service, Cloudflare resource, zone rule or workflow schedule is added, removed or changed.
- Public repo: no IPs, no cloud resource IDs (Zerops project/service, Cloudflare account/zone/D1/KV/rule), no personal emails, no cloud account/org names, no personal names and no dates of our own changes. Use placeholders (`<project-id>`) and say where to look up the live value.
- Commits require `git commit -s` (DCO, enforced by `.github/workflows/dco.yml`).
- Merges are by PR into a protected `main`. Merging is the maintainer's call, never an agent's.
