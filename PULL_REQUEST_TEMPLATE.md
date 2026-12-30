## Summary

<!-- Briefly explain what changed and why. -->

## Related Issue

<!-- e.g., Fixes #12 or Closes #34 -->

## Environment

- **Blood version (`blood --version`):**
- **OS / target tested:**

## Capability & FFI Impact

- [ ] No new host capabilities (`caps`) added (or minimal required `caps` are explicitly declared)
- [ ] No new `allow_ffi` / `allow_callbacks` leaked into pure `caps: []` packages
- [ ] No `pub fn main()` added inside a library package
- [ ] No third-party runtime dependencies added

## Verification

- [ ] `blood check` passes
- [ ] `blood test` passes
- [ ] `blood lint` passes
- [ ] `blood test --engine vm` passes (if pure package)
- [ ] `wasm32` build verified (if applicable)
