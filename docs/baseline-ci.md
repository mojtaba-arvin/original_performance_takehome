# Baseline CI

This workflow validates only the public, intentionally unoptimized starter. It does not retrieve or execute private solution code.

## Triggers and permissions

- Push to `main`
- Pull requests targeting `main`
- Manual dispatch
- `contents: read` only; no private-repository credential is available to this workflow.

## Validation

1. Checks out the public revision with persisted Git credentials disabled.
2. Uses Python 3.12 without dependency caching.
3. Fetches upstream `main` and verifies that `tests/` is unchanged.
4. Runs the official correctness class independently: `python tests/submission_tests.py CorrectnessTests`.
5. Runs the full official scoring command: `python tests/submission_tests.py`.
6. Confirms the unoptimized starter's expected state: all 9 tests executed, the correctness test passed, 8 performance thresholds failed, and the simulator reported exactly 147734 cycles.

## Why the scoring command's exit code is expected to be 1

The public fork deliberately retains Anthropic's slowest starter implementation. It is not expected to pass the performance thresholds before optimization. A successful baseline workflow therefore means:
- the official correctness test passed;
- the official scoring suite ran;
- the expected 8 performance-threshold failures were observed; and
- the starter cycle count matched 147734.

This is not a claim that the starter meets the performance targets. The workflow fails if correctness fails, the test structure changes, or the measured starter cycle count differs from the declared baseline.

## Disclosure boundary

The test output is public because this workflow evaluates only the public starter. A private solution must never be committed to this repository or evaluated by this public workflow. Do not place solution code, patches, private traces, or private experiment inputs in this repository.

The separate `private-solution-evaluation.yml` workflow is manual-only and has no PR/push/issue triggers. It uses a read-only GitHub App installation token scoped to the private solution repository. It publishes only a non-reconstructive summary; the raw private test output and solution source are withheld. Its credentials must be configured separately.
