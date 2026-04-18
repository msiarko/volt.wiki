# Design Notes

This page captures the main design choices behind Volt.

## Explicitness Over Magic

Volt uses automatic extraction, but it should not trap applications in a single style. The library intentionally keeps `Context` and `ctx.request` available so handlers can drop down to more explicit request handling when needed.

## Automatic and Manual Paths

Most request handling can stay concise with automatic injection. When a handler needs custom branching, lower-level protocol handling, or custom error mapping, the same request data can be handled manually from `Context`.

## Cross-Cutting Logic Is Explicit

Volt keeps request flow explicit in handlers instead of a middleware chain. Shared behavior like logging, timing, auth checks, and error mapping should be modeled as reusable functions or wrapper patterns called from handlers.

## Route Matching Is Deterministic

Exact routes beat parametric routes, and more specific parametric routes beat more generic ones. This keeps overlap behavior stable and easy to reason about.

## WebSocket Tradeoff

The `WebSocket` extractor is the convenience path. It performs the upgrade for the user. That is intentionally balanced by the option to bypass the extractor and use `ctx.request` directly when control matters more than convenience.

## Error Fallbacks

Volt keeps one default fallback for unhandled errors: `500` with the error name as text. This keeps the failure mode visible while still allowing applications to replace it with their own mapping logic.