# Getting Started & Build Setup

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/tech-stack.md](https://github.com/hvantoan/vt-voice/blob/main/docs/tech-stack.md)
- [src-tauri/Cargo.lock](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/Cargo.lock)
- [src-tauri/Cargo.toml](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/Cargo.toml)
- [src-tauri/build.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/build.rs)
- [src-tauri/capabilities/default.json](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/capabilities/default.json)
- [src-tauri/tauri.conf.json](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tauri.conf.json)
- [src/vite-env.d.ts](https://github.com/hvantoan/vt-voice/blob/main/src/vite-env.d.ts)
- [tsconfig.json](https://github.com/hvantoan/vt-voice/blob/main/tsconfig.json)
- [vite.config.ts](https://github.com/hvantoan/vt-voice/blob/main/vite.config.ts)

</details>



## Purpose and Scope
This page details the build setup, tooling, and development configuration for `vt-voice`. It covers Bun package manager scripts, Vite compilation parameters, TypeScript compiler configurations, Tauri v2 application and window definitions, and capability permission boundaries. 

---

## Build & Development Toolchain
The `vt-voice` application relies on a dual-runtime toolchain: **Bun** for managing and bundling the React 19 / TypeScript 5 frontend [docs/tech-stack.md:5](), and **Cargo** (Rust) for managing the native Tauri v2 host and Win32 system integrations [docs/tech-stack.md:4]().

The Tauri build configuration [src-tauri/tauri.conf.json:6-11]() orchestrates the integration between the Vite development server and the Rust binary compilation:
- `beforeDevCommand`: Invokes `bun run dev` to spin up the Vite frontend server on port `1420`.
- `devUrl`: Points the Tauri webview to `http://localhost:1420`.
- `beforeBuildCommand`: Invokes `bun run build` to output production static assets to `../dist`.
- `frontendDist`: Resolves to `../dist` relative to `src-tauri/`.

On the Rust side, `src-tauri/Cargo.toml` [src-tauri/Cargo.toml:10-15]() defines the library target `vt_voice_lib` as an `rlib` to avoid binary name conflicts on Windows hosts, while `src-tauri/build.rs` [src-tauri/build.rs:1-3]() invokes `tauri_build::build()` during compilation.

```mermaid
graph TD
  A["UserCommand"] -->|Runs| B["tauri.conf.json: beforeDevCommand"]
  B -->|Executes| C["bun run dev"]
  C -->|Spawns| D["vite.config.ts: Vite Dev Server"]
  D -->|Serves on| E["http://localhost:1420"]
  
  F["CargoBuild"] -->|Invokes| G["build.rs: tauri_build::build"]
  G -->|Compiles| H["Cargo.toml: vt_voice_lib"]
  H -->|Links with| I["Tauri v2 Native Runtime"]
```
Sources: `src-tauri/tauri.conf.json:6-11`, `src-tauri/Cargo.toml:10-15`, `src-tauri/build.rs:1-3`, `vite.config.ts:1-42`

---

## Vite & TypeScript Configuration
The frontend build is configured through `vite.config.ts` and `tsconfig.json`. 

Vite loads the React plugin, defines the global application version string `__APP_VERSION__` extracted from `package.json`, and maps the `@` path alias to `./src` [vite.config.ts:1-19](). The development server is locked to port `1420`, enforces `strictPort`, and ignores file changes within the `src-tauri` directory to prevent infinite compilation loops between Vite and Cargo [vite.config.ts:26-41]().

```mermaid
graph TD
  A["package.json"] -->|Version String| B["vite.config.ts: define __APP_VERSION__"]
  B -->|Injected into| C["src/vite-env.d.ts: declare const __APP_VERSION__"]
  D["tsconfig.json"] -->|Path Mapping| E["src/* aliased to @/*"]
  F["vite.config.ts"] -->|Resolves Aliases| E
  F -->|Server Config| G["Port 1420 / Ignore src-tauri"]
```
Sources: `vite.config.ts:1-42`, `src/vite-env.d.ts:1-4`, `tsconfig.json:1-29`

TypeScript compilation is governed by `tsconfig.json` [tsconfig.json:1-29](), which targets `ES2020`, enforces strict type checking (`"strict": true`), uses `"moduleResolution": "bundler"`, and maps path aliases identically to Vite:

```json
"paths": {
  "@/*": ["./src/*"]
}
```
Sources: `tsconfig.json:9-12`

---

## Window Definitions & Tauri Capabilities
The application declares three native window configurations inside `src-tauri/tauri.conf.json` [src-tauri/tauri.conf.json:12-53]() and binds them to runtime permissions via `src-tauri/capabilities/default.json` [src-tauri/capabilities/default.json:1-19]().

### Window Inventory
1. **`main`**: The primary configuration and settings window (`vt-voice Settings`). Configured with dimensions `720x560`, centered, initially hidden (`visible: false`), borderless (`decorations: false`), transparent background, and no shadow [src-tauri/tauri.conf.json:13-25]().
2. **`overlay`**: The floating recording pill (`vt-voice Overlay`). Fixed dimensions `280x48`, non-resizable, transparent, borderless, pinned to top (`alwaysOnTop: true`), hidden from taskbar (`skipTaskbar: true`), and initially hidden [src-tauri/tauri.conf.json:26-38]().
3. **`translate-overlay`**: The translation results panel (`vt-voice Translate`). Dimensions `400x270` with a minimum size of `320x200`, resizable, transparent, borderless, always on top, and skip taskbar [src-tauri/tauri.conf.json:39-53]().

```mermaid
graph TD
  A["tauri.conf.json: app.windows"] -->|Defines Window| B["main: vt-voice Settings"]
  A -->|Defines Window| C["overlay: vt-voice Overlay"]
  A -->|Defines Window| D["translate-overlay: vt-voice Translate"]
  
  B -->|Mapped in| E["capabilities/default.json: windows array"]
  C -->|Mapped in| E
  D -->|Mapped in| E
  
  E -->|Grants Permissions| F["core:default & core:window:*"]
  E -->|Grants Permissions| G["opener:default, autostart:default, store:default"]
```
Sources: `src-tauri/tauri.conf.json:12-53`, `src-tauri/capabilities/default.json:1-19`

### Capability & Permission Boundaries
The capability file `src-tauri/capabilities/default.json` explicitly assigns window identifiers to security scopes and authorizes specific Tauri API namespaces:
- Target Windows: `["main", "overlay", "translate-overlay"]` [src-tauri/capabilities/default.json:5]().
- Core Tauri permissions: `core:default`, `core:window:default` [src-tauri/capabilities/default.json:7-8]().
- Window control permissions: `core:window:allow-start-dragging`, `core:window:allow-start-resize-dragging`, `core:window:allow-minimize`, `core:window:allow-hide`, `core:window:allow-toggle-maximize`, `core:window:allow-close` [src-tauri/capabilities/default.json:9-14]().
- Plugin permissions: `opener:default`, `autostart:default`, `store:default` [src-tauri/capabilities/default.json:15-17]().

Sources: `src-tauri/capabilities/default.json:1-19`

---
