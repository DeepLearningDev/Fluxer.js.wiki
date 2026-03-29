# Testing And Release

## Testing Model

Fluxer.JS is currently mock-first.

Primary tools:

- `MockTransport`
- `FluxerTestRuntime`
- fixture helpers

This gives the repo good local confidence, but it is still not the same thing as broad live contract testing against a real Fluxer instance.

The local matrix now also includes focused negative-path coverage for the REST message lifecycle:

- rate-limit metadata precedence
- invalid response handling for identity reads, channel reads, invite and guild reads, lifecycle operations, and pinned-message flows
- typed request-failure, HTTP-failure, and rate-limit diagnostics for hosted-critical write paths like `indicateTyping(...)`
- typed lifecycle diagnostics without widening the public API

It now also includes warning-level debug diagnostics for malformed non-message gateway dispatches, so bad channel, delete, member, invite, presence, typing, user, and voice payloads are easier to spot in client-level debugging.

## Release Gate

The single release gate is:

```bash
npm run release:check
```

That path currently includes:

- lint
- typecheck
- tests
- build
- built-example smoke test
- installed-package smoke test
- pack dry run

## Real Instance Confidence

The repo also exposes opt-in real-instance checks:

- `npm run dev:platform` for the first-live-bot path
- `npm run dev:hosted` for the official hosted-platform confidence path
- `npm run dev:contract` for the stronger self-hosted live contract harness

These are intentionally outside the default release gate because they depend on a live instance and real credentials.

## Beta Direction

Fluxer.JS moves toward beta through narrow, reviewable slices:

- tighten runtime confidence
- keep docs honest
- prove real consumer paths
- avoid broad unstable surface jumps

Reference:

- [Release Policy](https://github.com/DeepLearningDev/Fluxer.js/blob/main/docs/ReleasePolicy.md)
- [First Real Bot](First-Real-Bot)
- [Hosted Instance Confidence](Hosted-Instance-Confidence)
- [Live Contract Harness](Live-Contract-Harness)
- [Waits And Collectors](Waits-And-Collectors)

