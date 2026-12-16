<!-- agents-md: v1 -->
# AGENTS.md — Oh My Pi

Hardened pi coding-agent monorepo: Bun TypeScript CLI (`packages/coding-agent/`), Rust natives (`crates/`), and Python robomp workers (`python/robomp/`).

Done means: the repo-native gates pass (`bun run check`, `bun run test:rs`) plus focused tests covering the changed contract.

## Docs
- Unless a task says otherwise, the agent is the `packages/coding-agent/` CLI; before touching its internals or adding worker kinds, read `packages/coding-agent/DEVELOPMENT.md`.
- Before style, worker, logging, TUI, test, changelog, or merge-format work, read `docs/development-conventions.md`.
- Before Rust/native/build-profile work, read `Cargo.toml`, `.cargo/config.toml`, `rust-toolchain.toml`, plus the Rust section of the conventions doc.
- Before `python/robomp/**` work, read `python/robomp/AGENTS.md` and keep robomp-only procedures there.
- Before catalog work, read `packages/catalog/README.md`.
- Contributor and PR policy lives in `CONTRIBUTING.md`; before release work, read the changelog/release sections of the conventions doc and inspect `scripts/release.ts`.
- Before provider or model work, read `docs/providers.md` and `docs/models.md`.
- Before settings, session, or environment work, read `docs/settings.md`, `docs/session.md`, and `docs/environment-variables.md`.
- Before tool, skill, hook, or MCP work, read `docs/skills.md`, `docs/hooks.md`, and `docs/mcp-config.md`.
- Before porting or native-binding work, read `docs/porting-to-natives.md` and `docs/natives-binding-contract.md`.
- Before CLI reference questions, read `docs/cli-reference.md`.

## Key Facts
- **Gates**: `bun run check` (TypeScript plus Rust checks) and `bun run test:rs`; run focused tests that exercise the changed observable contract.
- **Catalog**: values come from `@oh-my-pi/pi-catalog/<module>`; `@oh-my-pi/pi-ai` re-exports only model/effort types its own signatures use.
- **Prompts**: static `.md` assets imported with `{ type: "text" }`, with Handlebars for dynamic content.
- **Config**: user settings and provider credentials follow `docs/settings.md` and `docs/secrets.md`; env vars are cataloged in `docs/environment-variables.md`.
- **Runtime**: Bun over Node throughout; the conventions doc's Bun section records the import, I/O, and process-execution rules.

## Architecture
- Package layout and subsystem map live in `packages/coding-agent/DEVELOPMENT.md`; subsystem references in `docs/` carry their own trigger lines above.
- Central helpers (VCS, rendering, stream, temp-file, cache, path) are the single source of truth; the conventions doc catalogs them.
- Rust `crates/` back the TypeScript surface; see `docs/natives-architecture.md` and `docs/natives-binding-contract.md`.
- Alternate hermetic build paths live in `bazel/` and `nix/`.

## Rules
- Reuse central helpers before adding new ones; duplicated VCS, rendering, stream, temp-file, cache, or path logic counts as a bug.
- Keep prompts as static `.md` assets with Handlebars for dynamics; keep prompt-building logic out of code.
- Leave `packages/catalog/src/models.json` hand-unedited; it is generated from catalog sources.
- Post no GitHub comments, issues, or public discussions unless the user supplies the exact text.
- Keep generated files generated: check the Generated Files section of the conventions doc before editing anything under a generated path.
- Match the Good-vs-bad test-filter examples in the conventions doc when selecting tests.
