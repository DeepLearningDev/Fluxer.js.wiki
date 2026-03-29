# Live Contract Harness

This is the narrowest repeatable live-instance confidence layer in the repo.

## What It Proves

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

Then run:

```bash
npm run dev:contract
```

Optional:

- `FLUXER_KEEP_ALIVE=1` keeps the bot connected after the probe so you can send `!ping`

## Why It Exists

The default release gate proves mock and fake-instance paths. This harness is the opt-in real-instance layer for checking live channel access and live read/write behavior.

## Position In The Confidence Ladder

1. mock bot path
2. first real bot path
3. live contract harness

That is a better progression than pretending the framework already has broad always-on live contract coverage.
