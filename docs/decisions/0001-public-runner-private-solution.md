# ADR 0001: Public GitHub Actions runner with private solution inputs

- Status: Accepted architecture; implementation pending security validation
- Date: 2026-12-14
- Decision owners: Repository owner

## Context

The owner has no local execution environment and cannot run CI in the private solution repository under the current GitHub plan/limits. The public fork can run GitHub Actions, but Anthropic's exercise explicitly says solutions must not be published or redistributed.

A design that puts the solution in the public fork violates the publication constraint. A design that runs CI only in the private repository is not executable under the owner's constraints.

## Decision

Use the public fork as a manually operated execution host, while storing all solution changes in a separate private repository. A controlled workflow in the public fork retrieves a specific immutable private commit using a short-lived, read-only credential, applies it only inside the ephemeral runner, executes the unchanged official tests, and emits only a reviewed, non-reconstructive summary.

The private repository does not run CI. The public repository does not receive solution commits or patches.

## Required controls

1. Manual dispatch only, from the trusted default-branch workflow.
2. No pull-request or issue-triggered workflow may access the private-repository credential.
3. Resolve the private solution input to a full commit SHA; do not execute a moving branch name.
4. Prefer a GitHub App installation token limited to Contents: read on the private solution repository. A fine-grained read-only token scoped to that one repository is a fallback.
5. Set public-repository workflow permissions to read-only.
6. Disable checkout credential persistence and avoid passing credentials to the test process.
7. Do not print or upload patches, source, raw test logs, traces, debug dumps, workspace archives, or caches.
8. Publish only result fields that have passed a disclosure review.
9. Execute only trusted owner-authored private commits. The runner is temporary but is not a confidential enclave.
10. A real end-to-end run and review of the workflow's logs/artifacts are required before calling the design operational.

## Consequences

### Positive

- No local environment is required.
- The private repository does not need CI.
- Solution source remains out of the public Git history.
- The public fork can provide a reproducible runner and an auditable Actions run.
- Official tests remain the correctness authority.

### Trade-offs and risks

- Private code is temporarily present on a GitHub-hosted runner. This is controlled execution, not zero exposure.
- A credential is required in the public repository's Actions secrets.
- The workflow requires careful trigger, token, log, artifact, and cache design.
- Publicly publishing a score may itself disclose information about the solution; summaries require review.
- This architecture does not make the public fork a private repository and does not change Anthropic's publication restriction.

## Rejected alternatives

- **Put solution code in the public fork:** rejected because it publishes/redistributes the solution.
- **Run CI in the private repository:** rejected because the owner cannot run private-repository CI under the current account constraints.
- **Ask the owner to run locally:** rejected because no local execution environment is available.
- **Use a public third-party runner/service:** rejected because it adds another trust boundary and is unnecessary for the initial design.
- **Apply the full Bootstrap template:** rejected as unrelated overhead for a third-party exercise fork; see `docs/architecture.md`.

## Implementation gate

This ADR records the target architecture, not a completed implementation. Before enabling the workflow, confirm the private repository name, the selected GitHub App or fine-grained token, and the intended public result fields. Then implement the workflow in a separate PR and verify that no solution-bearing data appears in Actions logs, artifacts, caches, or repository history.
