# Gimbal

Gimbal is a lawful steering layer for language models. "Lawful" is a claim about procedure, not about safety: every activation edit is a typed object with a budget, a conformance check and a witness, so a claim about what a steer did can be checked by someone who did not run it.

The project is deliberately split between what exists and what does not.

| Part | State |
|---|---|
| `@gimbal/core` — axis algebra, orthogonalization, Control IR, budget, grammar, steering file, response matrix | **Built and tested** (72 tests) |
| `@gimbal/cli` — `init`, `axes check`, `axes ortho`, `steer`, `matrix`, `solve`, `check`, `prompt` | **Built and tested** (11 tests) |
| Cockpit — static instrument panel, DOM-free logic in `instrument.ts` | **Built and tested** (5 tests) |
| Documents and the site | **Written**, published to Pages |
| Research lab (Python), reference server, Bend and Lean proofs | **Not built** |
| Any measurement on a real model | **Not done** |

The last two rows are the important ones. Nothing in this repository has been run against a model, and no number here is an empirical result.

## Quick start

```console
$ pnpm install
$ pnpm build
$ pnpm test
$ node packages/cli/bin/gimbal.mjs axes check examples/review-bot/pack.json
$ pnpm site && pnpm serve   # http://localhost:4321
```

The example pack in `examples/review-bot/` is synthetic and byte-reproducible: `node scripts/make-examples.mjs` regenerates it, and CI fails if the output changes.

## Reading order

1. [Documents](https://joeyhammoth.github.io/gimbal/) — the design, the maths, the plan, and what is deliberately out of scope.
2. [[Architecture]] — the module map and the invariants the core refuses to break.
3. [[CLI reference]] — the verbs and the exit-code contract.
4. [[Steward handbook]] — how a claim gets into `research/ledger.yaml`, and what stops it getting in without a witness.

## Where to start if you want to help

- Read `docs/07-roadmap-and-implementation-plan.md` — the phases are ordered by what would falsify the project first.
- `good first issue` and `help wanted` labels mark work that does not need the whole design in your head.
- `CONTRIBUTING.md` describes the DCO sign-off and the review rules; `SECURITY.md` covers reports, including misuse of the steering surface.
