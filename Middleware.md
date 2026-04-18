# Middleware (Removed)

Volt no longer includes a middleware system.

## Why this page exists

Older examples and links referenced middleware APIs such as `router.use(...)` and `volt.middleware.Next`.
Those APIs were removed.

## Recommended alternatives

- Keep cross-cutting logic in reusable helper functions called from handlers.
- Use explicit wrapper functions around handler code for shared behavior (logging, timing, auth checks, error mapping).
- Store long-lived services in application state and pass state to handlers.
- Continue to use `ctx.request_allocator` for request-lifetime allocations.

## Related docs

- [Getting Started](https://github.com/msiarko/volt/wiki/Getting-Started)
- [Error Handling](https://github.com/msiarko/volt/wiki/Error-Handling)
- [Design Notes](https://github.com/msiarko/volt/wiki/Design-Notes)