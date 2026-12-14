# Baseline CI

This workflow validates only the public fork revision. It does not retrieve or execute private solution code.

## Triggers

- Push to `main`
- Pull requests targeting `main`
- Manual dispatch

The workflow has read-only repository permissions and receives no private-repository credential.

## Validation performed

1. Checks out the public revision with persisted Git credentials disabled.
2. Uses Python 3.12 without dependency caching.
3. Fetches the upstream default branch and verifies that `tests/` is unchanged relative to upstream.
4. Runs `python tests/submission_tests.py`.
5. Publishes the test outcome and cycle count in the run log/summary.

The test output is public because this workflow evaluates only the public starter. A private solution must never be committed to this repository or evaluated by this public workflow. Do not place solution code, patches, private traces, or private experiment inputs in this repository.

## Scope

This is the public baseline/contract check. It is not the private-solution execution path described as a future architecture in ADR 0001. The private execution path remains disabled until a private solution repository exists and its access mechanism, token scope, workflow trust boundary, and disclosure policy have been explicitly configured and tested.

## Security note

Do not add private-repository secrets to this workflow while it runs on untrusted pull-request code. A separate owner-only manual workflow and a separately reviewed credential design are required before private inputs can be fetched.
