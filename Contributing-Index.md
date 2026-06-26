<!-- @layer docs @kind doc -->
# Contributing Guide

Thanks for helping improve Relic of the Past! This is the contributor hub; the repo-root
[`CONTRIBUTING.md`](https://github.com/drizztdourden08/relic-of-the-past/blob/master/CONTRIBUTING.md)
is the short version GitHub surfaces, and points here.

> [!IMPORTANT]
> This is an unofficial fan project, not affiliated with Nintendo. Keep ROMs, game assets, and
> extracted data out of commits. PRs that add such material are rejected, and the
> [Copyright Gate](Contributing-Copyright-Gate) flags them automatically.

## Start here

1. [Build from Source](Contributing-Build-From-Source) — Node ≥ 24, `npm install`, `npm run dev`. The WASM
   core is committed prebuilt, so you don't need Emscripten for normal work.
2. [Coding Standards](Contributing-Coding-Standards) — ≤200 lines/file, arrow functions, exports at end,
   one-thing-per-file, deep folders. ESLint and hooks enforce all of it.
3. File Tagging & Analysis — every file carries `@layer`/`@kind`; `npm run analyze`
   gates changed files. New file → `npm run analyze:tag`.
4. Plan Format — every implementation plan names its design pattern(s), shows a
   CRUD filetree, the data model in TS, and a flow diagram.

## When your change touches…

| Area | Read |
|------|------|
| C / the game core | [Building the WASM Core](Contributing-Building-WASM), [Adding a WASM Function](Contributing-Adding-A-WASM-Function) |
| The C↔JS boundary | [Game Hooks Reference](Hooks-Overview) |
| Renderer ↔ main (Electron IPC) | [Adding an IPC Channel](Contributing-Adding-An-IPC-Channel), [Electron & IPC](Architecture-Electron-IPC) |
| Architecture / where code goes | [Architecture overview](Architecture-Overview) |
| UI components | [Design System](Contributing-Design-System), [Design Language](Contributing-Design-Language) |
| Anything user-visible | run the app and verify — [Testing](Contributing-Testing) |
| Linux / Android targets | [Testing on a Linux VM & Android emulator](Contributing-Testing-Linux-And-Android) |

## Before you open a PR

```bash
npm run ci    # tsc + eslint + repo analysis
```

- [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`…), scoped where helpful.
- Branch from `master`, keep PRs small and focused, and fill out the PR template.
- Update docs in [`docs/`](README) when behavior changes. They're the source of truth and sync to the Wiki.
- For security-sensitive reports, use private disclosure rather than opening a public issue.
