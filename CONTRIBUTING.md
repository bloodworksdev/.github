# Contributing to `bloodworksdev`

Thanks for your interest in contributing to `bloodworksdev`.

This organization is maintained by a solo developer with a lightweight, high-signal workflow: fast iteration, minimal ceremony, and clean engineering standards.

## Language & Target Scope

- **Language:** All code, comments, identifiers, commits, issues, PRs, and docs must be in **English**.
- **Target:** Exclusively the **Blood programming language** created by Anomaly / Kit Langton ([anomalyco/blood](https://github.com/anomalyco/blood), MIT).
- **Pre-alpha reality:** Blood `0.x` breaks compatibility frequently. Always test against the `toolchain:` version pinned in the repository's `workspace.blood` or `package.blood`.

## Engineering Rules

1. **Zero external third-party runtime dependencies:** Build on Blood `std`, official `source: .Blood` packages, and OS-native system APIs. External projects may be referenced only for design study.
2. **Explicit capabilities (`caps`):**
   - Pure library packages MUST explicitly declare `caps: []` in `package.blood`.
   - Host/IO packages MUST declare the minimal exact capability list required.
3. **Strict FFI isolation:** Keep pure logic free of `ffi:` and `allow_ffi`. Isolate native OS shims inside dedicated host/adapter packages and provide a pure `.Fake` / `.Memory` layer for deterministic tests.
4. **No `pub fn main()` inside library packages:** Place runnable CLIs under `apps/*` and demos under `examples/*`.
5. **Naming & lint compliance:** Publishable package names must match `[a-z][a-z0-9_]*` (no hyphens). Follow Blood's lexicon rules (`blood lint`, avoiding `Ctx`/`Ctrl`/`Err` suffixes and generic `util`/`misc`/`common` namespaces).
6. **File hygiene:** UTF-8 without BOM and LF line endings (except `.bat`/`.cmd`).

## How to Contribute

- **Small fixes & docs:** Open a focused Pull Request directly.
- **New features or architectural changes:** Check the [Public Roadmap](https://github.com/orgs/bloodworksdev/projects/1) and open an issue first (or pick an issue labeled `help wanted` / `good first issue`) so scope aligns before you invest time.
- **Before opening a PR, run locally:**
  ```sh
  blood check
  blood test
  blood lint
  ```
  For pure `caps: []` packages, also verify deterministic tests when supported:
  ```sh
  blood test --engine vm
  ```

## Maintainer Workflow Note

Because `bloodworksdev` is solo-maintained, the maintainer commits routine work directly to `main` gated by automated CI, while external contributions go through Pull Requests.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/bloodworksdev/.github/blob/main/LICENSE).
