# Error Handling

Volt tries to keep error behavior simple and visible.

## Default Fallback

If a handler or middleware returns an unhandled error, Volt sends:

- status: `500 Internal Server Error`
- body: `@errorName(err)` as plain text

This is the default fallback for unhandled application errors.

## Custom Error Mapping

If you want different behavior, catch and map errors in your own handlers or middleware.

```zig
fn handler(ctx: volt.Context) !volt.Response {
    doWork() catch |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    };

    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

## Extractor Errors

Extractor errors are surfaced through `result` for `Json`, `Query`, `TypedQuery`, and `WebSocket`.
The same behavior applies whether extractors are injected as handler parameters or called manually with `init(ctx)`.

Examples:

- `Json(T)` for invalid content type, missing body, read/parse failures, or allocation failures
- `Query("name")` for malformed percent-encoding or allocation failures
- `TypedQuery(T)` for malformed encoded query input or allocation failures
- `WebSocket` for upgrade-specific failures

## Recommendation

Use the default fallback during early development, then add explicit mapping where your API needs stable error responses.