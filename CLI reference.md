# CLI reference

```
gimbal <verb> [arguments]
```

## Verbs

| Verb | What it does |
|---|---|
| `init <name>` | Writes a starter `.steer.yaml` and a pack skeleton |
| `axes check <pack>` | Reports κ, the closest pair and per-axis norms; exits 3 when the pack is not conformant |
| `axes ortho <pack> --order a,b,c [--lock a]` | Orthogonalizes in the given order, honoring locks; reports collateral loss per axis |
| `steer "<add ±Nσ axis> [scope] [only ...]" --pack <pack>` | Parses a steering instruction into a Control and prints it with its content address |
| `matrix <observations.json>` | Estimates the response matrix from observations |
| `solve <observations.json> --target axis=value,...` | Solves for a control that reaches the target, within `--max-control` (default 4) |
| `check <file.steer.yaml> --pack <pack>` | Validates a steering file against a pack and prints the rendered prompt |
| `prompt <file.steer.yaml> --pack <pack>` | Renders the prompt a steering file would produce |
| `help`, `version` | Usage and version |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 2 | Usage error: unknown verb, missing argument, unreadable file |
| 3 | Conformance failure: the pack or steering file is lawful syntax but not a lawful basis |
| 4 | Budget refusal: the request needs more control than the limit allows |

The distinction matters. Exit 3 means "this would steer with a coupled basis"; exit 4 means "this would exceed the budget you set". A caller can react differently to each, and CI asserts both rather than trusting a message.

## Examples

```console
$ gimbal axes check examples/review-bot/pack.json
κ 25.615 ... closest pair caution/warm 37.3°
# exit 3

$ gimbal axes ortho examples/review-bot/pack.json --order caution,terse,formal --lock caution
warm loses 59.3% of its collateral

$ gimbal solve examples/review-bot/observations.json --target warm=1
# exit 3: needs control 100, limit 4
```

`gimbal axes check --max-kappa 1000 examples/review-bot/pack.json` exits 0: the threshold is a decision, and the demo pack is deliberately bad so the check is visible.
