# FAQ

**Is Gimbal a safety tool?**
No. It is a procedure for making steering edits auditable. A steering surface that can suppress an axis is dual-use, which is why `SECURITY.md` puts misuse in scope and why the budget and the conformance check exist: they make an edit legible, not harmless.

**Has it been run on a model?**
No. The core, CLI, cockpit and site are built and tested; the lab, the reference server and the proofs are not, and no measurement has been made. Any number in the documents is a design target or a synthetic example.

**Why does the core have no dependencies?**
Because a steering decision must be reproducible from files alone. Eigendecomposition, SVD, pseudoinverse, SHA-256, a YAML subset and the grammar parser are implemented in `packages/core` so that a claim about a steer does not depend on a dependency tree that changed since.

**Why TypeScript for the core and Python for the lab?**
The core is arithmetic over small dense matrices and a parser: TypeScript in strict mode with no runtime dependencies gives an exact, portable artifact. The lab needs tokenizers, model weights and an ecosystem that only exists in Python. The boundary between them is a file format (`pack.json`, `observations.json`), which is why the boundary can be tested from the TypeScript side.

**Why is the demo pack deliberately non-conformant?**
So the check is visible. `examples/review-bot/pack.json` has κ ≈ 25.6 and a 37.3° closest pair, and `gimbal axes check` exits 3 on it. A demo that passes every check demonstrates nothing.

**Why are coefficients integer ticks?**
So that comparisons are exact and a round trip through JSON is lossless. A control quantized to σ/8 can be compared, hashed and stored without a floating-point epsilon argument.

**Where do I report a bug in the documents?**
Open an issue with the `documentation` label. A document that overclaims is a bug of the same severity as a wrong formula, and the ledger is where the correction lands.
