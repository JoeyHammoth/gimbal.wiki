# Architecture

Four packages, one direction of dependency: `core` knows nothing, `cli` and `cockpit` know `core`, and nothing knows either of them.

```
packages/core      pure functions: axes, linalg, orthogonalize, Control IR, scope, grammar,
                   steering file, budget, response, prompt, pack JSON, YAML subset, SHA-256
packages/cli       the `gimbal` command: reads files, calls core, prints, sets exit codes
packages/cockpit   a static page; instrument.ts holds the logic, app.ts only touches the DOM
examples/          the synthetic review-bot pack, observations and steering file
scripts/           build-site.mjs, make-examples.mjs, pin-actions.mjs, serve-site.mjs
```

## Invariants

1. **The core has no runtime dependencies and no I/O.** Not a preference: a steering decision has to be reproducible from a file, and a dependency tree is a thing that changes under you. Eigenvalues, SVD, pseudoinverse, SHA-256, the YAML subset and the grammar parser are all implemented in `core`.
2. **A control is data, not code.** `Control` is a typed IR with a content address derived from its normal form; two controls that differ only in spelling have the same address.
3. **Coefficients are integer ticks.** They are quantized to eighths of a standard deviation (`σ/8`) so that a comparison is exact and a round trip through JSON is lossless.
4. **A pack is checked, not trusted.** `axes check` computes the Gram matrix and the condition number κ and fails conformance (exit 3) rather than silently steering with a coupled basis.
5. **A refusal is an exit code.** A budget refusal is exit 4 with `GIMBAL_E_BUDGET`, a conformance failure is 3; neither is a printed warning with a zero status.

## Why the seams are where they are

- **`linalg.ts` owns numerics, `orthogonalize.ts` owns policy.** The question "which vector moves when a basis is orthogonalized" is a policy question (locks, Löwdin ordering) and belongs with the thing that can be explained, not with the solver.
- **`instrument.ts` is DOM-free.** The cockpit's arithmetic is testable in Node, which is why 5 tests cover it without a browser.
- **`pack-json.ts` is a boundary.** Everything crossing a file edge is validated on the way in and normalized on the way out.

The choices with alternatives are recorded in `docs/adr/`, starting with `0001-a-zero-dependency-static-site.md`.
