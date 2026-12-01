# brio

## Workspace

- The root is a virtual workspace. `cli/` (`brio_cli`) is the only binary and builds the `brio` command; everything under `crates/` is a library.
- Crates live at `crates/<name>` with package name `brio_<name>` (underscores, not hyphens).
- Every compiler phase emits Lens records through `brio_lens`; see `crates/lens/docs/adr/`.

<!-- afk:init -->
## Commits

- Every commit is `type(scope): description`: one line, at most 72 characters, lower case,
  imperative, no trailing period. `type` is one of
  `feat fix docs style refactor perf test build ci chore revert` (`!` marks a breaking change);
  `scope` is optional and comes from `.githooks/scopes`.
- A commit message is that one line and its sign-off: no body, no other trailers. Every commit
  is signed off under the [Developer Certificate of Origin](DCO) with `git commit -s`.
- `git config core.hooksPath .githooks` arms the hooks that hold a commit to this rule.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues on `sounds-global/brio`, through the `gh` CLI. See
`docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels: `needs-triage`, `needs-info`, `ready-for-agent`,
`ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

See `docs/agents/domain.md`.

### AFK gate

An unattended `afk run <parent>` holds each ticket and the finished parent to the checks in
`docs/agents/afk-gate.md`, and never runs what that file forbids.
<!-- /afk:init -->
