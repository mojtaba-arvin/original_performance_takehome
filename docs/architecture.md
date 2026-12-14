# Performance Engineering Lab Architecture

## Purpose

This repository is a public, GitHub-hosted workspace for studying Anthropic's original Performance Engineering take-home without a local development environment. GitHub Actions is the execution machine. The repository must preserve the upstream exercise and must not publish or redistribute solution code.

This is an engineering exercise and evidence trail, not a claim of employment endorsement or a reproduction of Anthropic's confidential/current hiring process.

## Current repository facts

- Public fork: `mojtaba-arvin/original_performance_takehome`
- Upstream: `anthropics/original_performance_takehome`
- Default branch: `main`
- The fork contains the upstream exercise plus a public-only official-validation workflow at `.github/workflows/official-validation.yml`.
- The exercise's documented verification command is `python tests/submission_tests.py`.
- The checked-in starter declares `BASELINE = 147734`. Actions run `49215791433` measured the unchanged starter at 147734 simulator cycles; this is the measured baseline, not a result of an optimized solution.
- The submission harness imports `KernelBuilder` from `perf_takehome.py`, but imports the machine/reference implementation from `tests/frozen_problem.py`. This is intentional isolation: changing the working simulator in `problem.py` cannot be used to change the evaluator.
- The official `tests/` tree is immutable for this project. Any change under `tests/` invalidates the experiment and must not be merged.

Historical model scores in the upstream README refer to a different, faster two-hour task starting at 18,532 cycles. They are context only and must not be presented as directly comparable results for this 147,734-cycle starter.

## Operating constraints

1. No local clone, local Python installation, local runner, or manual command execution is required from the owner.
2. The public fork provides the GitHub Actions runner because the private repository cannot run CI under the owner's current plan/limits.
3. Solution changes are kept outside this public repository.
4. The upstream tests and frozen evaluator remain unchanged.
5. Every accepted experiment is identified by immutable commit SHAs and reproducible inputs.
6. No public workflow may publish solution source, patches, instruction traces, debug dumps, raw test logs, or artifacts that could reconstruct the solution.
7. Do not claim a benchmark result until an actual Actions run has produced it.

## Repository roles

### Public repository: execution and evidence boundary

This fork contains:
- the upstream challenge and official evaluator;
- public, non-solution architecture and process documentation;
- a public-only CI workflow that validates the unchanged starter and official test tree;
- only reviewed, non-reconstructive result summaries, if publication is appropriate.

It must not contain:
- optimized `KernelBuilder` implementations or solution patches;
- private experiment branches or solution-bearing commits;
- raw traces, full test logs, debug dumps, or solution-bearing artifacts;
- secrets, private repository URLs containing credentials, or tokens.

The upstream `Readme.md`, `problem.py`, and `tests/` are treated as upstream-owned exercise material. Project documentation is added under `docs/` rather than rewriting the upstream instructions.

### Private solution repository: source of experiment changes

A separate private repository will hold only the owner's solution work and experiment history. It will store solution changes as reviewed commits or patch files against a known upstream/fork base SHA. It will not need its own Actions CI.

The private repository name and authentication mechanism are intentionally not hard-coded yet. They must be confirmed before the runner workflow is implemented.

## Execution architecture

### Operational public CI (implemented)

1. Pushes to `main`, pull requests targeting `main`, and manual dispatch run `.github/workflows/official-validation.yml`.
2. The workflow checks out only the public fork with persisted checkout credentials disabled.
3. It fetches upstream `main` and rejects execution if the public fork's `tests/` tree differs from upstream.
4. It runs the official correctness class independently, then runs `python tests/submission_tests.py` and checks the expected unoptimized-starter result: 147734 cycles and eight unmet performance thresholds.
5. The scoring command's exit code 1 is expected for the original slow starter; the workflow succeeds only when correctness passes and the expected baseline/test shape is confirmed.
6. It does not read private repositories, use private-repository secrets, or run solution patches.

### Future private-solution evaluation (not implemented)

1. The owner manually dispatches a separate owner-only workflow from the trusted default branch.
2. A short-lived, read-only credential retrieves one explicitly selected immutable commit from the private solution repository.
3. The runner applies the private patch only in its temporary workspace and never pushes it.
4. The runner verifies that `tests/` remains identical to upstream, then executes the official submission tests.
5. A parser emits only fields approved for disclosure. No source, patch, trace, raw output, cache, or solution-bearing artifact is published.
6. The runner is ephemeral; the patched workspace is discarded when the job ends.

