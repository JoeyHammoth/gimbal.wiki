# Steward handbook

The research half of Gimbal is a procedure for making claims checkable. The point is not ceremony; it is that an interpretability claim is cheap to make and expensive to check, so the checking has to be scheduled before the claim is made.

## The ledger

`research/ledger.yaml` holds every claim with:

- **an id and a statement** — the claim in one sentence, in the form that could be shown false;
- **an evidence level** — how strong the witness is;
- **a witness** — a test, a file, a command or a link that someone else can run.

The highest level currently recorded is E1 (a deterministic test in this repository). Claiming higher without the witness is the failure mode the ledger exists to prevent.

## Pre-registration

`research/prereg/TEMPLATE.yaml` is the form: question, prediction, the metric, the sample, the stopping rule, and what would count as disconfirming. A pre-registration is registered *before* the run and is not edited afterwards; a change is a new registration that cites the old one.

**Independence rule:** the research steward cannot approve their own pre-registration. With one maintainer this cannot bind yet, and `MAINTAINERS.md` says so rather than pretending the rule is in force.

## What gets promoted

A claim moves up a level only when its witness exists and someone other than the author has run it. Routine reversals are expected and are not failures: a claim that cannot be reproduced gets demoted in the ledger with a note saying what was tried. The demotion is the honest record.

## Where the rules are written

- `docs/06-research-program.md` — the program, the artefacts and the gates.
- `docs/09-lawful-steering-specification.md` — the normative specification the checks implement.
- `GOVERNANCE.md` — who decides, and the isolation rules for `packages/core` and the ledger.
- `SECURITY.md` — the misuse policy: a steering surface that can suppress an axis is a dual-use tool, and reports about misuse are in scope.
