# WebSocket Handling

Volt supports two approaches to WebSocket handling.

## Option 1: Automatic WebSocket Extractor

Use `volt.extract.WebSocket` when you want Volt to perform the upgrade handshake for you.

```zig
fn websocketHandler(
    ctx: volt.Context,
    state: *AppState,
    ws: volt.extract.WebSocket,
) !volt.Response {
    try ws.onConnected(handleConnection, .{ ctx, state });
    return ws.intoResponse();
}
```

Behavior:

- Choosing the extractor opts into Volt's automatic upgrade behavior.
- Upgrade validation and handshake happen as part of the extractor path.
- This is the convenience path.

You can also run the same extractor manually inside a handler body:

```zig
fn websocketHandlerManualExtractor(ctx: volt.Context, state: *AppState) !volt.Response {
    _ = state;

    const ws = try volt.extract.WebSocket.init(ctx); // 'ws' is a std.http.Server.WebSocket instance

    _ = ws;
}
```

## Option 2: Manual Control Through Context

If you need lower-level control over when or how the upgrade happens, use `ctx.request` directly instead of the extractor.

```zig
fn websocketHandlerManual(ctx: volt.Context, _: *AppState) !volt.Response {
    const req = ctx.request;
    _ = req;
    return volt.Response.text(ctx.request_allocator, .not_implemented, "manual upgrade flow", null);
}
```

Use this path when you want to:

- inspect upgrade headers manually
- decide upgrade timing yourself
- implement custom branching before upgrading
- avoid automatic extractor side effects

## Error Model

The automatic extractor can return these WebSocket-specific errors:

- `WebSocketKeyMissing`
- `NotWebSocketUpgrade`

If you want full ownership of error handling, use the manual path through `ctx.request`.

## Recommendation

- Use the extractor for the straightforward case.
- Use `ctx.request` when protocol control matters more than convenience.