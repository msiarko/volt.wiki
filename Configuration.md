# Configuration

Volt currently exposes one build option.

## Available Option

- `shutdown_timeout_seconds` (`u32`, default `5`)

This controls how long Volt waits during graceful shutdown for active HTTP connection tasks before canceling the remaining work.

## Example

```zig
const volt = b.dependency("volt", .{
    .target = target,
    .optimize = optimize,
    .shutdown_timeout_seconds = 10,
});

exe.root_module.addImport("volt", volt.module("volt"));
```

## Notes

- This is configured through your `build.zig` dependency options.
- Additional public options can be documented here as the library grows.