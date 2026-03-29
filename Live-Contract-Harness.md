# Live Contract Harness

This is the stronger repeatable self-hosted or bot-gateway-capable live-instance confidence layer in the repo.

## What It Checks

- discovery succeeds
- gateway bootstrap succeeds
- the client can connect
- the current bot identity can be fetched
- the target channel can be fetched
- outbound typing succeeds
- outbound message send succeeds
- the same probe can be read back from recent channel history

## Run It

Set:

- `FLUXER_INSTANCE_URL`
- `FLUXER_TOKEN`
- `FLUXER_CONTRACT_CHANNEL_ID`

`FLUXER_CONTRACT_CHANNEL_ID` should be the channel ID, not the display name.

This path currently expects an instance that advertises both `gateway` and `gatewayBot`.

The harness also auto-loads:

- `.env.contract.local`
- `.env.contract`
- `.env.local`
- `.env`

Then run:

```bash
npm run dev:contract
```

If you are targeting the official hosted Fluxer platform, use [Hosted Instance Confidence](Hosted-Instance-Confidence) and `npm run dev:hosted` instead.

Optional:

- `FLUXER_KEEP_ALIVE=1` keeps the bot connected after the probe so you can send `!ping`
- `FLUXER_CONTRACT_REPORT_PATH` writes a JSON report artifact for the run

## Report Artifact

When `FLUXER_CONTRACT_REPORT_PATH` is set, the harness writes a JSON report that captures:

- step-by-step status
- current bot identity
- probe content
- confirmed message ID when the read-back succeeds
- typed failure metadata when the run fails

You can turn that JSON report into a markdown summary with:

```bash
npm run report:contract -- ./artifacts/live-contract-report.json ./artifacts/live-contract-report.md
```

## Why It Exists

The default release gate proves mock and fake-instance paths. This harness is the opt-in real-instance layer for checking live channel access and live read/write behavior.

## Position In The Confidence Ladder

1. mock bot path
2. first real bot path
3. hosted instance confidence
4. live contract harness

That is a better progression than pretending the framework already has broad always-on live contract coverage.
