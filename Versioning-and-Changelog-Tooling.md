# Versioning & Changelog Tooling

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/hvantoan/vt-voice/blob/main/CHANGELOG.md)
- [RELEASE_NOTES.md](https://github.com/hvantoan/vt-voice/blob/main/RELEASE_NOTES.md)
- [cliff.toml](https://github.com/hvantoan/vt-voice/blob/main/cliff.toml)
- [package.json](https://github.com/hvantoan/vt-voice/blob/main/package.json)
- [scripts/bump-version.ts](https://github.com/hvantoan/vt-voice/blob/main/scripts/bump-version.ts)
- [scripts/changelog.ts](https://github.com/hvantoan/vt-voice/blob/main/scripts/changelog.ts)
- [tests/release-tooling.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/release-tooling.test.ts)

</details>



## Purpose & Scope
This page details the release engineering toolchain for **vt-voice**, covering automated version synchronization across multi-language manifests (`package.json`, Cargo.toml, tauri.conf.json), programmatic changelog generation following Conventional Commits, git-cliff integration (`cliff.toml`), and test suites validating release integrity.

Sources: `scripts/bump-version.ts:1-163]`, `scripts/changelog.ts:1-206]`, `cliff.toml:1-114]`, `tests/release-tooling.test.ts:1-82]()`

---

## 1. Version Synchronization Architecture (`bump-version.ts`)

The version bumping script located at `scripts/bump-version.ts` acts as the single source of truth orchestrator for updating project versions across the Node.js frontend, Rust backend, and Tauri desktop configuration.

### Data Flow & Execution Sequence
When a version bump command is invoked (e.g., `bun scripts/bump-version.ts patch`), the script reads the current version from `package.json`, calculates the incremented SemVer string, updates all manifests atomically, triggers a cargo check to sync `Cargo.lock`, regenerates `CHANGELOG.md`, and optionally handles git staging, committing, and tagging.

```mermaid
graph TD
    sub1[""Natural Language Space: CLI Bump Request""] -->|"bun scripts/bump-version.ts patch --git"| sub2[""Code Entity Space: bump-version.ts""]
    sub2 -->|"parseSemver()"| sub3[""scripts/bump-version.ts:calculateNextVersion()""]
    sub3 -->|"updateFiles()"| sub4[""Manifest File Synchronizer""]
    sub4 -->|"package.json"| f1[""package.json (version)""]
    sub4 -->|"Cargo.toml"| f2[""src-tauri/Cargo.toml ([package] version)""]
    sub4 -->|"tauri.conf.json"| f3[""src-tauri/tauri.conf.json (version)""]
    sub2 -->|"generateChangelog()"| f4[""CHANGELOG.md""]
    sub2 -->|"execSync('git commit & tag')"| f5[""Git Repository State""]
```
Sources: `scripts/bump-version.ts:37-145]()`, `package.json:6-16]()`

### Key Functions & Manifest Targets
- **`parseSemver(version: string)`**: Validates and extracts major, minor, and patch integers from input strings or git tags, throwing if formatting fails [scripts/bump-version.ts:37-47]().
- **`calculateNextVersion(currentVersion: string, bumpType: string)`**: Resolves `patch`, `minor`, `major` keywords or custom version strings into the next target SemVer [scripts/bump-version.ts:49-65]().
- **`updateFiles(newVersion: string)`**: Atomically patches three distinct manifest structures:
  1. Frontend package config: `package.json` [scripts/bump-version.ts:68-74]()
  2. Rust package configuration: `src-tauri/Cargo.toml` (`[package]` section regex replacement) [scripts/bump-version.ts:76-86]()
  3. Tauri desktop configuration: `src-tauri/tauri.conf.json` [scripts/bump-version.ts:88-93]()

Sources: `scripts/bump-version.ts:37-94]()`

---

## 2. Changelog Generation & Conventional Commits (`changelog.ts` & `cliff.toml`)

`vt-voice` uses a dual approach for changelog generation: a native TypeScript implementation (`scripts/changelog.ts`) and a robust Rust-based utility (`git-cliff` configured via `cliff.toml`).

### Categorization & Commit Parsing Pipeline

```mermaid
graph TD
    sub10[""Natural Language Space: Commit History & Tags""] -->|"git log --pretty=format"| sub11[""Code Entity Space: changelog.ts & cliff.toml""]
    sub11 -->|"parseCommit()"| sub12[""scripts/changelog.ts:getReleases()""]
    sub12 -->|"CATEGORY_MAP"| sub13[""Grouped Commit Sections""]
    sub13 -->|"formatReleaseMarkdown()"| sub14[""CHANGELOG.md Output""]
    sub11 -->|"cliff.toml commit_parsers"| cliffOut[""Git-Cliff CLI Render""]
```
Sources: `scripts/changelog.ts:40-104]`, `cliff.toml:79-100]()`

### Category Mapping Table
Both `changelog.ts` and `cliff.toml` enforce a strict mapping from Conventional Commit prefixes to structured release sections:

| Conventional Prefix | Category Title | Sort Order |
| :--- | :--- | :--- |
| `feat` | `✨ Features` | 1 [scripts/changelog.ts:41]() |
| `fix` | `🐛 Bug Fixes` | 2 [scripts/changelog.ts:42]() |
| `perf` | `⚡ Performance` | 3 [scripts/changelog.ts:43]() |
| `style` | `🎨 UI & Styling` | 4 [scripts/changelog.ts:44]() |
| `refactor` | `🚜 Refactoring` / `🚜 Refactor` | 5 [scripts/changelog.ts:45](), `cliff.toml:91()` |
| `docs` | `📚 Documentation` | 6 [scripts/changelog.ts:46]() |
| `test` | `🧪 Testing` | 7 [scripts/changelog.ts:47]() |
| `build` | `📦 Build` | 8 [scripts/changelog.ts:48]() |
| `ci` | `⚙️ CI/CD` | 9 [scripts/changelog.ts:49]() |
| `chore` | `🔧 Chores & Maintenance` | 10 [scripts/changelog.ts:50]() |
| `*` (Fallback) | `📌 Other Changes` | 99 [scripts/changelog.ts:51]() |

Sources: `scripts/changelog.ts:40-52]`, `cliff.toml:79-100]()`

---

## 3. Release Tooling Test Suite (`release-tooling.test.ts`)

To prevent version drift and broken CI changelog generators, the project includes automated validation tests using Bun's test runner [tests/release-tooling.test.ts:1-81]().

### Verified Invariants
- **`cliff.toml` Configuration**: Confirms repository owner (`hvantoan`), repo name (`vt-voice`), conventional commit parsing enabled, and standard group headers present [tests/release-tooling.test.ts:8-19]().
- **Version Parity**: Programmatically asserts that `package.json` version matches `tauri.conf.json` and the `[package]` version parsed from `Cargo.toml` [tests/release-tooling.test.ts:21-36]().
- **Workflow Integrity**: Verifies existence and structure of GitHub Actions CI (`ci.yml`) and release (`release.yml`) workflows [tests/release-tooling.test.ts:38-60]().
- **Script Definitions**: Ensures `package.json` exposes expected scripts for testing, changelog generation, and version patches [tests/release-tooling.test.ts:73-80]().

Sources: `tests/release-tooling.test.ts:8-80]()`

---

## 4. Release Artifacts (`CHANGELOG.md` & `RELEASE_NOTES.md`)

- **`CHANGELOG.md`**: Maintained at the repository root, listing all historical releases, pull request links, commit hashes, and categorized feature changes [CHANGELOG.md:1-46]().
- **`RELEASE_NOTES.md`**: Human-curated release notes accompanying major tags (e.g., `v0.1.0`), providing detailed overviews of architecture, system security (DPAPI), modular AI providers, and bug fixes [RELEASE_NOTES.md:1-80]().

Sources: `CHANGELOG.md:1-47]`, `RELEASE_NOTES.md:1-80]()`

---
