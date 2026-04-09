# Routing

Volt uses an explicit router API with one registration call per HTTP method.

## Registering Routes

```zig
try server.router.get("/users", &getUsers);
try server.router.post("/users", &createUser);
try server.router.put("/users/:id", &updateUser);
try server.router.delete("/users/:id", &deleteUser);
```

Handler signatures depend on your server state type:

- `Server(AppState)`: include `state: *AppState` when needed.
- `Server(void)`: omit state from the handler signature.
- `*void` state parameters are rejected for `Server(void)` handlers.

## Matching Rules

- Exact routes are checked before parametric routes.
- Parametric routes use `:name` segments.
- Parametric routes with more literal segments take precedence over more generic ones.
- Duplicate parameter names in the same route pattern are rejected at registration time.
- If an exact path matches but does not support the requested method, Volt continues scanning matching parametric routes for a handler that supports the method.
- Volt returns `405 Method Not Allowed` only when at least one route pattern matches the path and none support the requested method.
- `405` responses include an `Allow` header listing supported methods across matching route patterns.

## Route Parameters

Route parameters are selected from the matched route pattern and request target.

```zig
fn getUser(
    ctx: volt.Context,
    user_id: volt.extract.RouteParam("id"),
) !volt.Response {
    const id = user_id.value orelse {
        return volt.Response.text(ctx.request_allocator, .bad_request, "Missing route parameter: id", null);
    };

    return volt.Response.text(ctx.request_allocator, .ok, id, null);
}
```

## Path Segment Validation

- RouteParam validates captured segments as URI-encoded path segments.
- Raw whitespace and malformed percent escapes are rejected.
- Valid encoded path values are kept as-is, for example `hello%20world`.

## Manual Control

If you need lower-level routing or raw request access in a handler, use `ctx.request` directly and handle the target yourself.