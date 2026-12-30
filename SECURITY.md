# Security Policy (`blood-proptest`)

> **Pre-Alpha / Unaudited:** `blood-proptest` is experimental and has not undergone an independent security audit.

## Security Scope

`blood-proptest` is a pure, deterministic, zero-capability (`caps: []`) testing library with zero `.Net`, `.Fs`, `.Clock`, `.Env`, or `.Process` host access. Note that `Prng` (SplitMix64) is a non-cryptographic pseudorandom generator intended strictly for reproducible testing and fuzzing — **never** use `Prng` for cryptographic keys, nonces, tokens, or security-sensitive randomness.

High-priority issues for `blood-proptest` include:
- Any non-termination, unbounded step-budget violation, or integer overflow/underflow trap in generators or shrinkers
- Soundness bugs where a shrinker returns a candidate that no longer reproduces the failing predicate
- Non-deterministic replay divergence for identical seeds
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
