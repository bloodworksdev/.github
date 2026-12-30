<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bloodworksdev/.github/main/profile/assets/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bloodworksdev/.github/main/profile/assets/logo-light.png">
    <img alt="bloodworksdev" src="https://raw.githubusercontent.com/bloodworksdev/.github/main/profile/assets/logo-dark.png" width="420">
  </picture>
</p>

Open-source developer tools, OS-native bindings, and UI foundations for the [Blood](https://github.com/anomalyco/blood) programming language (by Anomaly / Kit Langton), licensed under MIT.

> **Pre-alpha compatibility:** Blood is in `0.x` pre-alpha (current baseline: **`v0.0.28`**). Every repository pins its verified Blood toolchain version and documents compatibility in its README.

## Repositories & Shipped Features

| Repository | Latest | Blood | What It Ships Today |
|---|---|---|---|
| **[bloodwin](https://github.com/bloodworksdev/bloodwin)** | [`v0.2.0`](https://github.com/bloodworksdev/bloodwin/releases/tag/v0.2.0) | `0.0.28` | Cross-platform (Windows-first) toolchain manager, SHA-256 verified updater, `doctor`, and `rewrite` migration assistant (`to-*.blood`), plus standalone reusable Windows packages: **`bloodwin_http`** (`WinHTTP` HTTPS), **`bloodwin_bcrypt`** (Windows CNG crypto), and **`bloodwin_ntfs`** (NTFS regression test kit). Prebuilt binaries for Windows, Linux, and macOS arm64. |
| **[hemoui](https://github.com/bloodworksdev/hemoui)** | [`v0.2.0`](https://github.com/bloodworksdev/hemoui/releases/tag/v0.2.0) | `0.0.28` | Pure-core UI foundation (`caps: []`, zero FFI) with retained `SlabArena`, persistent `StyleSheet` (live Dark/Light hot-swap & typography scale), focus-first input + caret/IME, native 2D scrollbars, modal scrims, accessibility tree, and a **`216 KB` WebAssembly workbench** (`hemoui_web`: WebGPU/Canvas2D + DOM a11y + non-blocking `fetch`). **[Try Live WASM Demo](https://bloodworksdev.github.io/hemoui/)** — Desktop and TUI hosts next. |

## Engineering Standards

- **Explicit capabilities (`caps: []` first):** Pure library packages declare `caps: []` and contain zero FFI or `pub fn main()`.
- **Isolated FFI boundaries:** OS integrations live in focused adapter packages with tiny, auditable native shims, zero `std.Unsafe`, and deterministic `.Memory` / `.Unsupported` test layers.
- **Zero third-party runtime bloat:** Built strictly on Blood `std`, official `source: .Blood` packages, and OS-native system APIs.
- **Cross-platform verification:** Automated CI verifies `blood check`, `blood test`, `blood test --engine vm`, `blood lint`, native binary smoke runs, and `wasm32` + Node E2E checks across Linux, Windows, and macOS.

## Community & Policies

- [Public Roadmap (GitHub Project)](https://github.com/orgs/bloodworksdev/projects/1)
- [Contributing Guide](https://github.com/bloodworksdev/.github/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/bloodworksdev/.github/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/bloodworksdev/.github/blob/main/CODE_OF_CONDUCT.md)
- [License (MIT)](https://github.com/bloodworksdev/.github/blob/main/LICENSE)
