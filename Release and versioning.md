# Release and versioning

## Versioning

The packages are `0.x`. Under `0.x`, a minor bump may break the API of `@gimbal/core`; a patch will not. The public surface is what `packages/core/src/index.ts` exports, and the content address of a Control is treated as part of that surface: changing how a control normalizes changes the address, so it is a breaking change with a migration note.

`1.0` needs three things, none of which exist yet:

1. a measured result on a real model, recorded in the ledger with a witness;
2. a stable steering file format with at least one external consumer;
3. the conformance thresholds (κ, closest-pair angle) justified by something other than convenience.

## Branches and commits

- `main` is protected by review, not by a bot: a PR needs review and green CI.
- Work happens on `feat/…`, `fix/…`, `docs/…`, `chore/…` branches.
- Commits use the DCO sign-off (`git commit -s`). There is no CLA.
- Conventional-commit prefixes (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`, `test:`) match `CHANGELOG.md`, which follows Keep a Changelog.

## What CI enforces

| Workflow | Gate |
|---|---|
| `ci.yml` | build, typecheck and tests on Node 20 and 22; the example is byte-reproducible; the CLI exit-code contract holds |
| `docs.yml` | the site builds, every page has a title and a stylesheet, no absolute `/` link and no surviving `.md` link |
| `deps.yml` | dependency review and a production audit |
| `codeql.yml` | static analysis |
| `scorecard.yml` | supply-chain posture on a schedule |
| `pinned-canary.yml` | opens an upgrade-candidate issue when a pinned major drifts |

## Releasing

1. Update `CHANGELOG.md` under `Unreleased`.
2. Bump versions with a single commit; the workspace versions move together.
3. Tag `vX.Y.Z`, write release notes from the changelog, and attach nothing that CI does not build.
4. If the release changes the Control IR, say so in the notes: the content address changes with it.
