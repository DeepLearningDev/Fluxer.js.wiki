# Transport And Runtime

## Transport Choices

- `MockTransport`: local development and deterministic tests
- `RestTransport`: HTTP-based bot operations
- `GatewayTransport`: realtime inbound events over WebSocket
- `PlatformTransport`: composed inbound gateway plus outbound REST path

## Recommended Path

1. Start with `MockTransport`.
2. Prove command behavior locally.
3. Move to `createFluxerPlatformTransport(...)` when real instance connectivity matters.
4. Use the first-live-bot path to verify a real `!ping`.
5. Use hosted instance confidence for the official hosted platform.
6. Use the live contract harness when you want a stronger repeatable self-hosted bot-runtime check.

## Runtime Notes

- gateway state changes are surfaced through `gatewayStateChange`
- session updates are surfaced through `gatewaySessionUpdate`
- transport and protocol failures surface typed errors
- reconnect and resume behavior exist, but the lifecycle contract is still partly inferred from Discord-compatible guidance

## Diagnostics

Key error families:

- `DiscoveryError`
- `PlatformBootstrapError`
- `GatewayTransportError`
- `GatewayProtocolError`
- `RestTransportError`
- `PayloadValidationError`

Reference docs:

- [Gateway Error Codes](https://github.com/DeepLearningDev/Fluxer.js/blob/main/docs/GatewayErrorCodes.md)
- [REST Error Codes](https://github.com/DeepLearningDev/Fluxer.js/blob/main/docs/RestErrorCodes.md)
- [First Real Bot](First-Real-Bot)
- [Hosted Instance Confidence](Hosted-Instance-Confidence)
- [Live Contract Harness](Live-Contract-Harness)

