# Quality, Release & Tooling

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/hvantoan/vt-voice/blob/main/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/hvantoan/vt-voice/blob/main/.github/workflows/release.yml)
- [cliff.toml](https://github.com/hvantoan/vt-voice/blob/main/cliff.toml)
- [scripts/bump-version.ts](https://github.com/hvantoan/vt-voice/blob/main/scripts/bump-version.ts)
- [scripts/changelog.ts](https://github.com/hvantoan/vt-voice/blob/main/scripts/changelog.ts)
- [tests/release-tooling.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/release-tooling.test.ts)

</details>



## Purpose and Scope
This section outlines the quality assurance, automated testing, continuous integration, release pipelines, and versioning tooling for **vt-voice**. As a parent page, it provides a high-level architectural overview of how the codebase is validated, packaged, and versioned. Detailed technical implementations are covered in the respective child pages:
- [Testing Strategy](Testing-Strategy)
- [CI/CD Pipelines](CI-CD-Pipelines)
- [Versioning & Changelog Tooling](Versioning-and-Changelog-Tooling)

---

## 4.1 Testing Strategy

The quality assurance strategy across `vt-voice` spans multiple runtimes, validating both the TypeScript/React frontend and the Rust Tauri backend. Frontend unit and tooling assertions are executed via Bun, while backend compilation and integrity are verified through Cargo checks and integration suites. Manual probes (`verify_*` examples) are also utilized during development.

For detailed technical specifications, test runner configurations, and assertion patterns, see [Testing Strategy](Testing-Strategy).

```mermaid
graph TD
  A["Testing Suite"] --> B["Frontend Tests"]
  A --> C["Backend Verification"]
  A --> D["Release Tooling Tests"]
  
  B --> B1["tests/ (Bun Test Runner)"]
  C --> C1["Cargo Check & Integration Tests"]
  D --> D1["tests/release-tooling.test.ts"]

  style A fill:none,stroke:#000,stroke-width:2px
  style B fill:none,stroke:#000,stroke-width:1px
  style C fill:none,stroke:#000,stroke-width:1px
  style D fill:none,stroke:#000,stroke-width:1px
```
*Figure 1: Testing Architecture mapped to code entities.*

Sources: `tests/release-tooling.test.ts:1-82`

---

## 4.2 CI/CD Pipelines

Automated integration and release delivery are orchestrated using GitHub Actions. The workflow setup separates fast feedback validation on pull requests from full binary packaging and release publishing upon tag creation.

- **CI Workflow**: Defined in `.github/workflows/ci.yml`, running frontend typechecking, builds, Bun unit tests, and Cargo compilation checks on Windows runners (`.github/workflows/ci.yml:1-54`).
- **Release Workflow**: Defined in `.github/workflows/release.yml`, handling tag resolution, changelog compilation via `git-cliff`, Tauri binary bundling (`tauri-action`), SHA-256 checksum generation, and repository changelog synchronization (`.github/workflows/release.yml:1-130`).

For complete pipeline steps, environment secrets management, and artifact configurations, see [CI/CD Pipelines](CI-CD-Pipelines).

```mermaid
graph TD
  CI["".github/workflows/ci.yml""] --> Job1["Frontend Typecheck & Tests"]
  CI --> Job2["Backend Cargo Check"]
  
  Rel["".github/workflows/release.yml""] --> Step1["Setup Bun & Rust"]
  Rel --> Step2["orhun/git-cliff-action@v4"]
  Rel --> Step3["tauri-apps/tauri-action@v0"]
  Rel --> Step4["SHA-256 Checksum Generation"]

  style CI fill:none,stroke:#000,stroke-width:2px
  style Rel fill:none,stroke:#000,stroke-width:2px
```
*Figure 2: CI/CD Pipeline workflow dispatch mapping.*

Sources: `.github/workflows/ci.yml:1-54`, `.github/workflows/release.yml:1-130`

---

## 4.3 Versioning & Changelog Tooling

Release synchronization and changelog generation are automated using dedicated TypeScript scripts and configuration files aligned with Semantic Versioning and Conventional Commits.

- **Version Synchronization**: Managed by `scripts/bump-version.ts`, which atomically updates version strings across `package.json`, `src-tauri/Cargo.toml`, and `src-tauri/tauri.conf.json` (`scripts/bump-version.ts:1-163`).
- **Changelog Generation**: Handled by `scripts/changelog.ts` and `cliff.toml`, parsing git history and categorizing commits into structured release notes (`scripts/changelog.ts:1-206`, `cliff.toml:1-114`).

For complete usage instructions, version bump flags, and release workflows, see [Versioning & Changelog Tooling](Versioning-and-Changelog-Tooling).

```mermaid
graph TD
  Bump["scripts/bump-version.ts"] --> Pkg["package.json"]
  Bump --> Cargo["src-tauri/Cargo.toml"]
  Bump --> Tauri["src-tauri/tauri.conf.json"]
  Bump --> LogGen["scripts/changelog.ts"]
  
  Cliff["cliff.toml"] --> LogGen
  LogGen --> Out["CHANGELOG.md"]

  style Bump fill:none,stroke:#000,stroke-width:2px
  style Cliff fill:none,stroke:#000,stroke-width:2px
  style LogGen fill:none,stroke:#000,stroke-width:2px
```
*Figure 3: Version synchronization and changelog tooling data flow.*

Sources: `scripts/bump-version.ts:1-163`, `scripts/changelog.ts:1-206`, `cliff.toml:1-114`

---
