# Volt Wiki

Volt is a type-safe web library for Zig focused on explicit behavior, predictable request handling, and giving application code a clear escape hatch when lower-level control is needed.

## Start Here

- [Getting Started](Getting-Started.md)
- [Routing](Routing.md)
- [Extractors](Extractors.md)
- [Middleware](Middleware.md)
- [WebSocket Handling](WebSocket-Handling.md)
- [Memory Model](Memory-Model.md)
- [Error Handling](Error-Handling.md)
- [Configuration](Configuration.md)
- [Examples](Examples.md)
- [Design Notes](Design-Notes.md)

## Core Ideas

- Automatic extraction should reduce boilerplate, not remove control.
- Handlers can choose automatic parameter injection or manual extraction from `Context`.
- Middleware is request-scoped and explicit about continuation through `next.run()`.
- For lower-level protocol handling, handlers can use `ctx.request` directly.

## Suggested Reading Order

1. [Getting Started](Getting-Started.md)
2. [Routing](Routing.md)
3. [Extractors](Extractors.md)
4. [Middleware](Middleware.md)
5. [WebSocket Handling](WebSocket-Handling.md)

## Notes

- The main [README](../../README.md) stays focused on overview and quick start.
- This wiki expands on usage patterns, tradeoffs, and behavior details.