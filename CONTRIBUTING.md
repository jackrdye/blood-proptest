# Contributing to `blood-proptest`

`blood-proptest` is a pure, deterministic, zero-capability (`caps: []`), zero-float property-based testing, delta-debugging shrinking, and stateful model-checking library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Bit-for-bit determinism & zero floats:** All generators and shrinkers must be strictly deterministic for a given `seed: u64` (or `std.Tape` draw) and use exact integer arithmetic only.
- **Shrinker soundness:** Every `shrink_*` function must return `Error.InitialInputPassed` when the initial input passes, guarantee that the returned `minimal` candidate still satisfies `fails_pred`, and strictly bound evaluations by `max_steps`.
- **Keep benchmarks in `bench_tests.blood`:** Never name benchmark files `bench.blood`, so downstream `caps: []` consumers pass `blood check`.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
