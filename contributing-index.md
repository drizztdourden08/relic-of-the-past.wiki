<!-- @layer docs @kind doc -->
# Contributing Guide

Thanks for helping improve Relic of the Past! This is the contributor hub; the repo-root
[`CONTRIBUTING.md`](https://github.com/drizztdourden08/relic-of-the-past/blob/master/CONTRIBUTING.md)
is the short version GitHub surfaces, and points here.

> [!IMPORTANT]
> Unofficial fan project, **not affiliated with Nintendo**. **Never commit ROMs, game assets, or
> extracted data.** PRs that add such material are rejected — and the [Copyright Gate](contributing-copyright-gate)
> will flag them automatically.

## Start here

1. **[Build from Source](contributing-build-from-source)** — Node ≥ 24, `npm install`, `npm run dev`. The WASM
   core is committed prebuilt, so you don't need Emscripten for normal work.
2. **[Coding Standards](contributing-coding-standards)** — ≤200 lines/file, arrow functions, exports at end,
   one-thing-per-file, deep folders. **Mechanically enforced** (ESLint + hooks).
3. **[File Tagging & Analysis](contributing-file-tagging)** — every file carries `@layer`/`@kind`; `npm run analyze`
   gates changed files. New file → `npm run analyze:tag`.
4. **[Plan Format](contributing-plan-format)** — every implementation plan names its design pattern(s), shows a
   CRUD filetree, the data model in TS, and a flow diagram.

## When your change touches…

| Area | Read |
|------|------|
| C / the game core | [Building the WASM Core](contributing-building-wasm), [Adding a WASM Function](contributing-adding-a-wasm-function) |
| The C↔JS boundary | [Game Hooks Reference](hooks-overview) |
| Renderer ↔ main (Electron IPC) | [Adding an IPC Channel](contributing-adding-an-ipc-channel), [Electron & IPC](architecture-electron-ipc) |
| Architecture / where code goes | [Architecture overview](architecture-overview) |
| UI components | [Design System](contributing-design-system), [Design Language](contributing-design-language) |
| Anything user-visible | run the app and verify — [Testing](contributing-testing) |

## Before you open a PR

```bash
npm run ci    # tsc + eslint + repo analysis
```

- [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`…), scoped where helpful.
- Branch from `master`; keep PRs small and focused; fill out the PR template.
- Update docs in [`docs/`](README) when behavior changes — they're the source of truth and sync to the Wiki.
- Security-sensitive reports: follow [Security](project-security), don't open a public issue.
