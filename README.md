# rules_nodejs 6.6.0 Toolchain Resolution Bug

## Issue

When upgrading from `rules_nodejs` 6.5.2 to 6.6.0, toolchain resolution fails for targets that use platform transitions (multi-platform builds).

## Error

```
ERROR: While resolving toolchains for target //:hello-image-layer (58ed9b2): No matching toolchains found for types:
  @@rules_nodejs+//nodejs:toolchain_type
```

## Reproduction

This minimal reproduction demonstrates the issue:

```bash
bazel build //...
```

## Expected Behavior

With `rules_nodejs` 6.5.2, this build would succeed. The toolchains should be automatically registered and resolved for all platforms.

## Actual Behavior

With `rules_nodejs` 6.6.0, the build fails when `platform_transition_filegroup` transitions to a different platform (e.g., building for linux/aarch64 on macOS).

## Observations

- Individual targets build successfully (e.g., `bazel build //:hello-image-layer`)
- Builds fail when using `//...` which includes platform transitions
- The extension sets `register = False` in `nodejs_register_toolchains()`
- `bazel cquery 'kind("toolchain", registered_toolchains())'` shows NO nodejs toolchains registered
