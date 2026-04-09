# Examples

This page collects common usage patterns.

## Simple Text Route

```zig
fn index(ctx: volt.Context) !volt.Response {
    return volt.Response.text(ctx.request_allocator, .ok, "Hello", null);
}
```

## JSON Request Body

```zig
const EchoRequest = struct {
    message: []const u8,
};

fn echo(ctx: volt.Context, body: volt.extract.Json(EchoRequest)) !volt.Response {
    if (body.err) |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    }

    const request = body.value orelse {
        return volt.Response.text(ctx.request_allocator, .bad_request, "Missing JSON body", null);
    };

    defer body.deinit(ctx.request_allocator);
    return volt.Response.text(ctx.request_allocator, .ok, request.message, null);
}
```

## Query Extraction

```zig
fn find(ctx: volt.Context, q: volt.extract.Query("q")) !volt.Response {
    defer q.deinit(ctx.request_allocator);

    if (q.err) |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    }

    const value = q.value orelse "missing";
    return volt.Response.text(ctx.request_allocator, .ok, value, null);
}
```

## Typed Query Extraction

```zig
const Filters = struct {
    name: ?[]const u8,
    role: ?[]const u8,
};

fn list(ctx: volt.Context, filters_query: volt.extract.TypedQuery(Filters)) !volt.Response {
    var filters = filters_query;
    defer filters.deinit(ctx.request_allocator);

    if (filters.err) |err| {
        return volt.Response.text(ctx.request_allocator, .bad_request, @errorName(err), null);
    }

    _ = filters.value;
    return volt.Response.ok(ctx.request_allocator, null, null);
}
```

## Route Parameter

```zig
fn show(ctx: volt.Context, id: volt.extract.RouteParam("id")) !volt.Response {
    const value = id.value orelse "missing";
    return volt.Response.text(ctx.request_allocator, .ok, value, null);
}
```

## Middleware Registration

```zig
try server.router.use(volt.middleware.ConsoleLogger);
```

## WebSocket

```zig
fn websocketHandler(ctx: volt.Context, ws: volt.extract.WebSocket) !volt.Response {
    try ws.onConnected(handleConnection, .{});
    return volt.webSocketResponse(ws);
}
```