The private workflow must be manual-only and owner-authorized. It must not run on `pull_request`, `pull_request_target`, `issue_comment`, `workflow_run`, or arbitrary public events. It must resolve the private input to a full commit SHA; it must not accept untrusted patch sources.

## Security boundary and safeguards

- Use a GitHub App installation token scoped to the private solution repository with Contents: read, if an appropriate App installation is available. A fine-grained read-only token scoped to that single private repository is a fallback, not the default.
- Store credentials only as Actions secrets in this public fork. Never put them in files, workflow inputs, command-line arguments, logs, artifacts, or caches.
- Keep the token out of the test process. Use a checkout step with credential persistence disabled; remove temporary credential material before running untrusted or complex code.
- Only the owner may dispatch the workflow. Do not expose the secret to pull-request workflows or forks.
- Set workflow permissions to the minimum required; the public repository's `GITHUB_TOKEN` should be read-only.
- Pin third-party Actions to full commit SHAs.
- In the public starter workflow, test output is public because the evaluated code is already public. In the future private workflow, do not print the patch, changed source, environment, git remote configuration, or raw test output.
- Never upload the private patched workspace, `trace.json`, debug output, or private raw test logs.
- Do not use shared caches for the patched workspace or private patch checkout.
- Treat the Actions runner as a temporary execution environment, not as a confidential compute enclave. The private code is present on that runner during the job. Only trusted, owner-authored commits may be executed.
- If a workflow change weakens these controls, stop and review it before merging.

## Benchmark protocol

- Primary metric: simulator clock cycles reported by the official submission harness.
- Wall-clock runner duration is operational telemetry only; it is not the performance score.
- Run the exact official command: `python tests/submission_tests.py`.
- Run the official correctness test independently; the starter is expected not to meet the performance thresholds.
- Keep the random-input correctness checks and all official thresholds intact.
- Record the public base SHA, private experiment SHA, workflow run URL, result status, cycle count (subject to publication review), Python version, and timestamp.
- The first complete scoring run measured the public starter at 147734 cycles on commit `94c06b34b831f3f4168d0787ff42f2449f62c368`; the initial workflow still treated the expected threshold misses as a failing job. The corrected workflow in PR #4 encodes the expected baseline semantics.
- Never compare a result against the historical 18,532-cycle task as if it were the same baseline.
- Repeat promising runs to detect accidental or input-sensitive results. The official harness does not seed its submission-test random generator, so a single passing run is not sufficient evidence for a robust optimization.
- Do not optimize the displayed score by changing `N_CORES`, the frozen evaluator, tests, thresholds, or benchmark inputs.

## Pull request and change policy

- Documentation and workflow changes are proposed through a branch and pull request.
- Do not commit solution changes to this public fork.
- Do not change upstream files merely to make the workflow convenient.
- Any future workflow PR must include a security review of triggers, token scope, checkout behavior, log handling, and artifact handling.
- Any test/evaluator change is rejected unless Anthropic explicitly changes the upstream exercise and the fork is updated from that upstream change.

## Bootstrap decision

Do not adopt the GitHub Repository Bootstrap template in this repository at this stage.

Bootstrap is designed to establish and maintain a shared engineering baseline across independent repositories, with managed-file ownership, manifest state, adoption/update PRs, and destination-side validation. This repository is a narrow fork of a third-party exercise whose upstream files and evaluation contract must remain stable. Applying the full template would add unrelated managed files and governance machinery, increase synchronization surface, and potentially conflict with the upstream exercise.

We will borrow only the general engineering principles that are useful here: explicit ownership, immutable inputs, reviewed PRs, and evidence-based verification. No Bootstrap manifest, adoption workflow, or template synchronization is introduced.

## Explicit non-goals

- No local-development setup.
- No public solution implementation.
- No automated publishing of raw benchmark artifacts.
- No modifications to official tests or frozen evaluator.
- No adoption of the full Bootstrap template.
- No claim that private-source-to-public-runner evaluation is operational until its credential boundary and a real run have been verified.
