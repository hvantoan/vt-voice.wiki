# CI/CD Pipelines

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/hvantoan/vt-voice/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/hvantoan/vt-voice/blob/main/.github/workflows/release.yml)

</details>



## Purpose and Scope

The CI/CD pipelines for `vt-voice` automate quality control, compilation, packaging, and distribution for the Windows Tauri desktop application. Managed through GitHub Actions, the workflows enforce strict typechecking, Rust compilation checks, automated changelog generation, binary signing/building via Tauri, and SHA-256 release verification. 

Two primary workflow configurations drive automation:
- **Continuous Integration (`ci.yml`)**: Validates pull requests and pushes to the `main` branch [.github/workflows/ci.yml:1-11]().
- **Release Automation (`release.yml`)**: Builds, packages, checksums, and publishes production Windows artifacts upon tag creation or manual dispatch [.github/workflows/release.yml:1-23]().

---

## Continuous Integration Pipeline (`ci.yml`)

The CI workflow [.github/workflows/ci.yml:1-53]() runs on every push or pull request targeting the `main` branch, ensuring that frontend and backend components build cleanly before merging. It uses concurrency controls to cancel stale runs on active branches [.github/workflows/ci.yml:12-14]().

### Job Breakdown

1. **`frontend` Job** (`runs-on: windows-latest`) [.github/workflows/ci.yml:17-19]()
   - Checks out the repository using `actions/checkout@v4` [.github/workflows/ci.yml:21-22]().
   - Sets up the Bun runtime via `oven-sh/setup-bun@v2` [.github/workflows/ci.yml:24-28]().
   - Installs frontend dependencies with locked versions: `bun install --frozen-lockfile` [.github/workflows/ci.yml:29-30]().
   - Executes typechecking and builds the React/Vite UI via `bun run build` [.github/workflows/ci.yml:32-33]().
   - Runs frontend unit tests using `bun test` [.github/workflows/ci.yml:35-36]().

2. **`backend` Job** (`runs-on: windows-latest`) [.github/workflows/ci.yml:38-40]()
   - Checks out the repository [.github/workflows/ci.yml:42-43]().
   - Configures the stable Rust toolchain targeting `x86_64-pc-windows-msvc` using `actions-rust-lang/setup-rust-toolchain@v1` with cargo caching enabled [.github/workflows/ci.yml:45-50]().
   - Validates Rust compilation across the workspace using `cargo check --manifest-path src-tauri/Cargo.toml` [.github/workflows/ci.yml:52-53]().

### CI Pipeline Architecture

```mermaid
graph TD
    Trigger["Push / PR to main"] --> Concurrency["ci-${{ github.ref }} (Cancel in-progress)"]
    Concurrency --> FrontendJob["Job: frontend (windows-latest)"]
    Concurrency --> BackendJob["Job: backend (windows-latest)"]

    subgraph FrontendSteps ["Frontend Job Steps"]
        FrontendJob --> CheckoutF["actions/checkout@v4"]
        CheckoutF --> SetupBun["oven-sh/setup-bun@v2"]
        SetupBun --> InstallDeps["bun install --frozen-lockfile"]
        InstallDeps --> TypecheckBuild["bun run build"]
        TypecheckBuild --> BunTest["bun test"]
    end

    subgraph BackendSteps ["Backend Job Steps"]
        BackendJob --> CheckoutB["actions/checkout@v4"]
        CheckoutB --> SetupRust["actions-rust-lang/setup-rust-toolchain@v1"]
        SetupRust --> CargoCheck["cargo check --manifest-path src-tauri/Cargo.toml"]
    end
```
Sources: [.github/workflows/ci.yml:1-53]()

---

## Release & Distribution Pipeline (`release.yml`)

The release workflow [.github/workflows/release.yml:1-129]() triggers automatically upon pushing a semantic version tag (`v*`) or via manual workflow dispatch (allowing custom tag specification, draft flags, and prerelease configurations) [.github/workflows/release.yml:3-23](). It requires `contents: write` permissions to push release assets and changelog updates [.github/workflows/release.yml:28-29]().

