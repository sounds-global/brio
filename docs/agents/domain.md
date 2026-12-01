# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`CONTEXT.md`** or **`GLOSSARY.md`** at the repo root, or **`GLOSSARY-MAP.md`** with one glossary per
  context at `docs/glossary/<context>.md`: the project's own terms. Use them in code, commits and
  everything written to GitHub.
- **`docs/adr/`**: decisions already made. Read the ADRs that touch the area you're about to work in.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest
creating them upfront. The `/domain-modeling` skill creates them lazily when terms or decisions
actually get resolved.
