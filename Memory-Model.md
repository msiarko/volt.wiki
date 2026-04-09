# Memory Model

Volt separates short-lived request memory from longer-lived application memory.

## Request Allocator

Use `ctx.request_allocator` for:

- parsing work
- temporary strings
- response construction
- extractor-owned request data

Memory from the request allocator is released automatically when the request ends.

## Server Allocator

Use `ctx.server_allocator` for:

- state that must outlive the request
- caches kept in application state
- long-lived configuration copies

Memory from the server allocator must be freed manually by application code.

## Extractor Ownership

- `Json(T)` and `ExtractJson(T)` are owning extractors with independent allocations per extraction.
- `TypedQuery(T)` and `ExtractTypedQuery(T)` are owning extractors with independent allocations per extraction.
- `Query("name")` and `ExtractQuery("name")` are conditionally owning: the `_owns_value` field indicates whether a decoded copy was allocated. Call `deinit(ctx.request_allocator)` after use; it is a no-op when no allocation occurred.
- Under Volt's default request arena, omitting `deinit(ctx.request_allocator)` remains memory-safe because request memory is reclaimed at request end.
- Calling `deinit(ctx.request_allocator)` is still recommended for explicit lifecycle management and compatibility with non-arena request allocators.
- `Header` and `RouteParam` are non-owning views over request data.
- Always follow the extractor-specific cleanup contract.

## Practical Rule

Default to `ctx.request_allocator` unless the data must survive past the current request.