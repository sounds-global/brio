# AFK gate

The checks an unattended `afk run <parent>` holds its work to, for a Rust repository. The run reads this file from the default branch and refuses to start without it.

## Per-ticket gate

Run after each ticket, against the commits that ticket added. Every command runs from the
repository root with `CARGO_BUILD_JOBS=4` set.

The **touched crates** are the workspace crates that own a file the ticket changed. Their
**direct dependents** are the workspace crates that list a touched crate as a dependency
(`cargo metadata --format-version 1 --no-deps` gives both). `<crates>` below is one `-p <name>`
for each touched crate and each direct dependent.

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --no-tests=pass <crates>
cargo test --doc <crates>
```

When the ticket changed no crate (documentation only), the two test commands are skipped.

`cargo test --doc` takes only the crates of `<crates>` that have a library target; cargo exits
101 with `no library targets found` when asked for doctests of a binary-only crate, so such a
crate is left out of that command. When no crate of `<crates>` has a library target, the command
is skipped, and that is a pass.

## Parent-completion gate

Run once, when every ticket of the parent is closed, against the whole branch, with
`CARGO_BUILD_JOBS=4` set.

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo nextest run --workspace --no-tests=pass
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
cargo test --doc --workspace
```

`cargo test --doc --workspace` is skipped when no workspace crate has a library target.

## Never run

- `cargo nextest run --workspace` during the per-ticket gate: it belongs to parent completion only.
- `cargo nextest run --profile ci` or `--profile release`, or any other run of the slow tests the
  default profile filters out. The one exception is a slow test the ticket itself added: run that
  test alone, by its exact name: `cargo nextest run -p <crate> --ignore-default-filter -E 'test(=<name>)'`.
- `mdbook test` in any form: it links about 3 GB per core and freezes the machine.
- `cargo publish`, a deploy, or anything that changes a live service.
