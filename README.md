# clearship-demo

Live demo of the [Clearship](https://github.com/pyaichatbot/clearship) release gate: one blocked PR, one passing PR.

`Clearship Gate` checks `examples/merchant-onboarding/candidate-fixture.json` against
`examples/merchant-onboarding/agent-release.toml` on every pull request. `Publish Clearship decision`
posts the result as a PR comment. `main` requires the `clearship-gate` check.

## Clearship v0.6 live test

`v06/` holds a schema v2 policy and fixtures for the v0.4–v0.6 checks:
moving-bar guard, held-out suite from the base branch, shadow stage,
production share, budgets, human baseline, and promotion by digest.
`Clearship v0.6 Gate` runs on `pull_request_target`, so the gate itself comes
from the protected base branch. `Clearship v0.6 Promote` verifies
`v06/release/release-manifest.json` before a demo deploy.

Demo limits: the PR supplies `v06/evidence.json`, and the held-out job stamps
a stored result instead of running a hidden suite. A real setup produces both
in trusted jobs from base-branch code, so the PR author cannot write them.
