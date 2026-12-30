## DASM Incremental Testing Policy v1.0 (2026-12-10)

The owner-approved [canonical policy](https://github.com/DASMe-9/DASM-Platform/blob/master/docs/operations/INCREMENTAL_TESTING_POLICY.md) supersedes older conflicting testing instructions. Read [this repository's implementation boundary](docs/INCREMENTAL_TESTING_POLICY.md) before selecting verification.

Run only new or affected tests and dependencies, comparing inputs with the last verified success for that scope. Reuse requires matching source, tests, lockfiles, commands and effective environment plus durable execution/report evidence. Failures, skips, cancellations and zero tests are never success. Documentation alone runs no application tests. Preserve all existing tests. A full suite requires a concrete technical reason and owner approval; do not trigger it on every push or merge. Do not duplicate the same tests across CircleCI, Codemagic, Docker or Vercel. GitHub Actions is excluded; mobile signing/distribution remains with Codemagic. Record unknown usage/cost explicitly, and do not buy credits without approval.

## No AI-tool attribution (owner order 2026-12-30)

Never add `Co-authored-by` trailers, `Generated with ...` / `Made with ...` lines, or any AI tool attribution to commits, pull request descriptions, code, or docs. `.claude/settings.json` sets `"attribution": { "commit": "", "pr": "", "sessionUrl": false }` so Claude Code does not append them.
