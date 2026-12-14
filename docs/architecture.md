# Performance Engineering Lab Architecture

## Purpose

This repository is a public, GitHub-hosted workspace for studying Anthropic's original Performance Engineering take-home without a local development environment. GitHub Actions is the execution machine. The repository must preserve the upstream exercise and must not publish or redistribute solution code.

This is an engineering exercise and evidence trail, not a claim of employment endorsement or a reproduction of Anthropic's confidential/current hiring process.

## Current repository facts

- Public fork: `mojtaba-arvin/original_performance_takehome`
- Upstream: `anthropics/original_performance_takehome`
- Default branch: `main`
- Private solution repository: `mojtaba-arvin/original-performance-takehome-private`
- Challenge source baseline commit: `d1b83a5ca70b3d218b771ef96154e38091368534` (the exercise files remain unchanged from this baseline). The private runner checks out the exact public commit selected by the `workflow_dispatch` event.
- The exercise's documented verification command is `python tests/submission_tests.py`.
- Actions run `49215791433` measured the unchanged starter at 147734 simulator cycles; this is the measured baseline, not a result of an optimized solution.
- The submission harness imports `KernelBuilder` from `perf_takehome.py`, but imports the machine/reference implementation from `tests/frozen_problem.py`. The official `tests/` tree is immutable.

Historical model scores in the upstream README refer to a different, faster two-hour task starting at 18,532 cycles. They are not directly comparable to this 147,734-cycle starter.

## Repository roles

### Public repository

Contains the upstream exercise, official evaluator, public process documentation, and two isolated workflows:

- `.github/workflows/official-validation.yml`: public-only baseline validation; it has no private credentials.
- `.github/workflows/private-solution-evaluation.yml`: owner-only manual evaluation of one immutable private commit.

Never commit solution source, patches, private experiment branches, traces, raw private test logs, debug dumps, or secrets here.

### Private repository

`mojtaba-arvin/original-performance-takehome-private` is the source of truth for solution code and experiment history. The initial workspace structure and experiment protocol are merged. It does not need Actions CI.

## Execution paths

### Public baseline validation (operational)

The public workflow checks out only the public fork, verifies the upstream `tests/` tree, runs correctness separately, and confirms the expected starter baseline: 147734 cycles and eight unmet performance thresholds.

### Private solution evaluation (workflow implemented; credentials pending)

1. The owner dispatches the manual workflow from `main`, selecting a full private commit SHA.
2. Before minting a token, the workflow rejects non-owner dispatches, non-`main` refs, and malformed SHAs.
3. A GitHub App installation token is minted with Contents: read and scoped to the one private repository.
4. The runner checks out the exact private commit and verifies its SHA.
5. It copies only `solution/perf_takehome.py` over the public starter's `perf_takehome.py`.
6. It verifies the official test tree is unchanged, runs correctness, then runs the full official suite.
7. Only the public base SHA, pass/fail statuses, and cycle count are written to the public job summary. No source, raw output, patches, traces, or artifacts are published.
8. The private checkout and temporary logs are removed; the hosted runner is discarded.

This path is **not operational yet**: the App must be installed on the private repository with Contents: read, and the public repository must have `PRIVATE_SOURCE_APP_CLIENT_ID` and `PRIVATE_SOURCE_APP_PRIVATE_KEY` configured. The private repository must also contain `solution/perf_takehome.py`.

## Security boundary

- Private workflow trigger is `workflow_dispatch` only; no PR, issue, push, schedule, or workflow-run trigger.
- Owner and default-branch checks run before token creation.
- The private input is a full immutable commit SHA, not a branch or arbitrary URL.
- The App token is read-only, scoped to one repository, and not passed to the test process.
- Checkout credential persistence is disabled.
- No shared cache or artifact upload is used for private source.
- Raw private test output is withheld from logs and summaries.
- The runner is ephemeral but is not a confidential-compute enclave. Private code is present while tests execute; only trusted commits should be run.
- Third-party Actions are pinned to full commit SHAs.

## Benchmark protocol

- Primary metric: simulator clock cycles from the official harness; runner wall-clock duration is operational telemetry only.
- Run `python tests/submission_tests.py CorrectnessTests` and then `python tests/submission_tests.py`.
- Keep randomized correctness checks, tests, thresholds, frozen evaluator, and benchmark inputs unchanged.
- Repeat promising runs because the harness uses randomized correctness inputs.
- Record public base SHA, private commit SHA, workflow run URL, correctness status, cycle count, Python version, timestamp, and repeatability notes in the private experiment record.
- Never compare the 147734-cycle baseline with the historical 18,532-cycle task as if they were the same exercise.

## Change policy

- Public workflow and documentation changes go through PRs.
- Solution changes stay in the private repository.
- Never modify upstream exercise files to make the workflow convenient.
- Do not adopt the full Bootstrap template; this narrow third-party fork borrows only ownership, immutable-input, PR, and evidence principles.
