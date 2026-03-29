# Hosted Instance Confidence

This is the honest hosted-platform confidence path in Fluxer.JS.

Use it when you are targeting the official hosted Fluxer platform and want a real read/write check on an instance that does not advertise `gatewayBot`.

## What It Checks

- discovery succeeds
- a hosted gateway session can be started from the discovery gateway URL
- the hosted gateway session actually delivers the live probe back as an inbound dispatch
- the current bot identity can be fetched
- the same bot identity can be fetched again through `fetchUser(...)`
- the target channel can be fetched
- outbound typing succeeds
- outbound message send succeeds
- the same probe can be read back from recent channel history
- the confirmed probe can be fetched directly by message ID
- the confirmed probe can be edited and re-fetched with the edited content intact
- the edited probe can be deleted and confirmed absent through a typed 404 fetch failure
- the deleted probe is also confirmed absent from recent channel history

This is intentionally narrower than the live contract harness because it does not prove the stronger bot-gateway bootstrap path or bot-runtime command handling.

## Run It

Set:

- `FLUXER_INSTANCE_URL=https://api.fluxer.app`
- `FLUXER_TOKEN`
- `FLUXER_CONTRACT_CHANNEL_ID`

`FLUXER_CONTRACT_CHANNEL_ID` should be the channel ID, not the display name.

Optional:

- `FLUXER_HOSTED_LIST_LIMIT`
- `FLUXER_HOSTED_TIMEOUT_MS`
- `FLUXER_HOSTED_MESSAGE_PREFIX`
- `FLUXER_HOSTED_REPORT_PATH`

The hosted path also auto-loads:

- `.env.contract.local`
- `.env.contract`
- `.env.local`
- `.env`

Then run:

```bash
npm run dev:hosted
```

## Report Artifact

When `FLUXER_HOSTED_REPORT_PATH` is set, the hosted path writes a JSON report with:

- step-by-step status
- instance capability snapshot
- inbound hosted gateway confirmation for the live probe
- current bot identity plus direct `fetchUser(...)` confirmation
- probe content
- confirmed message ID when the read-back succeeds
- direct fetch confirmation for the same probe
- edited-message confirmation for the same probe
- delete confirmation for the same probe
- deleted-history absence confirmation for the same probe
- typed failure metadata when the run fails

You can turn that JSON report into markdown with:

```bash
npm run report:hosted -- ./artifacts/hosted-confidence-report.json ./artifacts/hosted-confidence-report.md
```

## Position In The Confidence Ladder

1. mock bot path
2. first real bot path
3. hosted instance confidence
4. self-hosted live contract harness
