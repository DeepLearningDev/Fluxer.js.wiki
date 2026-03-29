# First Real Bot

This is the shortest honest path from a working mock bot to a real Fluxer bot.

## Goal

Check these in order:

1. the instance can be discovered
2. the gateway/bootstrap path works
3. the bot can stay connected
4. the bot can reply to a real `!ping`

## Recommended Path

1. Start with `MockTransport`.
2. Move to `npm run dev:platform`.
3. Set `FLUXER_KEEP_ALIVE=1`.
4. Send `!ping` in a real text channel.
5. Confirm the bot replies with `pong`.

Optional:

- set `FLUXER_BOOTSTRAP_CHANNEL_ID` to the target channel ID so the script sends one startup message after connect

## What The Repo Already Gives You

The real bootstrap example already:

- creates a real `FluxerBot`
- registers a `!ping` command
- connects through `createFluxerPlatformTransport(...)`
- fetches the current bot identity
- can stay connected for a real reply check

## Failure Shape

Common typed failures:

- `PLATFORM_DISCOVERY_FAILED`
- `PLATFORM_GATEWAY_INFO_FAILED`
- `INSTANCE_CAPABILITY_UNSUPPORTED`
- `REST_HTTP_ERROR`
- `REST_REQUEST_FAILED`
- `GATEWAY_RECONNECT_EXHAUSTED`

## What This Does Not Prove

This is a first-live-bot path, not a broad live contract matrix.

For a stronger repeatable real-instance check, use [Live Contract Harness](Live-Contract-Harness).
