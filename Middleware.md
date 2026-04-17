# Middleware

Volt middleware is request-scoped and explicit.

## Model

- Middleware is registered by type, not instance.
- A fresh middleware instance is created for each request.
- Middleware decides whether to continue by calling `next.run()`.
- Returning a response without calling `next.run()` short-circuits the chain.

## Middleware Contract

```zig
const MyMiddleware = struct {
    pub fn init(ctx: *volt.Context) !@This() {
        _ = ctx;
        return .{};
    }

    pub fn handle(
        self: *const @This(),
        next: *const volt.middleware.Next,
    ) !volt.Response {
        _ = self;
        return next.run();
    }

    pub fn deinit(self: *@This(), allocator: std.mem.Allocator) void {
        _ = allocator;
        _ = self;
    }
};
```

`deinit` is optional. When present, Volt calls it before destroying the per-request middleware instance.

## Registration

```zig
try server.router.use(MyMiddleware);
```

## Allocator Choice

Inside `init(ctx)`, middleware can choose what to keep:

- `ctx.request_allocator` for request-lifetime data
- `ctx.io` for request/connection async I/O

For long-lived middleware/application data, keep an allocator inside your app
state and allocate through state instead of context.

## Example

See the built-in example implementation in [src/middlewares/console_logger.zig](https://github.com/msiarko/volt/search?q=src%2Fmiddlewares%2Fconsole_logger.zig&type=code).