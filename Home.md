Volt is a type-safe web library for Zig focused on explicit behavior, predictable request handling, and giving application code a clear escape hatch when lower-level control is needed.

> **Important**: Volt is **not** designed to be the fastest or most efficient HTTP library. It is built on top of Zig's standard `std.http` module and prioritizes **developer ergonomics over raw performance**. The primary goal is to enable **quick prototyping of REST APIs** with a flexible, type-safe interface. **Do not use Volt in production** — it is intended for development and prototyping purposes only.

## Start Here

- [Getting Started](https://github.com/msiarko/volt/wiki/Getting-Started)
- [Routing](https://github.com/msiarko/volt/wiki/Routing)
- [Extractors](https://github.com/msiarko/volt/wiki/Extractors)
- [Middleware](https://github.com/msiarko/volt/wiki/Middleware)
- [WebSocket Handling](https://github.com/msiarko/volt/wiki/WebSocket-Handling)
- [Memory Model](https://github.com/msiarko/volt/wiki/Memory-Model)
- [Error Handling](https://github.com/msiarko/volt/wiki/Error-Handling)
- [Configuration](https://github.com/msiarko/volt/wiki/Configuration)
- [Examples](https://github.com/msiarko/volt/wiki/Examples)
- [Design Notes](https://github.com/msiarko/volt/wiki/Design-Notes)

## Core Ideas

- Automatic extraction should reduce boilerplate, not remove control.
- Handlers can choose automatic parameter injection (`Json`, `Query`, `TypedQuery`, etc.) or manual extraction from `Context` (`ExtractJson`, `ExtractQuery`, `ExtractTypedQuery`).
- Middleware is request-scoped and explicit about continuation through `next.run()`.
- For lower-level protocol handling, handlers can use `ctx.request` directly.

## Extractor Modes

- Handler-parameter extractors expose `value` and `err` fields.
- Manual `Extract*` variants return error unions from `fromContext(ctx)` and expose non-optional extracted values.
- `Header` and `RouteParam` are also available as aliases: `ExtractHeader` and `ExtractRouteParam`.

## Suggested Reading Order

1. [Getting Started](https://github.com/msiarko/volt/wiki/Getting-Started)
2. [Routing](https://github.com/msiarko/volt/wiki/Routing)
3. [Extractors](https://github.com/msiarko/volt/wiki/Extractors)
4. [Middleware](https://github.com/msiarko/volt/wiki/Middleware)
5. [WebSocket Handling](https://github.com/msiarko/volt/wiki/WebSocket-Handling)

## Notes

- The main [README](https://github.com/msiarko/volt#readme) stays focused on overview and quick start.
- This wiki expands on usage patterns, tradeoffs, and behavior details.