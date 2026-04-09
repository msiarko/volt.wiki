## Requirements

- Zig nightly is required.
- Volt currently targets Zig `0.16.0-dev` and later development builds.

## Installation

Add Volt as a dependency:

```zig
const volt = b.dependency("volt", .{});
exe.root_module.addImport("volt", volt.module("volt"));
```

Or fetch it directly:

```sh
zig fetch --save "git+https://github.com/msiarko/volt#{branch or tag}"
```

## Minimal Server

```zig
const std = @import("std");
const volt = @import("volt");

const AppState = struct {
    message: []const u8,
};

const Server = volt.Server(AppState);

pub fn main(init: std.process.Init) !void {
    var server: Server = .init(init.gpa, init.io, .{
        .message = "Hello from Volt",
    });
    defer server.deinit();

    try server.router.get("/", &index);

    const address = try std.Io.net.IpAddress.parse("127.0.0.1", 8080);
    try server.listen(address, .{});
}

fn index(ctx: volt.Context, state: *AppState) !volt.Response {
    return .text(ctx.request_allocator, .ok, state.message, null);
}
```

## Stateless Servers

If your app has no shared state, use `volt.Server(void)`.

In that case, handlers do not need a state parameter at all:

```zig
fn index(ctx: volt.Context) !volt.Response {
    return .text(ctx.request_allocator, .ok, "Hello", null);
}
```

`*void` is intentionally not accepted for stateless handlers. With
`volt.Server(void)`, omit the state parameter completely.

## Running Tests

```sh
zig build test --summary all
```

## Extractor Usage Models

Volt supports two extractor styles:

- Handler parameters: `Json(T)`, `Query("name")`, `TypedQuery(T)`
  - These expose `value` and `err` fields.
- Manual extraction: `ExtractJson(T)`, `ExtractQuery("name")`, `ExtractTypedQuery(T)`
  - These are called with `fromContext(ctx)` inside handler code and return an error union.

Handler-parameter example:

```zig
fn createUser(ctx: volt.Context, body: volt.extract.Json(CreateUserRequest)) !volt.Response {
    if (body.err) |err| {
        return .text(ctx.request_allocator, .bad_request, @errorName(err), null);
    }

    const request = body.value orelse {
        return .text(ctx.request_allocator, .bad_request, "Missing JSON body", null);
    };

    defer body.deinit(ctx.request_allocator);
    _ = request;
    return .ok(ctx.request_allocator, null, null);
}
```

Manual extraction example:

```zig
fn createUserManual(ctx: volt.Context) !volt.Response {
    const body = volt.extract.ExtractJson(CreateUserRequest).fromContext(ctx) catch |err| {
        return .text(ctx.request_allocator, .bad_request, @errorName(err), null);
    };

    defer body.deinit(ctx.request_allocator);
    _ = body.value;
    return .ok(ctx.request_allocator, null, null);
}
```

## What To Learn Next

- [Routing](https://github.com/msiarko/volt/wiki/Routing) for handler registration and matching rules.
- [Extractors](https://github.com/msiarko/volt/wiki/Extractors) for request data access.
- [Middleware](https://github.com/msiarko/volt/wiki/Middleware) for cross-cutting behavior.