# Extractors

Extractors let handlers receive typed request data directly in the function signature.

## Two Styles

Volt supports both styles:

1. Automatic injection in the handler signature.
2. Manual extraction from `Context` for more explicit control.

## Automatic Injection

```zig
fn createUser(
    ctx: volt.Context,
    body: volt.extract.Json(CreateUserRequest),
) !volt.Response {
    if (body.err) |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    }

    const request = body.value orelse {
        return volt.Response.text(ctx.request_allocator, .bad_request, "Missing JSON body", null);
    };

    defer body.deinit(ctx.request_allocator);
    _ = request;
    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

## Manual Extraction

```zig
fn createUserManual(ctx: volt.Context) !volt.Response {
    const body = volt.extract.ExtractJson(CreateUserRequest).fromContext(ctx) catch |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    };

    const request = body.value;
    defer body.deinit(ctx.request_allocator);
    _ = request;
    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

Manual extraction is useful when you want:

- explicit branching before extraction
- custom error mapping
- clearer extraction order
- lower-level request handling alongside extractor usage

## Available Extractors

- `Json(T)` for JSON request bodies in handler parameters (`value` + `err` fields)
- `Query("name")` for a single query parameter in handler parameters (`value` + `err` fields)
- `TypedQuery(T)` for multiple query parameters mapped to a struct in handler parameters (`value` + `err` fields)
- `Header("name")` for a single header value
- `RouteParam("name")` for matched path parameters
- `WebSocket` for automatic upgrade handling

Manual extraction variants:

- `ExtractJson(T)` with `fromContext(ctx)`
- `ExtractQuery("name")` with `fromContext(ctx)`
- `ExtractTypedQuery(T)` with `fromContext(ctx)`

## Ownership and Cleanup

- `Json(T)` and `ExtractJson(T)` are owning extractors.
- `TypedQuery(T)` and `ExtractTypedQuery(T)` are owning extractors.
- Each extraction call creates an independent allocation (no extractor-level caching).
- `Query("name")` and `ExtractQuery("name")` are conditionally owning: when the matched value contains percent-encoded sequences or `+`, a decoded copy is allocated with `ctx.request_allocator` and `deinit(ctx.request_allocator)` should be called. When the raw value needs no decoding the slice borrows directly from the request target with no allocation. The `_owns_value` field indicates which case applied.
- With Volt's default request arena, skipping `deinit(ctx.request_allocator)` is still memory-safe because request memory is reclaimed at request end.
- Calling `deinit(ctx.request_allocator)` is still recommended as the explicit cleanup contract and for compatibility with non-arena request allocators.
- `Header` and `RouteParam` are non-owning views over request data.

## Query Behavior

- `Query` and `TypedQuery` apply single-pass URL decoding: `%XX` escapes are decoded and `+` is treated as a space. Double-encoded values are decoded once.
- Malformed percent-encoding (e.g. a truncated `%2` sequence) is surfaced as an error, not silently dropped.
- Handler-parameter `Query("name")` has:
    - `value: ?[]const u8`
    - `err: ?QueryError`
- Manual `ExtractQuery("name")` returns `QueryError!ExtractQuery("name")` and has non-optional `value`.
- Call `deinit(allocator)` after use; it is a no-op when `_owns_value` is false.

## Choosing Automatic vs Manual

Use automatic extraction for the common case where the handler should start with already-resolved request data.

Use manual extraction from `Context` when you need more control or want to mix extraction with lower-level request logic.