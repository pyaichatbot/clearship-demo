# clearship-demo

Live demo of the [Clearship](https://github.com/pyaichatbot/clearship) release gate: one blocked PR, one passing PR.

`Clearship Gate` checks `examples/merchant-onboarding/candidate-fixture.json` against
`examples/merchant-onboarding/agent-release.toml` on every pull request. `Publish Clearship decision`
posts the result as a PR comment. `main` requires the `clearship-gate` check.

The blocked demo PR fails the missing-identity-document critical case.
