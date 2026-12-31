# `blood-proptest` — Agent & Contributor Guide

Deterministic property-based testing, Zeller `ddmin` shrinking, and stateful model-checking (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_proptest.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `gen.blood` — Deterministic PRNG generators and combinators
- `shrink.blood` — Zeller `ddmin` sequence shrinking and integer shrinking
- `runner.blood` — Seeded property runner and stateful model-checker
- `proptest_tests.blood / bench_tests.blood` — Determinism, shrinking, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []`; given the same seed, generated inputs and minimal counterexamples must be bit-for-bit reproducible.
- Shrinkers must strictly decrease complexity and terminate deterministically.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