### Release Steps and Data Flow

1. **Tag Resolution**: The `release-tag` step determines the active version tag by checking workflow inputs, GitHub reference tags, or reading the version directly from `package.json` via Bun [.github/workflows/release.yml:47-61]().
2. **Changelog Generation**: Uses `orhun/git-cliff-action@v4` with `cliff.toml` to produce `CHANGELOG_LATEST.md` containing release notes stripped of headers [.github/workflows/release.yml:73-82]().
3. **Tauri Compilation & Publishing**: Invokes `tauri-apps/tauri-action@v0` to build the Windows executable/MSI/bundle using `bun run tauri`, attaching release notes and uploading plain binaries to GitHub Releases [.github/workflows/release.yml:83-96]().
4. **SHA-256 Checksum Calculation**: Locates generated bundles in `src-tauri/target/release/bundle`, calculates SHA-256 checksums for `.exe`, `.msi`, and `.zip` files into `SHA256SUMS.txt`, and uploads the manifest to the GitHub Release via `gh release upload` [.github/workflows/release.yml:97-113]().
5. **Changelog Synchronization**: Executes `bun scripts/changelog.ts` to append the release to the repository's root `CHANGELOG.md`, committing and pushing the documentation update back to the `main` branch [.github/workflows/release.yml:114-129]().

### Release Pipeline Architecture

```mermaid
graph TD
    TagTrigger["Tag v* or workflow_dispatch"] --> ConcurrencyRel["release-${{ github.ref }}"]
    ConcurrencyRel --> BuildJob["Job: build-and-release (windows-latest)"]

    subgraph ReleaseSteps ["build-and-release Steps"]
        BuildJob --> CheckoutRelease["actions/checkout@v4 (fetch-depth: 0)"]
        CheckoutRelease --> SetupBunRelease["oven-sh/setup-bun@v2"]
        SetupBunRelease --> DetermineTag["Determine Release Tag"]
        DetermineTag --> InstallDepsRelease["bun install --frozen-lockfile"]
        InstallDepsRelease --> SetupRustRelease["actions-rust-lang/setup-rust-toolchain@v1"]
        SetupRustRelease --> GitCliff["orhun/git-cliff-action@v4 (cliff.toml)"]
        GitCliff --> TauriAction["tauri-apps/tauri-action@v0 (bun run tauri)"]
        TauriAction --> Checksums["Calculate SHA-256 Checksums (SHA256SUMS.txt)"]
        Checksums --> GhUpload["Upload Checksums via GitHub CLI"]
        GhUpload --> SyncChangelog["bun scripts/changelog.ts & Git Commit"]
    end
```
Sources: [.github/workflows/release.yml:1-129]()

---

## Summary of Workflow Tooling & Actions

| Tool / Action | Version / Source | Role in Pipeline |
| :--- | :--- | :--- |
| `actions/checkout` | `v4` [.github/workflows/ci.yml:22](), [.github/workflows/release.yml:38]() | Clones repository code; full history fetched (`fetch-depth: 0`) for changelog generation in releases. |
| `oven-sh/setup-bun` | `v2` [.github/workflows/ci.yml:25](), [.github/workflows/release.yml:43]() | Installs the Bun runtime for frontend script execution and Tauri builds. |
| `actions-rust-lang/setup-rust-toolchain` | `v1` [.github/workflows/ci.yml:46](), [.github/workflows/release.yml:67]() | Configures MSVC Rust toolchain with caching for cargo check and compilation. |
| `orhun/git-cliff-action` | `v4` [.github/workflows/release.yml:75]() | Parses conventional commits against `cliff.toml` to generate structured release notes. |
| `tauri-apps/tauri-action` | `v0` [.github/workflows/release.yml:84]() | Compiles Tauri v2 Windows artifacts and publishes GitHub release drafts/releases. |

Sources: [.github/workflows/ci.yml:1-53](), [.github/workflows/release.yml:1-129]()

---
