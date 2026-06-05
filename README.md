# verity-demo — gate your ML result-claims in CI

> Your model card says **98% accuracy**. Did anyone check it isn't just the base rate?

A tiny example repo that runs [`verity-check`](https://github.com/StellarRequiem/verity-core) in CI.
Every result-claim this project reports — in [`results/claims.jsonl`](results/claims.jsonl) — is
verified on every pull request. A claim that's overfit, leaked, under-powered, or no real lift over
the base rate **fails the build**, the same way a linter fails on bad code.

## See it catch a real mistake

`results/claims.jsonl` holds the project's honest metrics — they clear the bar, so CI is green ✅.

[**This pull request →**](../../pull/1) adds a `fraud-detector` claiming **98.5% accuracy**. Looks
great. But the fraud base rate is 98%, the sample is 90 rows, and it was never evaluated
out-of-sample — so the model barely beats *"always predict not-fraud."* A human reviewer waves it
through; **CI does not**:

```
[REFUSE] fraud-detector v3 (offline) — sample 90 < hard floor 100 — noise
         (+ accuracy 0.985 ≤ base rate 0.98 — no real lift · not out-of-sample · leakage unchecked)
```

## Use it in your repo (6 lines)

```yaml
# .github/workflows/verify.yml
on: [pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: StellarRequiem/verity-core@v0.1.0
        with:
          claims: results/claims.jsonl    # one result-claim per line (JSON)
          truth:  results/truth.yaml       # your domain's thresholds
```

Exit code gates CI: **0 PASS · 1 WARN · 2 REFUSE**. A PASS means *trustworthy*, not *profitable*.

Built with [verity-core](https://github.com/StellarRequiem/verity-core) ·
[@StellarRequiem](https://github.com/StellarRequiem).
