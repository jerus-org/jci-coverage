# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**jci-coverage** adds cyclomatic complexity and CRAP scores to a `cargo llvm-cov`
coverage report (Cobertura or lcov) and uploads it to OtterWise. It ships a crate
to crates.io and a generated CircleCI orb `jerus-org/jci-coverage` plus a
container image, in tag-lockstep, produced by `gen-circleci-orb`.

Two independent subcommands, and no subcommand that runs `cargo`: the project's
own job writes the report (`cargo llvm-cov --lcov`).

- `complexity` annotates the report, applies the gate (`--check-only`, maximums,
  baseline) and can post a pull request comment.
- `upload` posts a coverage file to OtterWise; it needs the CircleCI environment.

## Architecture

```
crates/jci-coverage/
├── src/
│   ├── main.rs             # mod declarations, tracing setup
│   ├── cli.rs              # Cli + Commands, dispatch
│   ├── complexity.rs       # the complexity subcommand
│   ├── complexity/         # cobertura, lcov, counter, plan, metrics, baseline, gate_report
│   ├── upload.rs           # the upload subcommand
│   ├── upload/             # ci_meta, git_meta, diff, diagnostics, otterwise, http
│   └── github.rs, github/  # the pull request comment
└── tests/cmd/*.trycmd      # CLI snapshot tests (trycmd)
orb/                        # GENERATED orb source and Dockerfile
gen-circleci-orb.toml       # the generator's config (hand-maintained)
.jci-coverage-baseline      # functions allowed to stay over the CRAP/complexity gate
```

- `orb/` is generated from the CLI's `--help` and `gen-circleci-orb.toml`: change
  the CLI or the config, then regenerate; never edit generated files by hand
  (`orb/src/examples/` is the exception, it is hand-written and listed under
  `custom_files`). The `# >>> gen-circleci-orb` regions of `.circleci/*.yml` are
  edited with `gen-circleci-orb update`, never by hand.
- `deny.toml` (workspace root) is the single source of truth for advisory
  ignores and license policy. `.cargo/audit.toml` and `crates/*/about.toml`'s
  accepted lists are derived from it by `jci-audit sync`: never edit them by
  hand.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and the crate's `CHANGELOG.md` are generated from the Conventional
  Commit titles: do not edit them.

## Development commands

```bash
just test            # clippy + check + doc + unit/CLI tests
just clippy          # cargo clippy --all --tests --all-features -- -D warnings
just audit           # jci-audit check (cargo-deny + cargo-audit)
just msrv            # cargo msrv verify (workstation tool)
just fmt             # nightly rustfmt + stable check
just cov             # lcov report with cargo llvm-cov, then complexity
just licenses        # regenerate THIRD-PARTY-LICENSES.md (cargo-about)
```

Regenerate CLI snapshots after intentional CLI changes:
`TRYCMD=overwrite cargo test --test cli_tests`, then read each diff. Use
`--dry-run` in snapshots that run `complexity` so nothing is written into the
`tests/cmd/*.in` directories.

## Repository-specific rules

- Edition 2024. `rust-version` is 1.89: keep it in step with `min_rust_version`
  in `.circleci/config.yml`. Verify with `just msrv` before every PR that changes
  dependencies or `Cargo.lock`.
- Before a PR, run `just fmt` first (nightly rustfmt via `rustfmt-nightly.toml`,
  then the stable check) and revert drift onto unrelated files, then
  `just clippy`, `just test` and `just audit`.
- CI also gates on the CRAP gate (`complexity_and_upload` with `max_complexity`
  15, `max_crap` 30 and `.jci-coverage-baseline`: a function at or over a limit
  fails, so split it rather than baseline it), the nightly doc build with
  `RUSTDOCFLAGS="--cfg docsrs -Dwarnings"`, and `gen-circleci-orb update` in
  check mode (`check-ci-wiring`).
- Tag prefixes: crate `jci-coverage-v<VERSION>`, workspace `v<VERSION>`.
  `release.toml` uses `consolidate-commits = false`.
- "Closes #N" in a commit or PR closes the issue on merge: use "Refs #N" unless
  the change finishes it.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate), plus `otterwise_drift.yml`, a scheduled check that OtterWise's own
uploader still posts the fields the tests record. The orb pins
`jerus-org/jci-coverage@<version>` are bumped by Renovate after each release.
Release calculates versions before an approval gate, then `toolkit/release_crate`
and `toolkit/release_prlog`; the `orb-release` workflow builds the image and
publishes the orb. The coverage jobs after the prlog update in `update_prlog.yml`
and `release.yml` carry a small `commands:` block to cover the head of `main`: no
toolkit job can do that yet (digital-prstv/circleci-toolkit#564). A pull request
runs `verify_commit_signatures`, which reads `pcu.toml` from `main`.
