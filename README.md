# Jolt physics

The optional native Jolt backend implements Zengy's backend-neutral physics contract. The package has its own build, SDK compatibility pin, C ABI integration and tests. The solver is independent of the core SDK. Consult the pinned implementation and capability tests for supported queries, bodies, shapes, contacts and constraints; the entire upstream Jolt API is not automatically exposed.

See [official package documentation](https://github.com/zengyengine/website/blob/main/content/docs/packages/official/physics-jolt.md) and [package usage](https://github.com/zengyengine/website/blob/main/content/docs/packages/using-packages.md).

## Published release and installation

[v0.1.0](https://github.com/zengyengine/physics-jolt/releases/tag/v0.1.0) is published for Zengy SDK v0.3.0; 0.2.0 targets SDK 0.4 (`engine = "^0.4.0"`) and is not yet published. From a compatible managed game, run:

```sh
zengy add physics-jolt
zengy run
```

The CLI resolves compatible package pins and generates runtime composition. The native library is compiled and selected by the managed composition. Custom unmanaged applications explicitly integrate the public package API. Use the [registry](https://github.com/zengyengine/registry) for compatible published versions. For development, inspect build.zig.zon and zengy.toml and run the package's standalone tests with the pinned Zig toolchain. Main may contain post-release changes; published tags remain immutable.
