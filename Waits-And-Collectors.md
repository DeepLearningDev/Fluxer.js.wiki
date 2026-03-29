# Waits And Collectors

Fluxer.JS exposes three narrow conversation primitives:

- `client.waitFor(...)`
- `client.waitForMessage(...)`
- `client.createMessageCollector(...)`

Use the smallest one that fits the flow.

## Single Event

Use `waitFor(...)` when you already know the event name and only need one match.

```ts
const typing = await client.waitFor("typingStart", {
  timeoutMs: 5_000,
  filter: (event) => event.channelId === "general"
});
```

Behavior:

- resolves on the first matching event
- rejects with `WAIT_FOR_TIMEOUT` on timeout
- rejects with `WAIT_FOR_ABORTED` on abort

## Single Reply

Use `waitForMessage(...)` or `awaitReply(...)` for one inbound reply.

```ts
const reply = await awaitReply({
  timeoutMs: 10_000,
  filter: (message) => message.content.toLowerCase() === "yes"
});
```

Important defaults:

- `awaitReply(...)` defaults to the invoking author and channel
- bot messages are ignored unless `includeBots: true`
- waits observe new inbound events, not old channel history

## Multiple Replies

Use a message collector when several messages matter.

```ts
const collector = client.createMessageCollector({
  channelId: "general",
  max: 3,
  idleMs: 15_000
});

const result = await collector.wait();
console.log(result.reason, result.collected.length);
```

Collector stop reasons:

- `manual`
- `limit`
- `timeout`
- `idle`
- `abort`

## Abort Pattern

Use `AbortController` when the surrounding flow owns cancellation.

```ts
const controller = new AbortController();

const waitPromise = client.waitForMessage({
  channelId: "general",
  timeoutMs: 30_000,
  signal: controller.signal
});

setTimeout(() => controller.abort(), 5_000);

await waitPromise;
```

This keeps reply-driven flows explicit and predictable instead of leaving abandoned waits behind.
