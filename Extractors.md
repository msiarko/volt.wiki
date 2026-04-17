# Extractors

Extractors let handlers work with typed request data either in function signatures or inside handler bodies.

## Two Styles

Volt supports both styles with the same extractor types:

1. Automatic injection in the handler signature.
2. Manual extraction from `Context` via `init(ctx)` for more explicit control.

## Automatic Injection

```zig
fn createUser(
    ctx: volt.Context,
    body: volt.extract.Json(CreateUserRequest),
) !volt.Response {
    const request = body.result catch |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    };

    _ = request;
    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

## Manual Extraction

```zig
fn createUserManual(ctx: volt.Context) !volt.Response {
    const body = try volt.extract.Json(CreateUserRequest).init(ctx);
    _ = body;
    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

Manual extraction is useful when you want:

- explicit branching before extraction
- custom error mapping
- clearer extraction order
- lower-level request handling alongside extractor usage

## Available Extractors

- `Json(T)` for JSON request bodies (`result: JsonError!T`)
- `Query("name")` for a single query parameter (`result: QueryError!?[]const u8`)
- `TypedQuery(T)` for multiple query parameters mapped to a struct (`result: QueryError!?*T`)
- `Header("name")` for a single header value
- `RouteParam("name")` for matched path parameters
- `WebSocket` for upgrade handling (`result: WebSocketError!std.http.Server.WebSocket`)

## Ownership and Cleanup

- `Json(T)` allocates parsed JSON data in the request allocator.
- `TypedQuery(T)` allocates the typed struct and decoded field values when needed.
- Each extraction call creates an independent allocation (no extractor-level caching).
- `Query("name")` is conditionally owning: when the matched value contains percent-encoded sequences or `+`, a decoded copy is allocated with `ctx.request_allocator`; otherwise the slice is borrowed from the request target.
- `Header` and `RouteParam` are non-owning views over request data.

## Query Behavior

- `Query` and `TypedQuery` apply single-pass URL decoding: `%XX` escapes are decoded and `+` is treated as a space. Double-encoded values are decoded once.
- Malformed percent-encoding (e.g. a truncated `%2` sequence) is surfaced as an error, not silently dropped.
- `Query("name")` always exposes `result: QueryError!?[]const u8` in both usage styles.

## Choosing Automatic vs Manual

Use automatic extraction for the common case where the handler should start with already-resolved request data.

Use manual extraction with `init(ctx)` when you need more control or want to mix extraction with lower-level request logic.