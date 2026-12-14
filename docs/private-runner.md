# Private solution runner

The workflow `.github/workflows/private-solution-evaluation.yml` is separate from public pull-request CI.

## Dispatch contract

- Trigger: `workflow_dispatch` only.
- Allowed actor: `mojtaba-arvin`.
- Allowed ref: `main` only.
- Input: one full 40-character private commit SHA.
- Public base: the current trusted `main` revision of this repository.
- Private overlay: exactly `solution/perf_takehome.py`, copied to the public exercise's `perf_takehome.py` in the ephemeral runner.
- Tests: upstream `tests/` must be byte-identical to upstream `main`; correctness runs separately, followed by the full official scoring suite.
- Output: only correctness status, all-tests-passed status, cycle count, public base SHA, and runtime. Raw output, source, patches, traces, and artifacts are not published.

The workflow does not accept a patch URL, branch name, PR number, or arbitrary archive. It checks out the exact requested private commit and verifies the resulting SHA.

## Required GitHub App configuration

Create or reuse a GitHub App that is installed on `mojtaba-arvin/original-performance-takehome-private` with **Contents: read** only. The installation must include that private repository. Do not grant Contents: write, Actions, Administration, or other permissions for this workflow.

In the public repository `mojtaba-arvin/original_performance_takehome`, configure:

- Actions variable `PRIVATE_SOURCE_APP_CLIENT_ID`: the GitHub App Client ID.
- Actions secret `PRIVATE_SOURCE_APP_PRIVATE_KEY`: the complete PEM private key for that App.

The workflow mints a short-lived installation token scoped to the one private repository and Contents: read. It uses that token only for the private checkout; checkout credential persistence is disabled. The token is revoked by the token action at job completion.

A Gateway App may be reused only if its installation is explicitly granted access to this private repository with Contents: read. Do not assume its current installation scope includes this repository. The App's numeric App ID is not necessarily its Client ID; use the Client ID shown in the App settings.

## Operational status

The workflow definition is committed through a reviewed PR, but it is **not operational** until the App is installed on the private repository and the two public-repository Actions settings above are configured. No solution code is currently present in the private repository's `solution/` directory, so no private evaluation can pass until an implementation file is committed there.

## Security model

- No secret is available to `pull_request`, `pull_request_target`, push, issue, or schedule events because this workflow has no such triggers.
- The owner/ref checks and full-SHA validation happen before token creation.
- The token is read-only and scoped to one repository.
- The token is not passed to Python or the solution process.
- The runner does not upload artifacts or publish raw logs.
- The private checkout and temporary logs are removed at job end; the hosted runner is also ephemeral.
- The private source is still present in runner memory/disk while tests execute. This is not a confidential-compute guarantee. Run only trusted owner-authored commits.
