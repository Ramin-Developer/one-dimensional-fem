# Performance Guardrail

## Policy

The scheduled and manually dispatched CI guardrail is informational: threshold exceedances produce warnings and a job summary but do not fail the workflow. Correctness tests remain the hard gate.

On pull requests and pushes, CI also validates the default baseline metadata itself so the version format and default runtime thresholds cannot silently drift below the recorded reference medians. Benchmark timing excludes one warm-up solve per mesh so JIT compilation and persistent Gauss-rule initialization do not distort medians. Five measured repeats are used by default.

## Baseline

Baseline version: `p3-2026-07-31`

| Elements | Reference median | Runtime warning limit | Sparse/dense ratio | Memory warning limit |
|---:|---:|---:|---:|---:|
| 64 | 0.0101 s | 0.0505 s | 0.100686 | 0.110 |
| 128 | 0.0150 s | 0.0750 s | 0.050946 | 0.055 |
| 256 | 0.0282 s | 0.1410 s | 0.025626 | 0.030 |

Runtime limits are five times the local warmed reference to accommodate shared-runner variability. Memory ratios are deterministic and use tighter margins. Custom mesh lists remain informational unless explicit thresholds are supplied.

## Baseline refresh policy

Use the baseline as a controlled evidence artifact, not as a default target for noisy or opportunistic tuning.

A baseline refresh is allowed only when all of the following are true:

1. The change is intentional and behavior-preserving, and the reason is documented in the PR description.
2. The complete correctness suite passes before and after the change, including the regression checks used by CI.
3. At least five warmed repeats are captured for the affected mesh sizes and recorded in `scripts/performance_baseline.m`.
4. The guardrail is evaluated with the updated baseline and the observed deltas are reviewed for real signal rather than runner noise.
5. The refresh is limited to the solver change being justified; unrelated benchmark drift is not silently folded into the same update.

Baseline refreshes should be auditable: keep the version string, observed medians, and rationale together so future readers can tell when and why the reference moved.

## Updating

Change `scripts/performance_baseline.m` only after an intentional solver change. Capture at least five warmed repeats, run the complete correctness suite, document the reason, and retain informational limits until results are stable across CI runs.
