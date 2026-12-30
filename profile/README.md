# bloodworksdev

Open-source developer tools and libraries for the [Blood](https://github.com/anomalyco/blood) programming language (by Anomaly / Kit Langton), licensed under MIT.

> **Pre-alpha notice:** Blood is currently in `0.x` pre-alpha (`v0.0.28` baseline) with frequent breaking changes before `1.0`. Every `bloodworksdev` repository pins its tested Blood toolchain version and documents compatibility in its README.

## Focus Areas

- **Windows Developer Experience:** Toolchain pinning, verified upgrades, environment diagnostics, and safe OS-native Windows bindings.
- **Next-Gen Community UI Foundation:** A pure-Blood, zero-friction UI architecture targeting Desktop (Windows, macOS, Linux) and WebAssembly, designed for future Terminal (TUI) and Mobile continuity.
- **Focused Pure-Blood Utilities:** Small, high-signal packages filling verified gaps outside Blood's built-in catalog.

## Engineering Standards

- **Explicit capabilities:** Pure libraries declare `caps: []` and contain zero FFI or `pub fn main()`.
- **Isolated FFI boundaries:** OS integrations live in dedicated adapter packages with thin, auditable native shims and pure `.Fake` test layers.
- **Zero third-party runtime bloat:** Built strictly on Blood `std`, official `source: .Blood` packages, and OS-native system APIs.
- **Verified across platforms:** Automated CI runs `blood check`, `blood test`, and `blood lint` across Linux, macOS, Windows, and WebAssembly where applicable.

## Community & Policies

- [Public Roadmap (GitHub Project)](https://github.com/orgs/bloodworksdev/projects/1)
- [Contributing Guide](https://github.com/bloodworksdev/.github/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/bloodworksdev/.github/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/bloodworksdev/.github/blob/main/CODE_OF_CONDUCT.md)
- [License (MIT)](https://github.com/bloodworksdev/.github/blob/main/LICENSE)
