# Jolt physics

The optional native Jolt backend implements Zengy's backend-neutral physics contract. The package has its own build, SDK compatibility pin, C ABI integration and tests. The solver is independent of the core SDK. Consult the pinned implementation and capability tests for supported queries, bodies, shapes, contacts and constraints; the entire upstream Jolt API is not automatically exposed.

See [official package documentation](https://github.com/zengyengine/website/blob/main/content/docs/packages/official/physics-jolt.md) and [package usage](https://github.com/zengyengine/website/blob/main/content/docs/packages/using-packages.md).

## Zig Build integration

For a consumer-owned SDK build, pass `.@"source-only" = true` in the package dependency options before composing the module with your selected SDK. This prevents a second SDK resolution; standalone package tests use the default build mode.

Physics Jolt is an optional native provider. Add its versioned package as a Zig dependency only when your project selects it, then compose it explicitly from your own `build.zig` with the project's shared SDK and Character modules. The package build produces the provider library and its `module()` descriptor; your project decides when to compile, ship and register that library. No CLI, registry lookup or implicit download is required at runtime.

The package's `build.zig.zon` pins Jolt, Zengy and Character. Run `zig build test` with Zig 0.17.1 to validate the provider and its C ABI integration. Physics Jolt 0.2.0 targets SDK 0.5.0. Consult the [provider documentation](https://github.com/zengyengine/website/blob/main/content/docs/packages/official/physics-jolt.md) for its supported capabilities and distribution requirements.
