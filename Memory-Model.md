# Memory Model

Volt separates short-lived request memory from longer-lived application memory.

## Request Allocator

Use `ctx.request_allocator` for:

- parsing work
- temporary strings
- response construction
- extractor-owned request data

Memory from the request allocator is released automatically when the request ends.

## Application State Allocator

For data that must survive beyond a single request, include an allocator in your
application state struct and use that allocator for persistent allocations.

Use a state-owned allocator for:

- state that must outlive the request
- caches kept in application state
- long-lived configuration copies

Memory allocated this way must be freed manually by your state deinit logic,
typically when the server stops.

```zig
const AppState = struct {
	allocator: std.mem.Allocator,
	cache: std.StringHashMap([]const u8),

	pub fn init(allocator: std.mem.Allocator) AppState {
		return .{
			.allocator = allocator,
			.cache = std.StringHashMap([]const u8).init(allocator),
		};
	}

	pub fn deinit(self: *AppState) void {
		self.cache.deinit();
	}
};
```

## Extractor Ownership

- `Json(T)` allocations are request-scoped and independent per extraction.
- `TypedQuery(T)` allocates the result struct and decoded values as needed, independently per extraction.
- `Query("name")` is conditionally owning: decoded values allocate with `ctx.request_allocator`, while undecoded values are borrowed slices from the request target.
- `Header` and `RouteParam` are non-owning views over request data.
- Extractors can be used either as handler parameters or manually via `init(ctx)`; memory behavior is the same either way.

## Practical Rule

Default to `ctx.request_allocator` in handlers. If data must survive past the
current request, allocate through an allocator stored in application state.